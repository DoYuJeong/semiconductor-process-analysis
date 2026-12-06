# 실행과 결과 해석 안내

## 현재 확인할 수 있는 것

- 원본 팀 노트북 14개와 저장된 출력
- 원본 발표자료 22슬라이드와 시연 영상
- 전처리·파생변수 생성 규칙, 공정 안정성·부하·경로·조건 분석 코드
- 모델 비교 결과와 개인 담당 범위

원본·중간 CSV가 없어 전체 분석·학습은 재실행하지 않았습니다. 자료 정리 시 노트북 JSON, 셀 구문, 파일 대응 해시와 README의 연결을 확인했습니다. 모델 성능 검증이나 데이터 정합성 테스트를 수행했다는 의미는 아닙니다.

## 환경 준비

```bash
git clone https://github.com/DoYuJeong/semiconductor-process-analysis.git
cd semiconductor-process-analysis
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS / Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

`requirements.txt`는 코드의 import를 기준으로 한 목록이며 버전을 고정하지 않았습니다. 원본 실행환경 정보가 제공되지 않아 현대 패키지 버전과의 호환성을 보장하지 않습니다. 의사결정나무 출력에는 시스템 Graphviz 설치가 별도로 필요할 수 있습니다. 한글 그래프의 `NanumBarunGothic` 폰트도 사용 환경에 설치하거나 다른 한글 폰트로 변경해야 합니다.

## 분석 순서

1. [데이터 안내](../data/README.md)에 있는 공정별 CSV와 중간 데이터 준비
2. `00_merge_and_path_features.ipynb`: 공정 데이터 통합과 `Path`·`Path_Num` 생성
3. `01_process_condition_features.ipynb`: 공정 조건 파생변수 생성과 컬럼명 정리
4. `02`~`06`: 공정 안정성·생산 부하·최적 경로·운전 구간 탐색
5. `07`~`12`: 분류 모델별 실험 기록 확인
6. `13_statistical_tests.ipynb`: 운전 인자별 그룹 비교 참고

일부 노트북은 `semiconductor_merge_Derived_2.csv`를 입력으로 사용합니다. 단순히 파일명을 바꿔 대체하지 말고, 원래의 처리 단계와 컬럼 정의를 먼저 확인해야 합니다.

## 원본 코드 상태

학습·탐색 당시의 코드와 저장 출력을 보존했습니다. 모든 셀이 순차 실행되는 완성된 파이프라인은 아닙니다.

`notebooks/compact/`의 두 파일은 GitHub 코드 열람을 위해 출력과 실행 번호만 제거한 파생본입니다. 셀 순서와 소스 코드는 해당 원본과 동일합니다.

- `02_process_stability_control_charts.ipynb`의 0-based cell 22에는 따옴표로 감싸지 않은 설명 메모가 있어 Python 구문 오류가 발생합니다.
- `04_process_load_analysis.ipynb`의 0-based cell 0에도 설명 메모가 코드 셀로 남아 있습니다.
- 실행하려면 위 셀을 Markdown으로 전환하거나 주석 처리해야 합니다. 원본 바이트 보존을 위해 저장소에서는 변경하지 않았습니다.
- 원본 파일명 `9.XGB`의 구현은 `GradientBoostingClassifier`이며 `xgboost.XGBClassifier`가 아닙니다.

## 성능 수치 해석

README의 모델 비교 표는 원본 발표 14번 슬라이드의 기록입니다. 랜덤 포레스트 노트북의 최종 출력에는 다음 혼동행렬이 저장되어 있습니다.

```text
                예측 0  예측 1
실제 0             241       1
실제 1               3      11
```

평가 표본 256개 중 불량 클래스는 14개입니다. 불량 기준 정밀도 `11/12 ≈ 0.917`, 재현율 `11/14 ≈ 0.786`, F1-score `≈ 0.846`이 발표 기록과 일치합니다. 이는 저장 출력의 내부 일치 확인이며 재학습·독립 검증은 아닙니다.

추가 검증 시에는 다음을 확인해야 합니다.

- 시계열·Lot·Wafer 기준 분할을 검토하여 같은 생산 단위가 학습·평가에 섞이는지 확인
- 일부 노트북에서 전체 데이터에 스케일러를 적합한 뒤 분할하므로, 학습 데이터만으로 적합하도록 수정
- 탐색 중 평가 데이터 점수를 반복 확인하는 코드가 있어 별도 최종 검증셋으로 일반화 성능 재확인
- 파생변수의 측정 시점이 실제 예측 시점보다 늦지 않은지 확인
- 모델 간 데이터 버전·분할·전처리 조건 통일 후 비교

발표의 `5.15% → 0.89%`는 조건 변경 시나리오의 예측 수치입니다. 실제 양산 개선 실적, 온라인 시스템 운영 결과, 독립적인 pilot 실험으로 확정하지 않습니다. 해당 수치의 전체 생성 과정을 재현할 데이터·코드는 제공된 자료만으로 충분하지 않습니다.
