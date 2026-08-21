# 루브릭 & 프롬프트 참고 자료

면접 진행·채점에서 **LLM 시스템 프롬프트에 고정 삽입**되는 평가 기준·꼬리질문 생성 원칙 문서를 정리한 페이지입니다. 이 기준들은 코드가 아니라 **`src/main/resources/interview-rubric/`** 의 리소스 파일에서 단일 출처로 관리됩니다.

> 평가 기준(무엇을 몇 점 주나)이나 꼬리질문 생성 로직을 바꾸려면 **코드가 아니라 이 YAML/MD를 수정**하세요. 관련 도메인 흐름은 [면접 플로우](Interview-Flow) 문서를 함께 보세요.

---

## 0. 리소스 한눈에 보기

리소스는 **사용 시점**에 따라 두 갈래로 나뉩니다. 면접 진행 중 프롬프트에는 `axes.yaml`만 세션 시작 시 1회 캐싱되어 매 턴 재사용되므로, 채점 전용 기준(BARS·레드플래그)은 별도 파일로 분리해 관심사를 섞지 않습니다.

```mermaid
flowchart LR
    subgraph P["🟣 면접 진행 중 (매 턴 재사용)"]
      A1["axes.yaml<br/>6대 평가 축"]
      A2["principles.yaml<br/>꼬리질문 원칙 P1~P24"]
      A3["ceiling-fewshot.md<br/>천장 판별 예시"]
    end
    subgraph R["🟣 채점·리포트 생성 시"]
      B1["scoring-bars.yaml<br/>축별 4점 BARS"]
      B2["red-flags.yaml<br/>레드플래그 5종"]
    end

    A1 --> LT["LiveTurnAnalyzer<br/>(캐물지점·천장·모순)"]
    A2 --> LT
    A3 --> LT
    A1 --> PE["ProbeCandidateExtractor<br/>(preload 후보 추출)"]
    A1 --> QG["QuestionTextGenerator<br/>(질문 문장 생성)"]
    B1 --> SC["AxisReportScorer<br/>(축 채점)"]
    B2 --> RF["RedFlagReconciler<br/>(레드플래그 확정)"]
    A2 --> RC["ReportCardContentGenerator<br/>(리포트 카드)"]
```

### 리소스 → 프롬프트 매핑

| 리소스 | 무엇을 정의 | 사용 시점 | 사용 어댑터(프롬프트) |
|---|---|---|---|
| `axes.yaml` | 6대 평가 축의 관점·검증 질문 | 진행 중 | LiveTurnAnalyzer · ProbeCandidateExtractor · QuestionTextGenerator |
| `principles.yaml` | 꼬리질문 생성 원칙 P1~P24 + 직군 프로파일 | 진행 중 · 리포트 | LiveTurnAnalyzer · ReportCardContentGenerator |
| `ceiling-fewshot.md` | "천장(더 캐물 가치 없음)" 판별 few-shot | 진행 중 | LiveTurnAnalyzer |
| `scoring-bars.yaml` | 축별 1~4점 행동 앵커 + 캐묻기 종료 조건 | 채점 | AxisReportScorer |
| `red-flags.yaml` | 채점 신뢰도 훼손 신호 5종과 효과 | 리포트 | RedFlagReconciler |

---

## 1. `axes.yaml` — 6대 평가 축

모든 질문·채점의 뼈대. 각 축은 "무엇을 관찰하는가(perspective)"와 "결국 확인하려는 게 뭔가(verification_question)"를 함께 가집니다.

| 축(TestType) | 라벨 | 관점 |
|---|---|---|
| `DEPTH` | ① 깊이 | 한 주제·결정을 원인·작동 원리까지 얼마나 팠나 |
| `BOUNDARY` | ② 경계·규모 | 다룬 규모와 한계·예외를 얼마나 의식하나 |
| `CONNECTION` | ③ 연결 | 한 결정이 시스템·팀·지표와 어떻게 얽히는지 파급을 보나 |
| `TRADEOFF` | ④ 대안·우선순위 | 다른 선택지를 보고 왜 이걸 골랐나, 무엇을 먼저 두었나 |
| `CONFLICT` | ⑤ 갈등 | 이해·입장 충돌을 어떻게 다뤘나 |
| `RESILIENCE` | ⑥ 성장·복원력 | 실패·역경에서 무엇을 배우고 회복했나 |

- 직군·연차로 축별 **가중치·tier(CORE/…)·예산(budget)** 이 배분되고, 면접은 이 축들을 옮겨 다니며 진행됩니다.
- 진행 중 프롬프트에 세션 시작 시 1회 캐싱되어 매 턴 재사용됩니다.

---

## 2. 꼬리질문(probe) 생성 기준

"어떤 답변에 어떻게 파고들 것인가"는 세 리소스가 함께 결정합니다.

### 2-1. `principles.yaml` — 꼬리질문 생성 원칙 P1~P24

축별로 "이럴 땐 이렇게 캐물어라"를 전술 카드처럼 정의합니다. 각 원칙은 `id · axis · name · example`을 가집니다.

| 축 | 공통 원칙(P1~P20) | 예시 |
|---|---|---|
| depth | P1~P4 | P2 근본원인까지 반복 추궁(5 Whys), P4 비전문가에게 설명시키기(파인만) |
| boundary | P5~P7 | P5 반사실적 조건 주입, P7 실패 모드 강제 |
| connection | P8~P10 | P8 So-what 래더링, P9 파급효과 추적 |
| tradeoff | P11~P13 | P12 반대 옹호(악마의 변호인) |
| conflict | P14~P17 | 상대 이해관계 파악·설득 수단 |
| resilience | P18~P20 | 신념 수정·회복·피벗 |

**직군별 차등 원칙(P21~P24)** — `job_role_profiles`로 MVP 6직군(BACKEND·FRONTEND·IOS·ANDROID·DATA_ENGINEER·INFRA_SRE)에 `REQUIRED | RECOMMENDED`로 적용:

| 원칙 | 축 | 성격 |
|---|---|---|
| P21 | boundary | 규모·파편화 관점 (백엔드는 REQUIRED) |
| P22 | tradeoff | 강제 삭감(무엇부터 버릴 수 있나) |
| P23 | resilience | — |
| P24 | tradeoff | 대부분 직군 REQUIRED |

> 세션 시작 시 `jobRole`로 프로파일을 1회 조회해 시스템 프롬프트에 포함, 이후 매 턴 재사용합니다.

### 2-2. `ceiling-fewshot.md` — 천장 판별 few-shot

"이 답변은 더 캐물어도 새 깊이가 안 나온다(천장)"를 판별하는 기준을 **실제 답변 예시**로 캘리브레이션합니다. 각 질문마다 천장의 두 모습을 대조로 보여줍니다.

- **위로 닿아 멈춤**: 구체적 근거·인과까지 자력 도달 → 높은 평가로 멈춤
- **못 올라가 멈춤**: 재질문에도 같은 말 반복 → 낮은 평가로 멈춤

> 천장에 도달하면 그 축을 **완료 처리하고 다음 축으로 전환**합니다(또는 예산 소진 시 전환). 서술형이라 구조화 없이 원문 그대로 프롬프트에 삽입됩니다.

### 2-3. 캐묻기 종료 조건 (`scoring-bars.yaml`의 `probe_end_condition`)

각 축에는 "여기까지 왔으면 그만 캔다"는 종료 조건이 함께 정의돼 있습니다.

| 축 | probe_end_condition |
|---|---|
| depth | '왜' 3연속에 새 깊이 없음 |
| boundary | 추론 시도가 2회 연속 실패하는 지점 |
| connection | So-what 3단계 상향 후 |
| tradeoff | 반대옹호(P12)+강제삭감(P22) 2축 반응으로 판별 |
| conflict | 상대 이해관계+설득수단 2축 확인 |

---

## 3. 평가(채점) 기준

### 3-1. `scoring-bars.yaml` — 축별 4점 BARS

채점 시 각 축에 1~4점을 부여하는 **행동기준평정척도(BARS)**. 공통 척도 위에 축별 행동 앵커가 얹힙니다.

**공통 4점 척도**

| 점수 | 의미 |
|---|---|
| 1 | 미흡 — 표면·암기·간접. 한 단계만 물어도 막힘 |
| 2 | 기초 — 본인 경험은 있으나 1차 수준에서 정지 |
| 3 | 우수 — 근거 있는 2~3단계 사고, 트레이드오프 인지 |
| 4 | 탁월 — 근본까지 자력 도달 + 일반화·메타인지·맥락 적응 |

**축별 앵커 예시** (depth 기준): 1점 "버즈워드·주어 흐림" / 4점 "근본 원인에 스스로 도달 + 쉬운 설명 가능(P4 던졌을 때 관찰)". 나머지 축도 각 점수의 관찰 가능한 행동으로 정의돼 있습니다.

### 3-2. `red-flags.yaml` — 레드플래그 5종

채점 신뢰도를 훼손하는 신호. 확정되면 **축 점수 상한(cap)**, **knockout(종합 등급 강등)**, **exposed(헤드라인 노출)** 로 반영됩니다.

| type | 라벨 | 영향 축 | cap | knockout | exposed |
|---|---|---|---|---|---|
| `FABRICATION` | 날조 | DEPTH | 1 | ✅ | ✅ |
| `BUZZWORD_SALAD` | 버즈워드 샐러드 | DEPTH | 2 | — | — |
| `BLAME_SHIFTING` | 전적 책임 전가 | CONFLICT, RESILIENCE | 2 | — | — |
| `CONTRADICTION` | 일관성 붕괴 | 전체 신뢰도 | — | — | ✅ |
| `PERFECT_NARRATIVE` | 무결점 서사 | 전체 신뢰도 | 2 | — | ✅ |

- **cap**: 해당 축 점수의 상한. 여러 개면 최솟값 적용.
- **knockout**: 종합 등급을 강등(날조만 해당).
- **exposed**: 리포트 헤드라인을 `SEVERE_RED_FLAG` 분기로 전환(지어냄·앞뒤 모순·무결점 서사 3종).
- 확정 전 반드시 **[턴 원문] 전체 맥락을 재대조**해 STT 오인식 오탐을 방어하고, 지원자가 스스로 정정(`corrected`)했거나 재탐침으로 해소된 경우는 확정하지 않습니다.

### 3-3. 종합 점수 산출 (참고)

축 점수(cap 적용 후) × 축 가중치로 종합 점수·등급을 계산하되, **CORE 축 커버리지**가 충족되어야 산출됩니다. 미달이면 점수 없이 축 근거 기반 헤드라인만 제공하고 `INSUFFICIENT_ANALYSIS`로 처리합니다. (계산 로직은 `CompositeScoreCalculator` 도메인)

---

## 4. 파일 위치 요약

```
src/main/resources/interview-rubric/
├── axes.yaml            # 6대 평가 축 (진행+채점 공통 뼈대)
├── principles.yaml      # 꼬리질문 원칙 P1~P24 + 직군 프로파일
├── ceiling-fewshot.md   # 천장 판별 few-shot
├── scoring-bars.yaml    # 축별 4점 BARS + 캐묻기 종료 조건
└── red-flags.yaml       # 레드플래그 5종 카탈로그
```

프롬프트 조립 코드: `src/main/java/com/yapp/d14/interview/adapter/out/integration/anthropic/*Adapter.java`

_이 문서는 리소스 파일 기준으로 작성되었습니다. 기준을 바꿀 땐 코드가 아니라 위 파일을 수정하세요._
