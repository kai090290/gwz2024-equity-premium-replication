# 주식 프리미엄 예측변수의 성과 재현과 2025년 확장

**한국어** | [English](README.en.md)

Replication of Goyal, Welch & Zafirov (2024) and an out-of-sample extension through December 2025.

> Goyal, A., Welch, I., & Zafirov, A. (2024). A Comprehensive 2022 Look at the Empirical Performance of Equity Premium Prediction. *Review of Financial Studies*, 37(11), 3490–3557.

FIT 5020-01 금융데이터분석 Final Project (팀 프로젝트) · 성균관대학교 핀테크융합전공 · 2026년 가을학기

## 개요

- **재현 (1926–2021):** 46개 예측변수 전체에 대해 원논문의 Table 2–7, 부록 Table A.1, Figure 1–33을 같은 자료와 방법으로 다시 계산하고 원문 수치와 비교했다.
- **확장 (1926–2025):** 같은 방법을 2025년 12월까지의 자료로 확장해 원논문의 결론이 유지되는지 확인했다.
- **방법:** 표본 내(IS) 회귀는 Newey–West(시차 1) t값, 표본 외(OOS) 평가는 Campbell–Thompson 하한을 적용한 OOSCT R²를 쓰고, 유의성은 Internet Appendix IA.III의 부트스트랩(10,000회)으로 판정했다.

## 주요 결과

- Table 3의 56개 행 중 IS R²는 53행, OOSCT R²는 51행이 원문과 ±0.02%p 이내로 일치했다. OOS 시작 시점은 부록의 53개 날짜와 모두 같았다.
- Table 5, Table 6, 부록 Table A.1도 대부분 재현되었다. Table 2와 Table 4는 일부 사양에서 수치 차이가 남았고, 결합 방식이 원문에 명시되지 않은 Table 7과 Figure 33은 탐색적 분석으로만 보고했다.
- 2025년까지 확장해도 "대부분의 예측변수가 표본 외에서 역사적 평균을 이기지 못한다"는 결론은 유지되었다. 원논문 이후인 2022–2025년만 보면 tby(−2.11%), lty(−1.03%), shtint(−3.04%) 등 원문에서 유의했던 변수가 역사적 평균보다 나빴다.

자세한 내용은 [최종 보고서](report/GWZ2024_재현보고서.pdf)와 [발표 자료](report/GWZ2024_재현과_2025_확장_발표.pdf)를 참고.

## 저장소 구성

```
.
├── code/
│   └── GWZ2024_replication.ipynb   # 전체 재현·확장 코드 (Colab/Jupyter)
├── data/                       # 입력 자료 (공개 자료)
│   ├── Data2025.xlsx           # 저자 공개 자료: 수익률, 무위험수익률, 기존 17개 변수
│   ├── gwz_data_csv.zip        # 신규 29개 변수의 2021년 기준 실시간(vintage) 자료
│   ├── gwz_data_csv_2025.zip   # 같은 변수의 2025년 기준 실시간 자료
│   └── INDPRO.csv, DGORDER.csv, AMDMVS.csv   # FRED 거시 자료 (ogap·ndrbl 재구성용)
├── results/
│   └── GWZ2024_재현결과.xlsx    # 노트북이 만든 결과표 (19개 시트)
└── report/
    ├── GWZ2024_재현보고서.pdf        # 최종 보고서 (24쪽)
    └── GWZ2024_재현과_2025_확장_발표.pdf   # 발표 자료 (9쪽)
```

`data/`의 저자 자료는 [Amit Goyal 교수 홈페이지](https://sites.google.com/view/agoyal145/)의 GWZ(2024) 항목에서, 거시 자료는 [FRED](https://fred.stlouisfed.org/)에서 받았다.

## 실행 방법

### Google Colab (권장)

1. `code/GWZ2024_replication.ipynb`를 Colab에서 연다.
2. 입력 파일 업로드 셀에서 `data/`의 파일 6개를 모두 올린다.
3. 위에서 아래 순서로 셀을 실행한다. 결과 Excel(`GWZ2024_재현결과.xlsx`)과 그림이 작업 폴더에 저장된다.

### 로컬 Jupyter

```bash
pip install -r requirements.txt
jupyter notebook code/GWZ2024_replication.ipynb
```

노트북은 저장소의 `data/` 폴더를 찾아 작업 폴더로 사용하고, 결과도 같은 폴더에 저장한다.

### CRSP 자료 (선택)

1장은 WRDS에 접속해 CRSP S&P 500·가치가중 지수 수익률을 조회하고 저자 자료의 수익률과 대조한다. CRSP 자료는 라이선스 자료라 저장소에 포함하지 않았다. WRDS 계정이 없으면 노트북이 자동으로 저자 파일의 수익률(`ret`)을 종속변수로 사용한다. 이때 CRSP 가치가중 시장수익률이 필요한 Table 2의 22개 행은 계산되지 않는다.

- 부트스트랩 10,000회 때문에 전체 실행에 시간이 걸린다. 빠르게 확인하려면 0-2절의 `N_BOOT`를 1,000으로 낮춘다.

## 노트북 구성

| 장 | 내용 |
|---|---|
| 0–6 | 환경 준비, CRSP 조회, 자료 읽기, 종속변수(로그 주식 프리미엄), 실시간 예측변수, 분석 함수 |
| 7–8 | Table 3 재현(1926–2021)과 확장(1926–2025) |
| 9 | Figure 1–32 재현 |
| 10–11 | Table 4(마켓타이밍), Table 5(확실성등가) |
| 12 | Table 7·Figure 33 결합 예측 (탐색적) |
| 13–15 | Table 2, 부록 Table A.1, Table 6 |
| 16–17 | 결과 저장과 정리 |

## 팀

양예란 · 이아름 · 조천룡 (성균관대학교 핀테크융합전공)
