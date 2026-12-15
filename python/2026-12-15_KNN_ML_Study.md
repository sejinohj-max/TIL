# TIL 2026-12-15 | KNN 실습 + Study 데이터 이탈 예측

## 오늘 배운 것

### 1. KNN (05_KNN 실습)
📎 [KNN 실습 해부 (아티팩트)](https://sejinohj-max.github.io/TIL/artifacts/python/2026-12-15_knn.html)

- KNN은 `fit` 때 데이터를 **저장만** 하고, `predict` 때 가까운 이웃 k명에게 물어 다수결로 정한다. 그래서 학습은 거의 0초, 예측이 느리다.
- 붓꽃 데이터에서 `n_neighbors=80`이면 정확도가 0.63으로 무너진다. 훈련 데이터가 40:41:39로 나뉘어서, virginica 꽃이 물어보면 versicolor 41명과 virginica 39명이 전원 투표하고 **41:39로 항상 versicolor가 이기기** 때문.
- k가 너무 크면 이웃 의견이 아니라 “인원 많은 클래스”가 이긴다. `weights="distance"`를 주면 k=80이어도 1.00으로 회복된다.

### 2. Study 데이터 이탈 예측 (Lv2_ML_Study)
📎 [Study 데이터 이탈 예측 해부 (아티팩트)](https://sejinohj-max.github.io/TIL/artifacts/python/2026-12-15_ml_study_churn.html)

- 이탈자가 2.9%뿐인 불균형 데이터. 원본 그대로 학습하면 로지스틱·SVC가 **전원 “잔류”로 찍고 정확도 0.97**을 받는다. 이탈자는 0명 찾음.
- Train만 1:1로 **언더샘플링**하면 정확도는 0.55~0.69로 떨어지지만 이탈자를 약 60% 찾는다. Test는 현실 비율 그대로 둔다.
- `precision_score` 등은 기본이 `pos_label=1`(잔류) 기준 → 이탈 기준으로 보려면 `pos_label=0`.
- `classification_report`는 0, 1 두 줄을 다 보여 준다. SVC 기준 이탈 recall 0.58, precision 0.05 = 경보 20번 중 1번만 진짜. 그래도 무작위보다 약 1.9배 잘 골라낸다.
- 모델 차이는 “얼마나 외우느냐”로 설명된다. 결정나무는 Train 정확도 0.999로 다 외워서 헛경보 최다(2,241명), SVC는 매끄러운 경계로 헛경보 최소(1,515명).
- KNN 이웃 수는 `KNeighborsClassifier(n_neighbors=151)`처럼 바꾼다. k=5 → 151이면 헛경보가 약 440명 준다. k=101~251은 사실상 같은 성능.

```python
knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train, y_train)
pred = knn.predict(X_test)
print(classification_report(y_test, pred,
                            target_names=["Churn(0)", "Retained(1)"],
                            zero_division=0))
```

## 오늘 만난 에러

| 에러 | 원인 | 해결 |
|---|---|---|
| `NameError: name 'KNeighborsClassifier' is not defined` | 세션이 새로 시작돼서 import가 날아감 | 런타임 → 이전 셀 실행 (Ctrl + F8) |
| `ValueError: Number of classes, 3, does not match size of target_names, 2` | 같은 노트북에서 붓꽃 코드를 돌려 `y_test`가 붓꽃(0, 1, 2)으로 덮어씌워짐 | 세션 다시 시작 후 Study 셀만 다시 실행 |
| `NameError: name 'prediction' is not defined` | 예측 결과는 `pred`로 저장해 놓고 `prediction`으로 부름 | 변수 이름 통일 |
| `TypeError: 'NoneType' object is not callable` | `print(classification_report)(y_test, pred)`처럼 괄호 위치가 틀림 | `print(classification_report(y_test, pred))` — 안쪽부터 완성해서 밖으로 감싸기 |

## 돌아보기

- **정확도 97%가 제일 위험한 숫자였다.** 숫자만 보면 훌륭한데, 정작 찾고 싶은 이탈자는 한 명도 못 찾았다. 앞으로 결과를 볼 때 “내가 찾고 싶은 클래스의 recall”부터 확인하기.
- **붓꽃 k=80과 Study 데이터는 같은 병이었다.** 다수결 모델은 인원 많은 쪽으로 쏠린다. 오전에 붓꽃으로 원리를 이해해 둔 덕에 오후 불균형 데이터가 쉽게 읽혔다.
- **에러의 절반은 “노트북 상태” 문제였다.** 코드가 틀린 게 아니라 세션이 끊기거나 다른 실습 변수가 섞여서 났다. 실습마다 노트북 분리, `NameError`가 나면 먼저 위 셀을 다 돌렸는지 확인.
- **모델 순위는 헛경보로 갈렸다.** 찾은 이탈자는 86~93명으로 비슷했고, 진짜 차이는 헛경보(1,515 vs 2,241)였다. 작은 차이를 운과 구분하려면 교차검증이 필요하다는 것도 알게 됨.
- 다음에 궁금한 것: features에서 Month를 뺀 이유, `GridSearchCV`로 k 고르기, 언더샘플링 말고 오버샘플링·`class_weight`.
