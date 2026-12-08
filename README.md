<div align="center">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a5f,100:0f8a7c&height=160&text=Hydraulics%20%26%20Pneumatics%20AI%20Agent&animation=fadeIn&fontColor=ffffff&fontSize=34&fontAlignY=38&desc=ISO%201219%20Circuit%20%C2%B7%20Flow%20Analysis%20%C2%B7%20Pressure%20Calculation&descAlignY=58&descSize=15" />
</div>

<div align="center">

# 🔧 유공압 회로 해석·생성 AI 에이전트 (pneuagent v10)

**회로 설명 + 아두이노 작동 코드 → ISO 1219 회로도 · 단계별 유체 흐름 · 압력·속도 계산**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino%20C-00979D?style=flat-square&logo=arduino&logoColor=white)
![SVG](https://img.shields.io/badge/ISO%201219%20SVG-FFB13B?style=flat-square&logo=svg&logoColor=black)

</div>

> 📝 이 저장소는 **울산대학교 기계자동차공학부 유공압공학 텀 프로젝트 기록용**입니다. 프로그램 전체(소스·예제·테스트)는 `pneuagent_10.zip`에 있으며, API 키는 포함되어 있지 않습니다.

---

회로 설명과 아두이노 작동 코드(C언어)를 넣으면 **ISO 1219 회로도**를 그리고, 코드가 실행되는 단계마다 **유체가 어디로 흐르는지**와 **압력·속도**를 계산하는 도구입니다. 공압과 유압 회로를 모두 다룹니다.
범용 LLM에 회로도를 그리게 하면 기호·포트 연결이 틀리고, 모르는 사양을 지어내며, 같은 입력에도 매번 결과가 달라집니다. 그래서 **LLM은 입력을 읽어 구조화하는 일만** 하고, 흐름 판정·회로도·계산은 **규칙 엔진**이 하도록 역할을 나눴습니다. 같은 입력이면 항상 같은 결과가 나오므로 손계산·실측과 비교할 수 있습니다.

## 🎯 프로젝트 목표

- **회로도 자동 생성**: 글 설명이나 회로 JSON에서 ISO 1219 기호·ISO 1219-2 배치·식별기호(0P1, 1V1, 1A1)를 갖춘 회로도(SVG)를 생성
- **단계별 흐름 해석**: 작동 코드의 `digitalWrite`·`delay` 순서를 따라 밸브 위치, 공급·배출·유지·진공, 실린더 전진·후진을 판정
- **압력·속도 계산**: 공압은 압력-시간 곡선, 유압은 실린더 속도·압력·릴리프 유량·동력을 계산해 손계산·실측과 비교
- **믿을 수 있는 AI 사용**: LLM이 읽은 결과를 규칙 파서와 교차 검증하고, 모르는 정보는 지어내지 않고 "확인 필요"로 되묻기

## 🗺 전체 아키텍처

```mermaid
flowchart LR
    IN["글 설명 · 작동 코드 · 데이터시트"] --> LLM["LLM (읽기만)<br/>회로 JSON · 핀 타임라인 · 사양"]
    IN --> PARSE["규칙 파서<br/>순차 코드를 직접 실행"]
    LLM <-->|교차 검증| PARSE
    LLM --> ENG["규칙 엔진<br/>밸브 유로 DB · 경로 탐색"]
    PARSE --> ENG
    ENG --> DIA["ISO 1219 회로도 (SVG)"]
    ENG --> CALC["공압 압력-시간<br/>유압 속도·압력·릴리프"]
```

| 단계 | 담당 파일 | 내용 |
|---|---|---|
| 구조화 | `agent/llm.py` | 설명 → 회로 JSON, 조건문 코드 → 핀 타임라인, 데이터시트 → 사양 |
| 입력 검증 | `agent/schema.py` | 부품·포트·배선 검사, 빠진 정보는 "확인 필요"로 표시 |
| 코드 해석 | `agent/arduino.py` | 순차 코드를 규칙 파서가 실행해 LLM 결과와 대조 |
| 흐름 판정 | `agent/engine.py` | 핀 → 릴레이/MOSFET → 밸브·펌프 ON/OFF → 유로 규칙 → 경로 탐색 |
| 회로도 | `agent/diagram.py` | ISO 기호 조립, 자동 배치, 단계별 밸브 위치·배관 색 표시 |
| 계산 | `agent/physics.py` `agent/hydraulics.py` | 공압 집중 정수 모델, 유압 정상 상태 계산 |

---

## 🎯 핵심 기능

<details open>
<summary><b>1. 밸브 유로 규칙 DB + 경로 탐색으로 흐름 판정</b></summary>

<br/>

밸브마다 위치별 유로를 표로 정의해 두고, 펌프에서 액추에이터까지 경로를 찾아 **공급 · 배출 · 유지 · 진공 · 전진 · 후진**을 판정합니다. 4/3·5/3 밸브의 중립 형식(closed, tandem, open, float 등), 양솔 밸브의 위치 기억, 셔틀(OR)·2압(AND) 논리 밸브도 같은 방식으로 처리합니다.

```python
# agent/engine.py — 2/2, 3/2 밸브: (형식, 상시 상태, 여자 여부) → 연결되는 포트 쌍
VALVE_RULES = {
    ("valve_3_2", "NC", False): [("2", "3")],   # 1 차단, 2→3 배기
    ("valve_3_2", "NC", True):  [("1", "2")],   # 1→2 공급, 3 차단
    ("valve_3_2", "NO", False): [("1", "2")],
    ("valve_3_2", "NO", True):  [("2", "3")],
}
# 4·5포트 밸브: 위치 a(솔레노이드 a 여자) / b(솔레노이드 b 여자)
PORT4 = {"a": [("P", "A"), ("B", "T")], "b": [("P", "B"), ("A", "T")]}
```

- 릴레이 논리 반전, PWM 사용, 배관 막힘, 역류 누설, 릴리프 없는 유압 회로 등을 **자동 경고**
- C 코드 없이 회로 설명만 넣어도 회로도가 나오며, 이때는 가능한 핀 조합을 모두 판정
</details>

<details open>
<summary><b>2. ISO 1219 회로도 자동 생성</b></summary>

<br/>

ISO 1219-1 기호를 조립하고 ISO 1219-2 배치(공급원 아래, 제어 밸브 가운데, 액추에이터 위)로 자동 배치합니다. 식별기호는 회로번호 + 부품코드 + 일련번호로 부여하고, 포트 번호는 ISO 11727(공압 1·2·3·4·5, 유압 P·T·A·B)을 따릅니다. 단계마다 밸브 칸 위치, 실린더 피스톤 위치, 배관 색(가압·배기·유지)이 바뀝니다.
</details>

<details open>
<summary><b>3. 공압·유압 계산 모델</b></summary>

<br/>

| 구분 | 모델 | 주요 식 |
|---|---|---|
| 공압 | 배관 네트 하나를 압력이 균일한 공기 덩어리로 보는 집중 정수 모델 | d(P·V)/dt = P_atm·Q, 밸브 유량은 Cv 식, 선형 음해 오일러 (Δt = 1 ms) |
| 유압 | 비압축성 작동유, 단계마다 정상 상태 | v = Q/A, 힘 평형 P = F/A, 오리피스 ΔP = ρ/2·(Q/(Cd·A))², 동력 L[kW] = P[bar]·Q[L/min]/600 |

값이 없으면 기본값을 가정하고, 가정한 값은 화면에 모두 표시하며 결과를 크게 좌우하는 값은 "확인 필요"로 따로 알립니다.
</details>

<details open>
<summary><b>4. LLM 구조화 + 정확도 측정 도구</b></summary>

<br/>

Claude API를 도구 호출(`submit_analysis`) 방식의 구조화 출력으로 받고, 모르는 정보는 추측하지 않고 질문으로 돌려주도록 지시했습니다. 정답표와 비교해 항목별로 채점하는 측정 도구(`tools/eval_llm.py`)를 함께 만들어 18개 사례 × 3회를 측정했습니다.
</details>

---

## 🖼 결과 화면

규칙 엔진만으로 예제를 실행한 결과입니다(API 키 불필요).

### 공압 — 3/2 NC 밸브 + 소프트 액추에이터 (예제 01)

<p align="center">
  <img src="./assets/circuit-pneumatic.png" width="40%" alt="공압 회로도 - 공급(가압) 단계" />
  <img src="./assets/chart-pneumatic.png" width="55%" alt="예상 압력-시간 곡선" />
</p>
<p align="center"><sub>공급(가압) 단계 회로도 (P1 → V1 1→2 → A1, 58 kPa) · 예상 압력-시간 곡선</sub></p>

### 유압 — 4/3 클로즈드 센터 밸브 + 복동 실린더 (예제 11)

<p align="center">
  <img src="./assets/circuit-hydraulic.png" width="95%" alt="유압 회로도 - 실린더 전진 단계" />
</p>
<p align="center"><sub>실린더 전진 단계 — 전진 속도 102 mm/s, 압력 40.7 bar, 행정 끝 도달 후 릴리프 운전</sub></p>

---

## ✅ 검증 결과

| 항목 | 결과 |
|---|---|
| LLM 구조화 정확도 | 18개 사례 × 3회, 2,338개 항목 중 2,293개 정답 (**98.1%**) |
| 유압 계산 vs 손계산 | 21개 항목 일치, 최대 오차 0.27% (예제 11·12) |
| 공압 계산 vs 해석해 | 저항 0 조건에서 0.3 kPa 이내 |
| 흐름 판정 vs 공개 문서 | Programmable-Air 7단계, Soft Robotics Toolkit 35개 상태 모두 일치 |
| 실제 공압 장치 실측 | 공급 끝 압력이 예측보다 21% 낮음, 유지 구간 불일치 (연결부 누설로 추정) |
| 자동 테스트 | 엔진 31개, 채점기 7개 통과 |

개발에는 Claude를 코드 작성 보조로 사용했고, AI가 작성한 코드는 손계산·규칙표·답을 아는 입력과 대조해 7건의 오류를 찾아 고쳤습니다.

## ⚠️ 한계

- 실측 비교는 공압 장치 1대뿐이며 누설로 차이가 났습니다. 유압 실측은 없습니다.
- 계산은 누설·전환 지연·압축성을 넣지 않은 이상화 모델입니다.
- 일부 기호(소프트 액추에이터, FRL 등)는 간략 기호입니다.
- 비례·서보 밸브, 유압 모터, 축압기, 가변용량 펌프는 지원하지 않습니다.

## 📁 저장소 구조

```
.
├─ README.md
├─ pneuagent_10_전체정리.md    구조 · 지원 부품 · 판정 규칙 · 계산식 · 검증 · 레퍼런스 · 한계
├─ pneuagent_10.zip           프로그램 전체 (소스, 예제 14개, 테스트, 정확도 측정 도구, 문서)
└─ assets/                    결과 화면 (회로도, 압력 곡선)
```

## ⚙️ 빠른 실행

```
unzip pneuagent_10.zip
cd pneuagent
python app.py               # http://127.0.0.1:8765/ 접속
```

- 파이썬 표준 라이브러리만 사용하므로 pip 설치가 필요 없습니다. Python 3.11, 3.13에서 확인했습니다.
- 예제를 불러와 **규칙 엔진만 실행**을 누르면 API 키 없이 동작합니다.
- **AI 분석**(글 설명·조건문 코드·데이터시트 해석)에는 Claude API 키가 필요하며, 화면의 입력 칸 또는 환경변수 `ANTHROPIC_API_KEY`로 넣습니다. 키는 코드에 저장되지 않습니다.

```
python tests/test_engine.py     # 엔진 테스트 31개
python tests/test_eval.py       # 채점기 테스트 7개
```

---

## 📚 적용 규격과 주요 레퍼런스

- ISO 1219-1 (기호), ISO 1219-2 (회로도 배치·식별기호), ISO 11727 (포트 번호)
- 공압 밸브 유량: SMC 카탈로그 JIS B 8390 식과 같은 형태
- 유압: 연속 방정식, 힘 평형, 오리피스 식
- 흐름 판정 대조: [Programmable-Air/Code](https://github.com/Programmable-Air/Code), Soft Robotics Toolkit
- 코드별 상세 레퍼런스는 [`pneuagent_10_전체정리.md`](./pneuagent_10_전체정리.md) 10장을 참고하세요.
