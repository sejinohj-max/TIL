# 2026-12-18 TIL · Data Science Lv2 실전 머신러닝 · Streamlit 데이터 분석 웹앱

**학습 아티팩트:** [Streamlit 놀이터](https://sejinohj-max.github.io/TIL/artifacts/python/streamlit.html)
Rerun 시뮬레이터(슬라이더를 움직이면 app.py가 처음부터 다시 실행), 출력 컴포넌트·입력 위젯 체험판, 레이아웃 지도, CSV 업로드 미리보기, AirPassengers 날짜 변환기, session_state·캐싱 데모, VS Code 설치 13단계 체크리스트, 실습 과제 정답 코드, 퀴즈 12문제

## 오늘 배운 것 (요약)

- **Streamlit**은 Python만으로 데이터 분석·ML·AI 웹앱을 만드는 오픈소스 프레임워크. 코드를 모르는 사람도 브라우저에서 분석 결과와 모델을 쓸 수 있게 해 준다.
- **Client / Server**: 브라우저(Client)는 입력과 결과 표시, Python(Server)은 계산, Streamlit이 둘을 연결. 실습에선 둘이 같은 컴퓨터라 주소가 `localhost(127.0.0.1):8501`.
- 실행은 `python app.py`가 아니라 `streamlit run app.py`. 웹 서버가 계속 켜져 있어서 끌 때는 터미널에서 `Ctrl + C`.
- **컴포넌트**: `st.title/header/subheader`, `st.write`(만능 출력), `st.markdown`, `st.dataframe`(인터랙티브 표) vs `st.table`(정적 표), `st.metric`, `st.line_chart`(인덱스가 x축), `st.bar_chart`, `st.pyplot(fig)`.
- **위젯**: `text_input`, `number_input`, `selectbox`, `slider`, `radio`, `checkbox`, `file_uploader`, `button`. 위젯 함수의 반환값 = 지금 화면에 들어 있는 값.
- **Rerun**: 위젯 값이 바뀌면 app.py 전체가 맨 위부터 다시 실행된다. 그래서 `st.button`은 누른 직후 한 번의 재실행에서만 `True`.
- **Session State**(`st.session_state`)는 재실행을 넘어 사용자별로 값을 유지하고, **Caching**(`@st.cache_data`, `@st.cache_resource`)은 같은 입력의 무거운 계산을 반복하지 않게 한다.
- **레이아웃**: `st.sidebar`, `st.columns()`, `st.tabs()`, `st.expander()`, `st.container()`, `st.set_page_config(layout="wide")`.
- **파일 업로드**: `st.file_uploader(type=["csv"])` → `if uploaded_file is not None:` → `pd.read_csv(uploaded_file)`. 필요한 컬럼이 있는지는 따로 검증해야 한다.
- **AirPassengers 전처리**: `time`(1949.083333)의 정수부 = 연도, 소수부 × 12 → `round()` → +1 = 월. `round()`를 빼면 0.999996이 0으로 버려져 한 달씩 밀린다. 마지막에 `asfreq("MS")`로 월초 기준 월간 주기 설정.
- **실습 과제**: 업로드 → 전처리 → metric → 탭(그래프/원본/통계량) → 기간 선택 → ARIMA(p, d, q) 학습 → 실제값·예측값 그래프 → 다운로드, 결과는 session_state에 유지.

```python
import streamlit as st
import pandas as pd

uploaded_file = st.file_uploader("CSV 파일을 업로드하세요", type=["csv"])

if uploaded_file is not None:
    raw_data = pd.read_csv(uploaded_file)
    data = preprocess(raw_data)
    st.dataframe(data)
    st.line_chart(data["value"])

if "count" not in st.session_state:
    st.session_state["count"] = 0
if st.button("+1"):
    st.session_state["count"] += 1
```

## 돌아보기

- **Streamlit은 "이벤트"가 아니라 "처음부터 다시"였다.** 버튼을 누르면 그 부분만 실행될 줄 알았는데, 매번 파일 전체를 다시 읽는다는 걸 알고 나니 session_state와 캐시가 왜 필요한지 자연스럽게 이해됐다.
- **오늘은 코드보다 환경 설정에서 더 오래 걸렸다.** VS Code에서 가상환경을 만들고 인터프리터를 고르는데, 가이드에 3.12라고 적힌 게 내 컴퓨터엔 3.15로 떠서 막혔고, 클릭해도 아무 반응이 없는 것 같아 헷갈렸다. 갑자기 뜬 uv 설치 창도 무엇인지 몰라 멈췄다. 결국 Python(언어), .venv(프로젝트 상자), pip·uv(설치 도구)가 각각 다른 층이라는 걸 정리하게 됐다.
- **위쪽은 코드, 아래쪽은 명령어.** app.py 편집창과 터미널을 구분하는 게 처음엔 헷갈렸는데, 이 한 줄로 정리되니 이제 안 헷갈린다.
- **다음 할 일:** 실습 과제 정답 코드를 내 app.py로 돌려 보고, ARIMA와 SARIMA 예측선을 한 그래프에 겹쳐 비교하기.
