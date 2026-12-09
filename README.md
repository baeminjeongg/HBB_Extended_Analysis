# HBB Extended Analysis

## 1. 연구 주제

HBB 유전자의 단일 염기 치환에 따른 단백질 특성 변화 및 임상적 병원성 비교 분석

## 2. 연구 목적

본 연구는 HBB 유전자의 CDS 영역에서 발생할 수 있는 모든 단일 염기 치환을 시뮬레이션하고, 이에 따른 아미노산 서열 및 단백질의 물리화학적 특성 변화를 분석하는 것을 목적으로 한다. 또한 ClinVar의 임상 변이 정보를 활용하여 단백질 특성 변화와 임상적 병원성 사이의 관련성을 통계적으로 분석하고자 한다.

## 3. 연구 방법

- NCBI에서 HBB 기준 서열(NM_000518.5) 확보
- CDS 영역 추출 및 아미노산 서열 번역
- 전체 단일 염기 치환 1,332개 생성
- 변이 유형 분류
- 분자량, 등전점, 소수성(GRAVY), pH 7 순전하 계산
- ClinVar 임상 변이 정보 연결
- GRCh38 유전체 좌표 및 상보 염기 검증
- Mann-Whitney U 검정 및 Bonferroni 보정
- 분석 결과 시각화 및 CSV 저장

## 4. 주요 연구 결과

| 분석 항목 | 결과 |
|---|---:|
| 전체 단일 염기 치환 | 1,332개 |
| Missense | 957개 |
| Synonymous | 323개 |
| Nonsense | 34개 |
| Start-loss | 9개 |
| Stop-loss | 7개 |
| Stop-retained | 2개 |
| 단백질 특성 계산 | 1,323개 |
| ClinVar 수집 데이터 | 1,565개 |
| ClinVar 연결 변이 | 642개 |
| ClinVar 연결 비율 | 48.2% |
| 유전체 좌표 및 상보 염기 불일치 | 0개 |

병원성 미스센스 변이 82개와 양성 미스센스 변이 20개를 대상으로 통계 검정을 수행하였다.

| 분석 특성 | 보정 p-value |
|---|---:|
| 분자량 | 1.000000 |
| 등전점 | 0.178839 |
| 소수성 | 1.000000 |
| 순전하 | 0.423031 |

모든 분석 항목에서 통계적으로 유의한 차이가 확인되지 않았다.

## 5. 연구 결론

전체 변이를 비교했을 때 병원성 그룹에서 단백질 특성 변화가 더 크게 나타났으나, 미스센스 변이만을 대상으로 비교한 결과 통계적으로 유의한 차이는 확인되지 않았다.

이는 단백질 전체의 물리화학적 특성만으로 변이의 병원성을 판단하는 데 한계가 있음을 시사한다. 향후 단백질의 3차원 구조, 아미노산 위치별 기능적 중요성 및 진화적 보존성 등을 함께 고려한 분석이 필요하다.

## 6. 프로젝트 구성

- HBB_extended_analysis.ipynb: 전체 연구 분석 코드
- Test_code.ipynb: 독립 검증 코드
- README.md: 프로젝트 설명
- requirements.txt: 실행 환경 및 라이브러리 정보
- data/: 분석에 사용한 데이터 파일 3개
- results/: 분석 결과 파일 8개
- figures/: 결과 시각화 그래프 9개

## 7. 실행 환경

- OS: Windows 11
- Python: 3.13.0
- Biopython: 1.88
- NumPy: 2.5.4
- SciPy: 1.18.1
- Matplotlib: 3.11.2
- Jupyter Notebook

## 8. 실행 방법

1. 저장소의 전체 파일을 다운로드한다.
2. requirements.txt에 명시된 라이브러리를 설치한다.
3. Jupyter Notebook에서 HBB_extended_analysis.ipynb를 실행한다.
4. 모든 코드 셀을 순서대로 실행한다.
5. results 및 figures 폴더에서 분석 결과를 확인한다.
6. Test_code.ipynb를 실행하여 독립 검증 결과를 확인한다.

## 9. 검증 및 재현성

- 전체 코드 재실행 및 재현성 검증 완료
- 종합 테스트 11개 PASS
- 독립 테스트 17개 PASS
- GRCh38 유전체 좌표 및 상보 염기 검증 완료

## 10. 데이터 출처

- NCBI Nucleotide: https://www.ncbi.nlm.nih.gov/nuccore/NM_000518.5
- NCBI ClinVar: https://www.ncbi.nlm.nih.gov/clinvar/
- Biopython: https://biopython.org/
