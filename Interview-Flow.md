# 면접 플로우 (준비 → 진행 → 종료·리포트)

AI 모의 면접의 전체 수명주기를 **면접 준비 → 면접 진행 → 면접 종료 및 리포트 생성** 세 단계로 도식화한 문서입니다. 영상 보관·합성은 이 흐름과 병렬로 도는 별도 트랙으로 함께 정리했습니다.

> 모든 API의 base path는 `/api/v1/interview/sessions` 입니다.
> LLM 호출 표기: 🟢 OpenAI(임베딩·JD추출·STT·TTS) / 🟣 Anthropic(캐물지점·라이브턴·채점).

---

## 0. 한눈에 보기

```mermaid
flowchart TD
    A(["사용자: 포트폴리오·JD 선택"]) --> B["POST /sessions<br/>세션 생성 · 202 ACCEPTED"]
    B --> C{{"PREPARING<br/>비동기 preload"}}
    C -->|성공| D["IN_PROGRESS<br/>질문 준비 완료"]
    C -->|실패| CF["PRELOAD_FAILED"]
    D --> E["면접 진행<br/>질문↔답변 턴 반복"]
    E -->|정상/수동/한도/뒤로가기 종료| F["COMPLETED"]
    E -->|STT 실패율 초과| IV["INVALID"]
    E -->|이탈/타임아웃| AB["ABANDONED"]
    F --> G{{"비동기 리포트 생성<br/>채점 · 레드플래그 · 카드"}}
    AB --> G
    G --> H(["GET /sessions/{id}/report<br/>리포트 조회"])

    E -.영상 업로드/합성<br/>병렬 트랙.-> V[["raw.mp4 업로드<br/>→ FFmpeg 합성"]]

    style C fill:#fff3cd,stroke:#d39e00
    style G fill:#e7d9f7,stroke:#8250df
    style V fill:#d1ecf1,stroke:#0c5460
```

---

## 1. 세션 상태 전이

면접 세션(`InterviewSession`)과 리포트(`Report`)는 각자 독립적인 상태 머신을 가집니다.

```mermaid
stateDiagram-v2
    [*] --> PREPARING: POST /sessions
    PREPARING --> IN_PROGRESS: preload 성공 (markReady)
    PREPARING --> PRELOAD_FAILED: preload 실패
    IN_PROGRESS --> COMPLETED: NORMAL/MANUAL/HARD_CAP/BACK_EXIT
    IN_PROGRESS --> INVALID: STT 인식 실패율 30% 초과
    IN_PROGRESS --> ABANDONED: 이탈·타임아웃 (abandon)
    COMPLETED --> [*]
    INVALID --> [*]
    ABANDONED --> [*]
    PRELOAD_FAILED --> [*]
```

| 세션 상태 | 의미 | 진입 계기 |
|---|---|---|
| `PREPARING` | 준비중 | 세션 생성 직후 |
| `IN_PROGRESS` | 진행중 | preload 완료(`markReady`) |
| `PRELOAD_FAILED` | 준비 실패 | preload 예외/큐 포화 |
| `COMPLETED` | 정상 완료 | 종료 턴 처리 |
| `INVALID` | 무효 | 누적 STT 실패율 초과(STT_RESET) |
| `ABANDONED` | 중단 | 사용자 이탈·타임아웃 |

리포트 상태(`ReportStatus`): `GENERATING → READY | INSUFFICIENT_ANALYSIS | FAILED`
(`INSUFFICIENT_ANALYSIS`는 채점할 턴이 부족한 경우로, 노출 시 `READY`와 동일 취급)

---

## 2. 면접 준비 (Preparation)

세션 생성 요청은 **즉시 202로 응답**하고, 무거운 질문 준비 작업은 비동기(`interviewPreloadTaskExecutor`)로 넘깁니다. 클라이언트는 `GET /status`를 폴링해 `IN_PROGRESS` 전환을 기다립니다.

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant S as InterviewSessionCreateService
    participant T as ticket
    participant J as jd
    participant P as PreloadService (@Async)
    participant PF as portfolio (pgvector)
    participant AI as LLM
    participant DB as DB / S3

    C->>S: POST /sessions (portfolioId, jdUrl|jdText, focusProject...)
    S->>S: 입력 검증 (Validator)
    S->>T: 이용권 가용성 확인
    S->>J: JD URL이면 크롤링해 본문 확보
    S->>S: 직군·연차로 axis 가중치·tier·예산 계산
    S->>DB: 세션 저장 (status=PREPARING)
    S-->>C: 202 ACCEPTED { sessionId, status=PREPARING }
    S->>P: preload(sessionId) 비동기 트리거

    Note over P: 이하 비동기 (interviewPreloadTaskExecutor)
    P->>PF: 포트폴리오 청크 검색 (RAG, topK=10)
    P->>AI: 🟢 JD 키워드 추출
    P->>DB: 이전 면접 질문 이력 조회 (중복 회피용)
    P->>AI: 🟣 캐물지점(probe) 후보 추출 (최대 5개)
    P->>AI: 🟢 요약질문 음성 합성(TTS)
    P->>DB: 후보 + 요약질문(turn0) 저장, 음성 S3 업로드
    P->>DB: markReady() → status=IN_PROGRESS

    loop 준비 완료까지 폴링
        C->>S: GET /sessions/{id}/status
        S-->>C: PREPARING → ... → IN_PROGRESS
    end
```

**핵심 포인트**
- `focusProject`(집중 프로젝트) 자유입력이 없으면 직군 라벨로 검색 쿼리를 대체하고, 이때는 유사도 임계값 없이 topK로만 청크를 채웁니다.
- JD 키워드·이전 질문 이력·JD 오프너 소재 캐시는 **부가 정보**라 실패해도 preload 전체를 실패시키지 않고 로그만 남깁니다.
- preload 큐가 가득 차면(`RejectedExecutionException`) 즉시 `PRELOAD_FAILED`로 마킹합니다.

---

## 3. 면접 진행 (In Progress)

`IN_PROGRESS` 상태에서 **질문 음성 스트리밍 → 답변 업로드 → 채점·다음 질문 생성**을 한 턴으로 반복합니다. 첫 턴(turn 0)은 프로젝트 요약 질문이라 특수 처리됩니다.

### 3-1. 턴 반복 시퀀스

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant AS as AudioStreamController
    participant IC as InterviewController
    participant SVC as AnswerSubmitService
    participant AI as LLM
    participant DB as DB / S3

    loop 종료될 때까지 매 턴
        C->>AS: GET /questions/{qid}/audio/stream
        AS-->>C: 질문 음성(TTS, audio/mpeg) 스트리밍
        Note over C: 사용자가 답변 녹음 (m4a)
        C->>IC: POST /answers (multipart: audio=m4a, endType...)
        IC->>IC: m4a 바이트 포맷 검증 (아니면 400)
        IC->>SVC: submit(userId, command)
        SVC->>AI: 🟢 STT 변환 (Whisper)
        SVC->>AI: 🟣 라이브 턴 분석 (천장·캐물지점·모순)
        SVC->>SVC: 다음 axis·probe 선택 → 질문 문장 생성
        SVC->>DB: 답변·다음 질문·후보 상태 트랜잭션 저장
        SVC-)DB: 답변 음성 S3 아카이브 (비동기, 영상 합성용)
        SVC-->>C: { answerId, nextQuestion{ id, turnLevel, depthLevel } }
    end
```

### 3-2. 한 턴 내부 판정 로직

```mermaid
flowchart TD
    IN([답변 제출]) --> M{m4a 포맷 정상?}
    M -->|아니오| E400[400 INVALID_AUDIO_FORMAT]
    M -->|예| DUP{"같은 질문에<br/>답변 이미 존재?"}
    DUP -->|예| EDUP[409 ANSWER_ALREADY_SUBMITTED]
    DUP -->|아니오| TERM{"종료 신호?<br/>MANUAL/HARD_CAP/BACK_EXIT<br/>또는 wrap-up 답변"}
    TERM -->|예| ENDP[["종료 처리 →<br/>리포트 생성 트리거"]]
    TERM -->|아니오| T0{"turn 0<br/>요약 답변?"}
    T0 -->|예| FIRST["STT → 라이브분석<br/>→ 첫 CORE axis 선택"]
    T0 -->|아니오| SKIP{SKIP 턴?}
    SKIP -->|예| SK["분석 생략,<br/>스킵 컨텍스트만 기록"]
    SKIP -->|아니오| ANA["STT → 누적 실패율 갱신"]
    ANA --> RST{실패율 30% 초과?}
    RST -->|예| RESET[["STT_RESET →<br/>세션 INVALID 종료"]]
    RST -->|아니오| LIVE["🟣 라이브 턴 분석<br/>(천장/모순/구체성)"]
    FIRST --> NEXT
    SK --> NEXT
    LIVE --> NEXT["다음 axis·probe 선택<br/>→ 다음 질문 생성·저장"]
    NEXT --> OUT([다음 질문 응답])

    style ENDP fill:#e7d9f7,stroke:#8250df
    style RESET fill:#f8d7da,stroke:#c00
```

**핵심 개념**
- **axis(평가 축)**: `DEPTH/BOUNDARY/CONNECTION/TRADEOFF/CONFLICT/RESILIENCE` 6종. 직군·연차로 가중치·예산이 배분되고, 매 턴 "천장 도달 / 예산 소진 / 레드플래그·구체성"을 근거로 축을 유지하거나 전환합니다.
- **probe(캐물지점)**: 답변에서 더 파고들 지점. preload에서 미리 뽑은 후보 + 라이브 턴에서 새로 뽑은 후보를 병합해 다음 질문 소재로 선택합니다.
- 채택할 후보가 없으면 opener(여는 질문)를 생성합니다.
- 답변 음성 아카이브·문장 발화 시각 저장은 **부가 기능**이라 실패해도 면접 흐름을 막지 않습니다.

---

## 4. 면접 종료 및 리포트 생성

종료 턴이 처리되면 세션을 `COMPLETED`(또는 `INVALID`/`ABANDONED`)로 마킹하고, **리포트 생성을 비동기(`interviewReportTaskExecutor`)로 트리거**합니다.

```mermaid
sequenceDiagram
    autonumber
    participant SVC as AnswerSubmitService
    participant R as ReportGenerateService (@Async)
    participant AI as LLM
    participant TK as ticket
    participant DB as DB
    participant C as 클라이언트

    SVC->>DB: 종료 턴 저장, markCompleted(endType)
    SVC->>R: generate(sessionId) 비동기 트리거
    SVC-->>C: { ended=true, wrapUpMessage }

    Note over R: 이하 비동기 (interviewReportTaskExecutor)
    R->>DB: 채점 대상 턴(turn>0, 답변 존재) 수집
    alt 채점할 턴 없음
        R->>DB: INSUFFICIENT_ANALYSIS 리포트 저장
    else 정상
        R->>AI: 🟣 axis별 채점 (BARS scoring-bars.yaml)
        R->>AI: 🟣 레드플래그 확정 (red-flags.yaml)
        R->>R: cap 적용 → 종합점수·등급 산출
        R->>AI: 🟣 한 줄 요약(headline) 생성
        R->>AI: 🟣 리포트 카드(질문 의도·하이라이트) 생성
        R->>DB: Report(READY) + 축평가 + 레드플래그 + 카드 저장
    end
    R->>TK: 이용권 커밋(사용 확정)
    R->>DB: 질문 문장 발화 시각 생성 (#78)

    loop 리포트 완료까지 폴링
        C->>C: GET /sessions/{id}/report
    end
```

**핵심 포인트**
- **이용권 커밋 시점**: 세션 시작이 아니라 **리포트 생성 성공 시점**에 확정합니다(hold→commit).
- 채점 대상 턴이 없으면(조기 종료 등) `INSUFFICIENT_ANALYSIS`로 저장하되, 영상 대본 타임라인이 비지 않게 질문 발화 시각은 그대로 채웁니다.
- 종합점수는 **CORE 축 커버리지**가 충족되어야 산출됩니다. 미달이면 점수 없이 축 근거 기반 헤드라인만 제공합니다.
- 레드플래그는 축 점수에 **상한(cap)** 을 씌우거나 knockout으로 종합점수를 눌러 반영합니다.

---

## 5. 면접 영상 (병렬 트랙)

면접 진행과 별개로, 영상 전용 `raw.mp4`를 클라이언트가 S3에 직접 업로드하고, 서버가 답변·질문 음성을 FFmpeg로 합성합니다. `composited` 상태가 되어야 재생 URL이 노출됩니다.

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant VC as InterviewVideoController
    participant S3 as S3
    participant CP as CompositeService (@Async)

    C->>VC: POST /video/upload-url
    VC-->>C: presigned PUT URL
    C->>S3: raw.mp4 직접 업로드
    C->>VC: POST /video/complete
    VC->>VC: 커밋 후(AfterCommit) 합성 트리거
    VC-)CP: composite(userId, sessionId) 비동기
    CP->>S3: raw.mp4 + 답변/질문 음성 FFmpeg 합성
    CP->>S3: final.mp4 업로드, markComposited
    Note over C: GET /video/expiry 로 보관 만료 조회
```

---

## 6. API 요약

| 단계 | 메서드 · 경로 | 설명 |
|---|---|---|
| 준비 | `POST /` | 세션 생성 (202, PREPARING) |
| 준비 | `GET /{id}/status` | 준비 상태 폴링 |
| 진행 | `GET /{id}/questions/{qid}/audio/stream` | 질문 음성(TTS) 스트리밍 |
| 진행 | `POST /{id}/answers` | 답변 업로드(m4a) · 채점 · 다음 질문 |
| 진행 | `GET /{id}/resume` · `POST /{id}/resume` | 중단 세션 재개 조회/확정 |
| 진행 | `POST /{id}/abandon` | 세션 중단 |
| 리포트 | `GET /{id}/report` | 리포트 조회 |
| 리포트 | `GET /` | 지난 리포트 목록 |
| 영상 | `POST /{id}/video/upload-url` | 업로드용 presigned URL 발급 |
| 영상 | `POST /{id}/video/complete` | 업로드 완료 → 합성 트리거 |
| 영상 | `GET /{id}/video/expiry` | 영상 보관 만료 조회 |

---

_이 문서는 `interview` 모듈 코드 기준으로 작성되었습니다. 평가 축·루브릭 정의는 `src/main/resources/interview-rubric/`에서 관리합니다._
