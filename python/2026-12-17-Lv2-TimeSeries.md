# 2026-12-17 TIL · Data Science Lv2 실전 머신러닝 · 시계열 데이터 분석

**학습 아티팩트:** [시계열 놀이터](https://sejinohj-max.github.io/TIL/artifacts/python/timeseries.html)
조립판(추세·계절성·주기성·노이즈 섞고 차분해 보기), 정상/비정상 맞히기 게임, 차분 계산기, 모델 동물원, 슬라이딩 윈도우 체험, 퀴즈 9문제

## 오늘 배운 것 (요약)

- **시계열 데이터**는 시간 순서대로 기록된 데이터. 순서가 의미를 가진다. 시계열 ⊂ 시퀀스 데이터(텍스트 문장, GPS 좌표도 시퀀스).
- 시계열의 블록은 **추세**(장기 평균 수준의 이동), **계절성**(고정 간격 반복), **주기성**(불규칙 간격 파도), **불규칙**(노이즈). 바탕에 자기상관이 깔려 있다.
- **정상성** = 평균·분산·공분산이 시간에 따라 변하지 않는 상태. AR·MA·ARIMA 같은 통계 모델은 정상성을 전제로 한다.
- **ADF 검정**: 귀무가설이 "비정상". p ≤ 0.05이거나 ADF 통계량 < 임계값이면 기각 → 정상. 테슬라 주가는 p = 0.6287이라 비정상.
- **차분** `diff[t] = ts[t] − ts[t−1]`로 추세를 지운다. 예측 결과는 누적합으로 원래 스케일에 복원한다. 1차 차분은 계절성은 못 지운다.
- **ARIMA(p, d, q)** = AR(과거 값) + I(차분 횟수) + MA(과거 예측 오차). SARIMA는 + 계절성, SARIMAX는 + 외생 변수.
- **Prophet**은 `ds`, `y` 열로 추세·계절성을 알아서 분해한다. **LSTM**은 여러 x 변수와 비선형 관계를 배우지만 데이터가 적으면 과적합 위험.
- **슬라이딩 윈도우**로 시계열을 X(창), Y(다음 값) 쌍으로 만든다. 쌍 개수 = `len(series) − window_size`. 기온 실습은 30일 → 31일째.
- 전략: ARIMA로 baseline → Prophet·XGBoost와 비교 → 딥러닝으로 고도화.

```python
from statsmodels.tsa.stattools import adfuller
result = adfuller(df_tsla.values)   # result[0] 통계량, result[1] p-value
ts_diff = ts.diff().dropna()

def create_dataset(series, window_size):
    X, Y = [], []
    for i in range(len(series) - window_size):
        X.append(series[i:i + window_size])
        Y.append(series[i + window_size])
    return np.array(X), np.array(Y)
```

## 돌아보기

- **ADF의 귀무가설이 "비정상"이라는 게 처음엔 거꾸로 느껴졌다.** 기본값을 "비정상"으로 두고, 증거가 있어야 "정상"이라고 말한다는 순서로 보니 이해가 됐다.
- **차분 한 번이면 다 해결되는 줄 알았다.** 계절성은 1차 차분 뒤에도 남고, 흔들림이 커지는 데이터는 로그 변환이 먼저라는 걸 조립판에서 직접 눌러 보며 알았다. AirPassengers에서 ARIMA가 약했던 이유도 같은 이야기였다.
- **슬라이딩 윈도우는 "시계열에는 원래 X, Y가 없다"는 문제의 답이었다.** 지금까지 배운 지도학습 모델을 시계열에 쓰려면 결국 문제집을 이렇게 만들어야 한다.
- **다음 할 일:** 기온 실습 노트북에서 window size(30)와 forecast_terms를 바꿔 가며 예측 오차 비교해 보기.
