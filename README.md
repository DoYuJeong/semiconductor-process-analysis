<h1 align="center">반도체 공정 데이터 분석</h1>

<p align="center">
  <b>공정 조건과 불량의 관계를 분석하고 수율 개선 방안을 탐색한 팀 프로젝트</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&amp;logo=pandas&amp;logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&amp;logo=numpy&amp;logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&amp;logo=scipy&amp;logoColor=white" alt="SciPy" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&amp;logo=scikitlearn&amp;logoColor=white" alt="scikit-learn" />
</p>

<p align="center">
  <a href="docs/project_presentation.pptx">발표자료</a> ·
  <a href="docs/demo.mp4">시연 영상</a> ·
  <a href="notebooks">분석 노트북</a>
</p>

---

## 1. 프로젝트 소개

반도체 제조 공정 데이터를 활용해, **공정 경로·생산 부하·운전 조건과 품질의 관계를 분석한 POSCO AI BigData 팀 프로젝트**입니다.

공정별 데이터를 통합하고 공정 이력을 파생변수로 표현한 뒤, 공정 안정성·경로별 불량률·운전 인자의 분포를 탐색했습니다. 팀에서는 분류 모델을 비교하고, 분석 결과를 바탕으로 모니터링과 작업 조건·투입 경로 개선 방안을 제안했습니다.

| 항목 | 내용 |
| :--- | :--- |
| 프로젝트 유형 | 제조 공정 데이터 분석 및 불량 예측 팀 프로젝트 |
| 교육 과정 | POSCO AI BigData 아카데미 24기 · B반 1조 |
| 발표일 | 2023.11.17 |
| 팀 구성 | 김은아 · 도유정 · 박경한 · 박동한 · 이도훈 · 이혜민 |
| **나의 담당** | **데이터 전처리 · 파생변수 생성 · 공정 조건 분석** |

### 분석 대상

| 구분 | 확인한 내용 |
| :--- | :--- |
| 공정 흐름 | 산화·포토·식각·이온 주입·검사 등 공정 이력 |
| 공정 안정성 | 관리도와 불량 수를 통한 공정 상태 탐색 |
| 생산 부하 및 경로 | 경로별 생산 부하와 Chamber 조합별 불량률 |
| 운전 조건 | 양품·불량의 운전 인자 분포와 조건별 차이 |
| 품질 예측 | 불량 여부를 대상으로 한 분류 모델 비교 |

---

## 2. 주요 기능

| 분석 기능 | 구현 및 검토 내용 |
| :--- | :--- |
| **공정 데이터 통합** | 공통 식별자를 기준으로 공정별 데이터를 병합 |
| **파생변수 생성** | 공정 경로와 운전 조건을 분석 가능한 변수로 표현 |
| **공정 안정성 분석** | 관리도, 불량 수 및 공정별 상태 탐색 |
| **경로·조건 분석** | 경로 조합별 불량률과 양품·불량의 운전 조건 비교 |
| **불량 예측 모델 비교** | 로지스틱 회귀, 의사결정나무, 랜덤 포레스트 등 분류 모델 평가 |
| **개선안 제안** | 모니터링·알림·작업 조건 조정·생산 실적 기반 경로 추천 방안 검토 |

### 분석 화면

당시 노트북에 저장된 출력에서 추출한 그래프입니다.

| 공정 조건 비교 | 경로 조합별 불량률 분포 |
| :---: | :---: |
| ![산화 온도에 따른 양품·불량 박스플롯](assets/oxidation-temperature-boxplot.png) | ![경로 조합별 불량률 분포](assets/path-defect-distribution.png) |

---

## 3. 데이터와 처리 과정

### 입력 데이터

| 구분 | 주요 식별자·컬럼 | 역할 |
| :--- | :--- | :--- |
| 공정별 데이터 | `No_Die`, `Lot_Num`, `Wafer_Num`, `Datetime` | 공정 데이터 병합 및 이력 연결 |
| 공정 경로 | 단계별 Chamber 식별자 | 경로 조합 구성 및 비교 |
| 운전 조건 | `Line_CD`, `Selectivity`, `resist_target` 등 | 조건 변수 생성과 품질 관계 분석 |
| 품질 정보 | `Target_195` | 불량 여부 분류 모델의 분석 대상 |

저장소에는 당시 분석 노트북과 저장 출력, 발표자료, 시연 영상이 포함되어 있습니다. 원본·중간 CSV 데이터는 포함되어 있지 않습니다.

### 처리 흐름

1. **데이터 통합:** 공통 식별자를 기준으로 공정 데이터를 병합합니다.
2. **조건 표현:** Chamber 이력으로 경로를 구성하고 운전 조건을 파생변수로 만듭니다.
3. **흐름 분석:** 공정 안정성과 경로별 생산 부하를 탐색합니다.
4. **조건 비교:** 양품·불량의 운전 인자 분포, 경로별 불량률 및 통계적 차이를 분석합니다.
5. **모델 비교:** `Target_195`를 대상으로 분류 모델의 정밀도·재현율·F1-score 등을 비교합니다.
6. **개선안 정리:** 분석 결과를 모니터링, 작업 조건 검토와 투입 경로 개선안으로 연결합니다.

### 파생변수 생성 기준

| 파생변수 | 코드에 구현된 기준 |
| :--- | :--- |
| `Path` | 5개 단계의 Chamber 식별자를 문자열로 연결 |
| `Path_Num` | `Path`를 `LabelEncoder`로 인코딩 |
| `Line_CD_target_new` | `25 ≤ Line_CD < 55`이면 0, 그 외에는 1 |
| `Selectivity_target` | `Selectivity < 1`이면 1, 그 외에는 0 |
| `resist_target_` | `0.9 ≤ resist_target ≤ 1.1`이면 1, 그 외에는 0 |

위 기준은 당시 분석 코드의 규칙입니다. 변수마다 0·1의 의미가 다르며, `resist_target_`는 다른 두 조건 변수와 판정 방향이 다릅니다.

---

## 4. 구현 내용

### 나의 담당 역할

**데이터 전처리·파생변수 생성·공정 조건 분석**을 담당했습니다.

| 구현 영역 | 담당 내용 | 관련 노트북 |
| :--- | :--- | :--- |
| **데이터 전처리** | 공정별 데이터의 식별자와 컬럼을 확인하고 분석 가능한 형태로 통합 | [데이터 통합](notebooks/00_merge_and_path_features.ipynb), [공정 조건 전처리](notebooks/01_process_condition_features.ipynb) |
| **파생변수 생성** | 공정 경로와 조건 충족 여부를 표현하는 변수 생성 | [경로 변수](notebooks/00_merge_and_path_features.ipynb), [조건 변수](notebooks/01_process_condition_features.ipynb) |
| **공정 조건 분석** | 양품·불량의 운전 인자 분포와 공정 조건을 비교해 개선 후보 탐색 | [조건 구간 분석](notebooks/06_optimal_condition_ranges.ipynb), [통계 검정](notebooks/13_statistical_tests.ipynb) |

### 팀의 분석 및 모델 비교

모델 비교와 경로 추천은 **팀 공동 결과**입니다. 아래 수치는 발표자료 14번 슬라이드에 기록된 값입니다.

| 모델 | 정확도 | 정밀도 | 재현율 | F1-score |
| :--- | ---: | ---: | ---: | ---: |
| 로지스틱 회귀 | 0.949 | 1.000 | 0.071 | 0.133 |
| 의사결정나무 | 0.939 | 0.714 | 0.270 | 0.392 |
| **랜덤 포레스트 — 발표에서 선정** | **0.984** | **0.917** | **0.786** | **0.846** |
| SVM | 0.973 | 0.889 | 0.571 | 0.696 |
| 부스팅¹ | 0.984 | 0.917 | 0.786 | 0.846 |
| KNN | 0.973 | 0.889 | 0.571 | 0.696 |

¹ 발표자료의 `XGBoost` 표기와 달리, 제공된 코드는 scikit-learn의 `GradientBoostingClassifier`를 사용합니다.

랜덤 포레스트의 최종 저장 출력은 **평가 표본 256개·불량 클래스 14개**에 대한 결과입니다. 당시 저장 출력과 발표자료를 정리한 값이며, 저장소 구성 과정에서 다시 학습한 결과는 아닙니다.

### 개선안 제안

- 공정 상태를 확인하는 모니터링·알림 방안
- 양품·불량의 운전 조건 비교를 통한 작업 조건 검토
- 생산 실적과 경로별 불량률을 고려한 투입 경로 추천

발표자료에는 조건 변경 시 예측 불량률 **5.15% → 0.89%**를 제시합니다. 이는 팀의 분석·예측 시나리오이며, 실제 양산 적용으로 검증한 개선 실적은 아닙니다.

---

## 5. 기술 스택 및 폴더 구조

### 기술 스택

| 기술 | 활용 |
| :--- | :--- |
| **Python** | 공정 데이터 처리 및 분석 로직 |
| **Pandas · NumPy** | 데이터 병합, 필터링, 파생변수 생성 및 수치 처리 |
| **Matplotlib · Seaborn** | 관리도, 분포 및 공정 조건 비교 시각화 |
| **SciPy · statsmodels** | 통계 검정 및 통계 분석 |
| **scikit-learn** | 경로 인코딩과 분류 모델 비교 |
| **Jupyter Notebook** | 단계별 분석 코드와 결과 기록 |

### 폴더 구조

```text
semiconductor-process-analysis/
├── README.md
├── requirements.txt                  # 노트북에서 사용한 라이브러리 목록
├── notebooks/                        # 당시 팀 분석 노트북 14개
│   └── compact/                      # 큰 노트북 2개의 출력 제거 미리보기
├── assets/                           # 저장된 분석 출력 이미지
├── data/
│   └── README.md                     # 데이터 파일과 경로 안내
└── docs/
    ├── project_presentation.pptx      # 원본 발표자료
    ├── demo.mp4                      # 원본 시연 영상
    ├── execution-guide.md            # 노트북별 실행 관련 문서
    └── source_manifest.json          # 원본 파일 대응표와 해시
```

### 분석 노트북 구성

| 단계 | 관련 노트북 |
| :--- | :--- |
| 데이터 통합·파생변수 | [00 데이터 통합·경로](notebooks/00_merge_and_path_features.ipynb), [01 공정 조건](notebooks/01_process_condition_features.ipynb) |
| 안정성·생산 부하 | [02 관리도 — 코드 미리보기](notebooks/compact/02_process_stability_control_charts.ipynb), [03 안정성 요약](notebooks/03_process_stability_summary.ipynb), [04 생산 부하](notebooks/04_process_load_analysis.ipynb) |
| 경로·운전 조건 | [05 경로 탐색](notebooks/05_optimal_path_search.ipynb), [06 조건 구간](notebooks/06_optimal_condition_ranges.ipynb), [13 통계 검정](notebooks/13_statistical_tests.ipynb) |
| 분류 모델 | [07 로지스틱 회귀](notebooks/07_logistic_regression.ipynb), [08 의사결정나무 — 코드 미리보기](notebooks/compact/08_decision_tree.ipynb), [09 랜덤 포레스트](notebooks/09_random_forest.ipynb), [10 SVM](notebooks/10_svm.ipynb), [11 부스팅](notebooks/11_gradient_boosting.ipynb), [12 KNN](notebooks/12_knn.ipynb) |
