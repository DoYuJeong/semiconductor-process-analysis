# 데이터 안내

프로젝트에 제공된 압축파일에는 노트북·발표자료·시연 영상이 들어 있으며, 원본 또는 중간 CSV 파일은 포함되어 있지 않습니다. 노트북에 저장된 출력에는 당시 데이터의 일부 예시가 남아 있습니다.

## 데이터 통합 노트북의 입력

`notebooks/00_merge_and_path_features.ipynb`는 다음 파일을 읽습니다.

```text
01 Oxidation_Derived.csv
02 Photo_softbake_Derived.csv
03 Photo_lithograpy_Derived.csv
04 Etching_Derived.csv
05 Ion_Implantation_Derived.csv
06 Inspect_Derived.csv
```

병합 키는 `No_Die`, `Lot_Num`, `Wafer_Num`, `Datetime`입니다. 공정 경로를 만들 때 사용하는 컬럼은 `Ox_Chamber`, `photo_soft_Chamber`, `lithography_Chamber`, `Etching_Chamber`, `Chamber_Num`입니다.

## 후속 노트북의 입력

- `semiconductor_merge_Derived.csv`: 데이터 통합·파생변수 노트북의 저장 경로이자 다수 후속 노트북의 입력
- `semiconductor_merge_Derived_2.csv`: 최적 구간·일부 모델 노트북의 입력. 제공된 자료만으로 이 파일의 생성 과정을 완전히 확인할 수 없음
- 정확한 추가 입력명은 각 노트북의 `read_csv` 셀 확인

원본 코드는 `./파일명.csv`를 사용하므로 실행 시 커널의 현재 작업 디렉터리에 해당 CSV를 두어야 합니다. 이 폴더에 데이터를 둘 경우, 노트북의 입력 경로를 `../data/파일명.csv` 등으로 바꿔야 합니다. 원본 코드의 보존을 위해 경로는 일괄 수정하지 않았습니다.

`Target`은 원본 분석에서 불량 chip 수 집계에, `Target_195`는 분류 모델의 목표변수에 사용됩니다. 데이터 사전이 포함되지 않아 `Target_195`의 명명 배경과 생성 임계값은 확정하지 않습니다.
