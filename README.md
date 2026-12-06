<p align="center">
  <img src="assets/project-banner.png" width="100%" alt="반도체 공정 데이터 분석 — 데이터 전처리, 파생변수, 공정 조건 분석" />
</p>

# 반도체 공정 데이터 분석과 수율 개선 방안

**공정 경로·생산 부하·운전 조건을 분석하고, 불량 예측과 모니터링 개선안을 제안한 팀 프로젝트입니다.**

POSCO AI BigData 아카데미 24기 · B반 1조 · 발표일 **2023.11.17**

[발표자료 다운로드](docs/project_presentation.pptx) · [시연 영상](docs/demo.mp4) · [분석 노트북](notebooks) · [실행 안내](docs/execution-guide.md)

## 프로젝트 개요

반도체 제조 공정에서 발생하는 불량을 줄이기 위해 **공정 흐름, 생산 부하, 운전 인자와 품질의 관계**를 분석했습니다. 공정별 데이터를 통합하고 조건을 표현하는 파생변수를 생성한 뒤, 안정성·부하·경로·운전 구간 분석과 분류 모델 비교를 진행했습니다.

분석 결과를 바탕으로 공정 상태를 확인하고 작업 조건과 투입 경로를 조정하는 **실시간 모니터링·경로 추천 방안**을 제안했습니다. 이 저장소에는 교육 프로젝트 당시의 팀 분석 코드, 발표자료와 시연 영상이 담겨 있습니다. 운영 중인 시스템의 소스나 양산 적용 실적을 제공하는 저장소는 아닙니다.

| 항목 | 내용 |
| :--- | :--- |
| 분석 대상 | 산화·포토·식각·이온 주입·검사 등 공정 데이터 |
| 주요 질문 | 어떤 경로와 운전 조건에서 불량이 높아지며, 개선 후보는 무엇인가? |
| 분석 방법 | 탐색적 분석, 관리도, 카이제곱 검정, t-test, 분류 모델 비교 |
| 팀 구성 | 김은아 · 도유정 · 박경한 · 박동한 · 이도훈 · 이혜민 |
| 나의 담당 | **데이터 전처리 · 파생변수 생성 · 공정 조건 분석** |

## 나의 기여

### 1. 데이터 전처리

- 공정별 데이터를 분석 가능한 형태로 통합하는 전처리를 담당했습니다.
- 공통 식별자와 공정별 컬럼을 확인하고, 이후 경로·조건 분석에 활용할 데이터 구조를 정리했습니다.
- 관련 코드: [데이터 통합·경로 변수](notebooks/00_merge_and_path_features.ipynb), [공정 조건 전처리](notebooks/01_process_condition_features.ipynb)

### 2. 파생변수 생성

- 개별 수치와 공정 이력을 분석에 활용할 수 있도록 **공정 경로와 조건 충족 여부를 표현하는 파생변수**를 만드는 작업을 담당했습니다.
- 팀 코드에 포함된 변수와 실제 생성 기준은 아래와 같습니다.

| 파생변수 | 코드에 구현된 생성 기준 |
| :--- | :--- |
| `Path` | 5개 단계의 Chamber 식별자를 문자열로 연결 |
| `Path_Num` | `Path`를 `LabelEncoder`로 인코딩 |
| `Line_CD_target_new` | `25 ≤ Line_CD < 55`이면 0, 그 외에는 1 |
| `Selectivity_target` | `Selectivity < 1`이면 1, 그 외에는 0 |
| `resist_target_` | `0.9 ≤ resist_target ≤ 1.1`이면 1, 그 외에는 0 |

각 변수의 0·1 의미는 생성 기준에 따라 다릅니다. 특히 `resist_target_`는 다른 두 조건 변수와 적합 여부의 방향이 다릅니다. 위 기준은 당시 분석 코드의 규칙이며, 범용 반도체 공정 규격을 의미하지 않습니다.

### 3. 공정 조건 분석

- 양품·불량 그룹의 운전 인자 분포를 비교하고 공정 조건을 분석했습니다.
- 공정별 조건과 품질의 관계를 탐색하여 개선 후보를 정리하는 작업을 담당했습니다.
- 관련 코드: [최적 조건 구간 분석](notebooks/06_optimal_condition_ranges.ipynb), [운전 인자 통계 검정](notebooks/13_statistical_tests.ipynb)

**아래 모델 비교와 경로 추천 결과는 팀 공동 결과입니다.** 개인 기여 범위는 위의 전처리·파생변수·공정 조건 분석으로 구분합니다.

## 팀의 분석 흐름

1. **데이터 통합:** 공통 식별자 `No_Die`, `Lot_Num`, `Wafer_Num`, `Datetime`을 기준으로 공정 데이터 병합
2. **조건 표현:** 공정 경로, 선폭·선택비·저항 관련 조건 변수 생성
3. **흐름 분석:** 관리도와 불량 수를 통한 공정 안정성 탐색, 경로별 생산 부하 비교
4. **경로·운전 구간 분석:** 경로 조합의 불량률 비교, 양품·불량의 운전 인자 분포와 통계 검정
5. **모델 비교:** 불량 여부 `Target_195`를 대상으로 분류 모델 평가
6. **개선안 제안:** 모니터링·알림·작업 조건 조정과 생산 실적 기반 경로 추천

## 분석 화면

아래 이미지는 당시 노트북에 저장된 출력에서 추출했습니다.

| 공정 조건 비교 | 경로 조합별 불량률 분포 |
| :---: | :---: |
| ![산화 온도에 따른 양품·불량 박스플롯](assets/oxidation-temperature-boxplot.png) | ![경로 조합별 불량률 분포](assets/path-defect-distribution.png) |
| `06_optimal_condition_ranges.ipynb`, cell 10 | `05_optimal_path_search.ipynb`, cell 13 |

## 팀의 모델 비교 결과

**발표자료 14번 슬라이드에 기록된 값**입니다. 당시 노트북 저장 출력과 함께 정리했으며, 이 저장소를 구성하는 과정에서 모델을 다시 학습한 결과는 아닙니다.

| 모델 | 정확도 | 정밀도 | 재현율 | F1-score |
| :--- | ---: | ---: | ---: | ---: |
| 로지스틱 회귀 | 0.949 | 1.000 | 0.071 | 0.133 |
| 의사결정나무 | 0.939 | 0.714 | 0.270 | 0.392 |
| **랜덤 포레스트 — 발표에서 선정** | **0.984** | **0.917** | **0.786** | **0.846** |
| SVM | 0.973 | 0.889 | 0.571 | 0.696 |
| 부스팅¹ | 0.984 | 0.917 | 0.786 | 0.846 |
| KNN | 0.973 | 0.889 | 0.571 | 0.696 |

¹ 발표자료와 원본 파일명은 `XGBoost`/`XGB`로 표기하지만, 제공된 구현은 scikit-learn의 **`GradientBoostingClassifier`**입니다. 저장소의 파일명은 실제 구현을 반영해 `11_gradient_boosting.ipynb`로 정리했습니다.

랜덤 포레스트의 최종 저장 출력은 평가 표본 **256개**, 불량 클래스 **14개**에 대한 결과입니다. 정확도만으로 해석하지 않고 재현율·F1-score와 표본 규모를 함께 확인해야 합니다. 평가 구성과 재현상의 한계는 [실행 안내](docs/execution-guide.md)에 정리했습니다.

### 공정 조건 변경 시나리오

발표자료에는 조건 변경 후 예측 불량률을 **5.15% → 0.89%**, 차이를 **4.26%p**로 제시합니다. 이는 **팀 발표에 기록된 분석·예측 시나리오 결과**이며 실제 양산 라인에서 검증한 개선 실적이 아닙니다. 원본 데이터와 시나리오 생성 코드 전체가 포함되지 않아 해당 감소 폭을 독립적으로 재현할 수는 없습니다.

## 저장소 구성

```text
semiconductor-process-analysis/
├── README.md
├── requirements.txt                  # 코드의 import를 기준으로 정리한 의존성 목록
├── notebooks/                        # 당시 팀 노트북 14개, 내용·저장 출력 원본 보존
│   └── compact/                      # 큰 노트북 2개의 출력 제거 미리보기
├── assets/                           # 소개 배너와 당시 출력 이미지
├── data/README.md                    # 필요한 데이터와 경로 안내
└── docs/
    ├── project_presentation.pptx      # 원본 발표자료
    ├── demo.mp4                      # 원본 시연 영상
    ├── execution-guide.md            # 실행 순서·제약·분석 해석
    └── source_manifest.json          # 원본 파일명 대응표와 SHA-256
```

| 단계 | 노트북 |
| :--- | :--- |
| 통합·경로 파생변수 | [00_merge_and_path_features](notebooks/00_merge_and_path_features.ipynb) |
| 공정 조건 파생변수 | [01_process_condition_features](notebooks/01_process_condition_features.ipynb) |
| 안정성 | [02_control_charts — 코드 미리보기](notebooks/compact/02_process_stability_control_charts.ipynb), [03_summary](notebooks/03_process_stability_summary.ipynb) |
| 생산 부하 | [04_process_load_analysis](notebooks/04_process_load_analysis.ipynb) |
| 최적 경로 | [05_optimal_path_search](notebooks/05_optimal_path_search.ipynb) |
| 운전 구간·분포 | [06_optimal_condition_ranges](notebooks/06_optimal_condition_ranges.ipynb) |
| 분류 모델 | [07_Logistic](notebooks/07_logistic_regression.ipynb), [08_DT — 코드 미리보기](notebooks/compact/08_decision_tree.ipynb), [09_RF](notebooks/09_random_forest.ipynb), [10_SVM](notebooks/10_svm.ipynb), [11_GradientBoosting](notebooks/11_gradient_boosting.ipynb), [12_KNN](notebooks/12_knn.ipynb) |
| 운전 인자 t-test | [13_statistical_tests](notebooks/13_statistical_tests.ipynb) |

## 실행 안내

안정성·의사결정나무 노트북은 저장된 이미지 출력 때문에 파일이 큽니다. `notebooks/compact/`에서 코드를 가볍게 확인할 수 있고, 전체 출력이 포함된 원본은 `notebooks/`에 보존했습니다.

원본·중간 CSV 데이터는 제공된 프로젝트 자료에 포함되어 있지 않습니다. 현재는 **코드, 저장된 분석 출력, 발표자료와 시연 영상을 확인**할 수 있습니다. 분석을 재실행하려면 원래의 데이터와 컬럼 정의가 필요합니다.

데이터를 확보한 뒤 [실행 안내](docs/execution-guide.md)의 파일명·작업 경로·노트북별 주의사항을 확인하세요. `requirements.txt`는 원본 환경의 버전을 복원한 잠금 파일이 아니라, 필요한 패키지 목록입니다.

## 배운 점

- 공정별 데이터의 식별자와 흐름을 먼저 이해해야 이후 분석을 연결할 수 있었습니다.
- 도메인 조건을 파생변수로 표현할 때 값의 의미와 판정 방향을 명확히 정의하는 것이 중요했습니다.
- 공정 조건과 불량 사이의 관계를 해석하고, 분석 결과를 운전 조건 검토와 연결하는 경험을 했습니다.
- 팀 분석의 결과와 개인 담당 범위를 구분하고, 성능 수치의 검증 조건까지 설명하는 것이 중요합니다.

## 출처와 기여

POSCO AI BigData 아카데미 24기 **B반 1조**의 공동 프로젝트입니다. 원본 발표 제목은 **「반도체 공정 실시간 모니터링 시스템 구축으로 수율 향상」**입니다.

팀원: **김은아 · 도유정 · 박경한 · 박동한 · 이도훈 · 이혜민**

이 저장소는 도유정의 포트폴리오를 위해 원본 팀 자료를 정리한 아카이브입니다. 개인 담당은 **데이터 전처리, 파생변수 생성, 공정 조건 분석**입니다. 원본 노트북·발표자료·영상의 내용은 유지하고 파일명과 탐색 문서를 정리했습니다. 파일별 원본 대응 관계와 해시는 [source_manifest.json](docs/source_manifest.json)에서 확인할 수 있습니다.
