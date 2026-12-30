# 페이퍼 트레이딩 후보 목록

엄격한 과최적화 검정 없이 검증·홀드아웃 구간 수익, 비용 스트레스, 파라미터 안정성만 통과한 후보입니다. 같은 아이디어의 변형은 더 좋은 것이 나오면 교체되고, 목록은 min(검증, 홀드아웃 샤프) 상위 최대 50개만 유지합니다 (밀려난 후보는 [archive](archive/)에 보관되며 번호로 계속 실행 가능). `python run_strategy.py paper --pick C번호` 로 모의매매할 수 있습니다.

| # | 등급 | 전략 | 대상 | 봉 | 검증 샤프 | 홀드아웃 샤프 | 거래/년 | 전체 연수익(1x) | MDD(1x) | 권장 레버리지 | 상세 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C1 | B | 선형회귀 추세 유의성 | ALL | 30m | 2.40 | 2.30 | 392 | +35.4% | 16% | 1x | [보기](C0001_linreg_ALL_30m.md) |
| C23 | B | 슈퍼트렌드 | ALL | 4h | 2.03 | 2.11 | 241 | +35.4% | 18% | 0.5x | [보기](C0023_supertrend_ALL_4h.md) |
| C59 | B | 롤링 VWAP 이격 | XRPUSDT | 5m | 2.20 | 2.34 | 80 | +48.7% | 16% | 1x | [보기](C0059_vwap_dev_XRPUSDT_5m.md) |
| C427 | B | 거래량 급증 돌파 | ALL | 4h | 2.07 | 2.27 | 286 | +16.4% | 11% | 1.5x | [보기](C0427_vol_breakout_ALL_4h.md) |
| C438 | B | 아룬 추세 | ETHUSDT | 1h | 1.71 | 2.51 | 57 | +75.7% | 21% | 1x | [보기](C0438_aroon_ETHUSDT_1h.md) |
| C440 | B | 롤링 VWAP 이격 | ALL | 1h | 1.80 | 2.19 | 244 | +33.4% | 18% | 1x | [보기](C0440_vwap_dev_ALL_1h.md) |
| C441 | B | 변동성 수축 후 돌파 (볼린저 스퀴즈) | ETHUSDT | 1h | 1.83 | 1.84 | 55 | +49.8% | 13% | 1.5x | [보기](C0441_squeeze_ETHUSDT_1h.md) |
| C445 | B | 선형회귀 추세 유의성 | ETHUSDT | 1h | 1.56 | 1.78 | 54 | +39.4% | 18% | 1.5x | [보기](C0445_linreg_ETHUSDT_1h.md) |
| C464 | B | 시장 구조 (고점·저점 낮아짐) | ALL | 4h | 2.18 | 2.27 | 178 | +26.7% | 14% | 0.5x | [보기](C0464_structure_ALL_4h.md) |
| C496 | B | 롱/숏 비율 포지셔닝 | BTCUSDT | 30m | 1.77 | 1.52 | 76 | +51.5% | 21% | 1.5x | [보기](C0496_positioning_BTCUSDT_30m.md) |
| C522 | B | 변동성 수축 후 돌파 (볼린저 스퀴즈) | ALL | 4h | 1.76 | 2.12 | 228 | +11.5% | 8% | 2.5x | [보기](C0522_squeeze_ALL_4h.md) |
| C528 | B | Ornstein-Uhlenbeck 평균회귀 (z-score) | ALL | 1h | 2.31 | 1.82 | 157 | +9.5% | 4% | 1.5x | [보기](C0528_zscore_mr_ALL_1h.md) |
| C529 | B | 페어 트레이딩 (공적분 스프레드 평균회귀) | DOGEUSDT/BTCUSDT | 1h | 1.75 | 1.82 | 99 | +42.3% | 16% | 1.5x | [보기](C0529_pairs_DOGEUSDT-BTCUSDT_1h.md) |
| C531 | B | 파라볼릭 SAR | DOGEUSDT | 4h | 1.64 | 1.63 | 73 | +46.7% | 19% | 1.5x | [보기](C0531_psar_DOGEUSDT_4h.md) |
| C545 | B | 변동성 수축 후 돌파 (볼린저 스퀴즈) | SOLUSDT | 30m | 1.95 | 1.73 | 76 | +40.8% | 12% | 2.5x | [보기](C0545_squeeze_SOLUSDT_30m.md) |
| C547 | B | 아룬 추세 | ALL | 4h | 1.71 | 2.04 | 236 | +41.6% | 15% | 0.5x | [보기](C0547_aroon_ALL_4h.md) |
| C548 | B | MACD | ALL | 1d | 1.65 | 1.95 | 210 | +38.3% | 23% | 0.5x | [보기](C0548_macd_ALL_1d.md) |
| C551 | B | 켈트너 채널 | SOLUSDT | 5m | 1.84 | 2.13 | 69 | +34.3% | 13% | 2x | [보기](C0551_keltner_SOLUSDT_5m.md) |
| C564 | B | 켈트너 채널 | ALL | 15m | 2.50 | 2.33 | 188 | +7.9% | 3% | 1x | [보기](C0564_keltner_ALL_15m.md) |
| C567 | B | 하락추세 반등 매도 (상승추세 눌림 매수) | ALL | 1h | 2.34 | 2.63 | 187 | +23.2% | 11% | 1x | [보기](C0567_rally_fade_ALL_1h.md) |
| C568 | B | 하방 변동성 확대 (레버리지 효과) | ALL | 30m | 2.30 | 2.18 | 279 | +34.3% | 8% | 1x | [보기](C0568_vol_down_ALL_30m.md) |
| C570 | B | 롤링 VWAP 이격 | DOGEUSDT | 5m | 1.82 | 1.64 | 76 | +72.0% | 14% | 0.5x | [보기](C0570_vwap_dev_DOGEUSDT_5m.md) |
| C572 | B | 이동평균 교차 추세추종 | ALL | 4h | 2.02 | 1.90 | 183 | +23.0% | 14% | 1x | [보기](C0572_ma_cross_ALL_4h.md) |
| C584 | B | 변동성 수축 후 돌파 (볼린저 스퀴즈) | XRPUSDT | 30m | 1.77 | 1.72 | 52 | +24.5% | 15% | 2.5x | [보기](C0584_squeeze_XRPUSDT_30m.md) |
| C600 | B | 하이킨아시 연속봉 | ALL | 1d | 1.90 | 2.37 | 185 | +50.0% | 18% | 0.5x | [보기](C0600_heikin_ALL_1d.md) |
| C607 | B | 켈트너 채널 | ETHUSDT | 30m | 1.84 | 1.65 | 104 | +33.3% | 13% | 2x | [보기](C0607_keltner_ETHUSDT_30m.md) |
| C619 | B | 하락추세 반등 매도 (상승추세 눌림 매수) | SOLUSDT | 30m | 1.62 | 1.75 | 73 | +32.9% | 17% | 2x | [보기](C0619_rally_fade_SOLUSDT_30m.md) |
| C630 | B | Ornstein-Uhlenbeck 평균회귀 (z-score) | DOGEUSDT | 5m | 2.11 | 1.64 | 70 | +40.8% | 18% | 1x | [보기](C0630_zscore_mr_DOGEUSDT_5m.md) |
| C659 | B | OBV 거래량 모멘텀 | XRPUSDT | 15m | 2.92 | 2.31 | 70 | +39.8% | 15% | 1.5x | [보기](C0659_obv_XRPUSDT_15m.md) |
| C670 | B | 켈트너 채널 | XRPUSDT | 15m | 1.91 | 1.85 | 56 | +25.1% | 8% | 3.5x | [보기](C0670_keltner_XRPUSDT_15m.md) |
| C673 | B | 과열 소진 역추세 (블로오프) | ALL | 5m | 1.64 | 1.82 | 221 | +9.9% | 10% | 0.5x | [보기](C0673_blowoff_ALL_5m.md) |
| C680 | B | 하방 변동성 확대 (레버리지 효과) | ETHUSDT | 30m | 1.74 | 1.66 | 70 | +80.7% | 24% | 1x | [보기](C0680_vol_down_ETHUSDT_30m.md) |
| C704 | B | 일목균형표 | XRPUSDT | 4h | 1.85 | 1.80 | 85 | +44.8% | 22% | 1.5x | [보기](C0704_ichimoku_XRPUSDT_4h.md) |
| C706 | B | 거래량 급증 돌파 | ETHUSDT | 30m | 1.69 | 1.70 | 84 | +54.0% | 23% | 1x | [보기](C0706_vol_breakout_ETHUSDT_30m.md) |
| C724 | B | 하락추세 반등 매도 (상승추세 눌림 매수) | ALL | 4h | 1.85 | 1.84 | 166 | +30.1% | 11% | 1x | [보기](C0724_rally_fade_ALL_4h.md) |
| C732 | B | ADX/DMI 추세 | ETHUSDT | 15m | 2.28 | 2.77 | 51 | +16.6% | 9% | 3.5x | [보기](C0732_adx_dmi_ETHUSDT_15m.md) |
| C756 | B | Ornstein-Uhlenbeck 평균회귀 (z-score) | SOLUSDT | 5m | 1.67 | 1.64 | 56 | +25.9% | 24% | 2x | [보기](C0756_zscore_mr_SOLUSDT_5m.md) |
| C758 | B | 페어 트레이딩 (공적분 스프레드 평균회귀) | LINKUSDT/BTCUSDT | 15m | 1.59 | 1.53 | 55 | +30.9% | 11% | 2x | [보기](C0758_pairs_LINKUSDT-BTCUSDT_15m.md) |
| C761 | B | 켈트너 채널 | BNBUSDT | 15m | 1.90 | 1.69 | 69 | +35.4% | 24% | 1.5x | [보기](C0761_keltner_BNBUSDT_15m.md) |
| C27 | C | 테이커 주문흐름 불균형 | ALL | 4h | 1.99 | 1.96 | 365 | +30.1% | 34% | 0.5x | [보기](C0027_flow_ALL_4h.md) |
| C28 | C | OBV 거래량 모멘텀 | ALL | 4h | 2.28 | 2.85 | 248 | +16.2% | 23% | 1.5x | [보기](C0028_obv_ALL_4h.md) |
| C40 | C | 국면 전환 (추세/횡보 판별 후 전략 선택) | ALL | 4h | 2.47 | 2.47 | 200 | +17.8% | 16% | 0.5x | [보기](C0040_regime_ALL_4h.md) |
| C109 | C | 거래량 급증 돌파 | ETHUSDT | 15m | 2.34 | 2.46 | 70 | +93.7% | 32% | 0.5x | [보기](C0109_vol_breakout_ETHUSDT_15m.md) |
| C404 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | DOGEUSDT/BNBUSDT | 15m | 2.16 | 2.41 | 135 | +20.5% | 14% | 3x | [보기](C0404_pairs_DOGEUSDT-BNBUSDT_15m.md) |
| C423 | C | 선형회귀 추세 유의성 | ZECUSDT | 15m | 2.33 | 2.20 | 59 | +123.7% | 41% | 0.5x | [보기](C0423_linreg_ZECUSDT_15m.md) |
| C446 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | ZECUSDT/DOGEUSDT | 30m | 2.21 | 2.55 | 64 | +108.3% | 39% | 0.5x | [보기](C0446_pairs_ZECUSDT-DOGEUSDT_30m.md) |
| C456 | C | 변동성 수축 후 돌파 (볼린저 스퀴즈) | DOGEUSDT | 4h | 2.19 | 2.05 | 68 | +60.8% | 25% | 1x | [보기](C0456_squeeze_DOGEUSDT_4h.md) |
| C482 | C | 테이커 주문흐름 불균형 | ZECUSDT | 4h | 2.15 | 2.61 | 73 | +125.3% | 60% | 0.5x | [보기](C0482_flow_ZECUSDT_4h.md) |
| C513 | C | 아룬 추세 | DOGEUSDT | 15m | 2.09 | 2.06 | 70 | +88.4% | 53% | 0.5x | [보기](C0513_aroon_DOGEUSDT_15m.md) |
| C517 | C | 횡단면 모멘텀/리버설 (10개 코인 순위) | ALL | 4h | 2.51 | 3.14 | 153 | +121.2% | 57% | 0.5x | [보기](C0517_xsmom_ALL_4h.md) |
| C538 | C | 이동평균 교차 추세추종 | DOGEUSDT | 1h | 2.44 | 2.39 | 68 | +53.0% | 31% | 1x | [보기](C0538_ma_cross_DOGEUSDT_1h.md) |
| C559 | C | 거래량 급증 돌파 | ALL | 30m | 2.57 | 2.56 | 161 | +17.8% | 7% | 1.5x | [보기](C0559_vol_breakout_ALL_30m.md) |
| C560 | C | 선형회귀 추세 유의성 | DOGEUSDT | 15m | 2.19 | 2.03 | 174 | +123.3% | 43% | 0.5x | [보기](C0560_linreg_DOGEUSDT_15m.md) |
| C561 | C | 선형회귀 추세 유의성 | XRPUSDT | 30m | 2.35 | 2.04 | 185 | +65.4% | 51% | 0.5x | [보기](C0561_linreg_XRPUSDT_30m.md) |
| C562 | C | 변동성 수축 후 돌파 (볼린저 스퀴즈) | ALL | 1h | 2.33 | 2.29 | 190 | +21.7% | 15% | 2x | [보기](C0562_squeeze_ALL_1h.md) |
| C563 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | LINKUSDT/ETHUSDT | 1h | 2.54 | 1.74 | 40 | +20.1% | 11% | 3x | [보기](C0563_pairs_LINKUSDT-ETHUSDT_1h.md) |
| C566 | C | 파라볼릭 SAR | ALL | 4h | 1.67 | 1.66 | 310 | +35.8% | 24% | 1.5x | [보기](C0566_psar_ALL_4h.md) |
| C573 | C | 펀딩비 쏠림 | ALL | 30m | 1.81 | 1.81 | 294 | +63.8% | 30% | 0.5x | [보기](C0573_funding_ALL_30m.md) |
| C574 | C | MACD | ALL | 4h | 1.89 | 1.85 | 218 | +35.2% | 34% | 1x | [보기](C0574_macd_ALL_4h.md) |
| C575 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | ZECUSDT/BTCUSDT | 30m | 2.56 | 2.08 | 95 | +48.7% | 20% | 1.5x | [보기](C0575_pairs_ZECUSDT-BTCUSDT_30m.md) |
| C576 | C | 캔들 패턴 | ALL | 4h | 1.81 | 2.18 | 209 | +16.5% | 15% | 1x | [보기](C0576_candle_ALL_4h.md) |
| C583 | C | 선형회귀 추세 유의성 | SOLUSDT | 30m | 1.94 | 2.10 | 64 | +52.5% | 26% | 1x | [보기](C0583_linreg_SOLUSDT_30m.md) |
| C587 | C | 롱/숏 비율 포지셔닝 | ALL | 1h | 2.48 | 2.64 | 443 | +42.4% | 23% | 1x | [보기](C0587_positioning_ALL_1h.md) |
| C588 | C | 하이킨아시 연속봉 | DOGEUSDT | 4h | 1.89 | 1.94 | 135 | +58.4% | 33% | 1x | [보기](C0588_heikin_DOGEUSDT_4h.md) |
| C597 | C | 아룬 추세 | ALL | 1h | 2.09 | 2.49 | 186 | +22.9% | 24% | 1x | [보기](C0597_aroon_ALL_1h.md) |
| C601 | C | 롱/숏 비율 포지셔닝 | ALL | 4h | 2.40 | 2.22 | 352 | +29.7% | 14% | 1x | [보기](C0601_positioning_ALL_4h.md) |
| C605 | C | MACD | DOGEUSDT | 4h | 1.84 | 2.36 | 74 | +74.3% | 36% | 1x | [보기](C0605_macd_DOGEUSDT_4h.md) |
| C606 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | BTCUSDT/BNBUSDT | 4h | 1.77 | 1.70 | 54 | +39.0% | 44% | 1x | [보기](C0606_pairs_BTCUSDT-BNBUSDT_4h.md) |
| C608 | C | 켈트너 채널 | ALL | 15m | 1.89 | 1.93 | 292 | +14.5% | 8% | 1x | [보기](C0608_keltner_ALL_15m.md) |
| C611 | C | 미결제약정(OI) × 가격 | ALL | 30m | 2.70 | 2.08 | 239 | +11.4% | 8% | 0.5x | [보기](C0611_oi_trend_ALL_30m.md) |
| C618 | C | 켈트너 채널 | ZECUSDT | 15m | 1.97 | 1.90 | 103 | +41.8% | 39% | 1x | [보기](C0618_keltner_ZECUSDT_15m.md) |
| C629 | C | 롤링 VWAP 이격 | ZECUSDT | 15m | 1.91 | 2.36 | 106 | +34.4% | 30% | 1x | [보기](C0629_vwap_dev_ZECUSDT_15m.md) |
| C636 | C | Ornstein-Uhlenbeck 평균회귀 (z-score) | ALL | 1h | 2.54 | 1.84 | 168 | +8.8% | 5% | 1.5x | [보기](C0636_zscore_mr_ALL_1h.md) |
| C639 | C | RSI 과매도/과매수 역추세 | ZECUSDT | 15m | 2.03 | 2.50 | 70 | +20.1% | 16% | 1x | [보기](C0639_rsi_mr_ZECUSDT_15m.md) |
| C645 | C | 롱/숏 비율 포지셔닝 | SOLUSDT | 30m | 1.65 | 1.76 | 79 | +40.4% | 28% | 1.5x | [보기](C0645_positioning_SOLUSDT_30m.md) |
| C651 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | XRPUSDT/BNBUSDT | 15m | 2.06 | 1.66 | 108 | +24.4% | 16% | 2.5x | [보기](C0651_pairs_XRPUSDT-BNBUSDT_15m.md) |
| C678 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | DOGEUSDT/ETHUSDT | 15m | 2.30 | 2.12 | 98 | +48.4% | 24% | 1x | [보기](C0678_pairs_DOGEUSDT-ETHUSDT_15m.md) |
| C679 | C | 돈치안 채널 돌파 (터틀) | XRPUSDT | 30m | 2.06 | 2.03 | 58 | +46.3% | 30% | 1x | [보기](C0679_donchian_XRPUSDT_30m.md) |
| C684 | C | 롤링 VWAP 이격 | DOGEUSDT | 4h | 2.01 | 2.32 | 76 | +60.2% | 48% | 1x | [보기](C0684_vwap_dev_DOGEUSDT_4h.md) |
| C687 | C | 하이킨아시 연속봉 | ALL | 4h | 1.72 | 2.10 | 215 | +16.5% | 15% | 1x | [보기](C0687_heikin_ALL_4h.md) |
| C688 | C | 아룬 추세 | XRPUSDT | 1h | 1.65 | 1.79 | 180 | +54.2% | 39% | 1x | [보기](C0688_aroon_XRPUSDT_1h.md) |
| C693 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | ZECUSDT/SOLUSDT | 15m | 1.72 | 2.15 | 103 | +35.8% | 27% | 1.5x | [보기](C0693_pairs_ZECUSDT-SOLUSDT_15m.md) |
| C696 | C | 하방 변동성 확대 (레버리지 효과) | ZECUSDT | 1h | 2.10 | 2.75 | 57 | +90.3% | 46% | 0.5x | [보기](C0696_vol_down_ZECUSDT_1h.md) |
| C700 | C | 하이킨아시 연속봉 | XRPUSDT | 4h | 1.67 | 1.69 | 108 | +63.7% | 32% | 1x | [보기](C0700_heikin_XRPUSDT_4h.md) |
| C701 | C | 변동성 수축 후 돌파 (볼린저 스퀴즈) | ZECUSDT | 1h | 1.83 | 1.75 | 70 | +59.6% | 30% | 0.5x | [보기](C0701_squeeze_ZECUSDT_1h.md) |
| C702 | C | 횡단면 모멘텀/리버설 (10개 코인 순위) | ALL | 1d | 2.02 | 1.97 | 61 | +128.5% | 60% | 0.5x | [보기](C0702_xsmom_ALL_1d.md) |
| C716 | C | 펀딩비 쏠림 | ETHUSDT | 30m | 1.67 | 1.63 | 61 | +48.9% | 27% | 1x | [보기](C0716_funding_ETHUSDT_30m.md) |
| C717 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | XRPUSDT/ZECUSDT | 1h | 1.79 | 1.68 | 86 | +35.0% | 24% | 1.5x | [보기](C0717_pairs_XRPUSDT-ZECUSDT_1h.md) |
| C719 | C | OBV 거래량 모멘텀 | ZECUSDT | 30m | 1.72 | 1.76 | 154 | +52.2% | 46% | 1x | [보기](C0719_obv_ZECUSDT_30m.md) |
| C720 | C | 일목균형표 | ETHUSDT | 30m | 2.23 | 2.12 | 79 | +31.9% | 20% | 2x | [보기](C0720_ichimoku_ETHUSDT_30m.md) |
| C726 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | TRXUSDT/LINKUSDT | 30m | 1.74 | 2.00 | 67 | +16.6% | 19% | 2.5x | [보기](C0726_pairs_TRXUSDT-LINKUSDT_30m.md) |
| C727 | C | Ornstein-Uhlenbeck 평균회귀 (z-score) | ZECUSDT | 5m | 2.46 | 2.46 | 103 | +31.2% | 20% | 1x | [보기](C0727_zscore_mr_ZECUSDT_5m.md) |
| C728 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | XRPUSDT/LINKUSDT | 15m | 1.92 | 2.05 | 155 | +24.6% | 23% | 2x | [보기](C0728_pairs_XRPUSDT-LINKUSDT_15m.md) |
| C729 | C | 미결제약정(OI) × 가격 | ALL | 30m | 2.05 | 1.84 | 230 | +8.2% | 6% | 0.5x | [보기](C0729_oi_trend_ALL_30m.md) |
| C731 | C | Ornstein-Uhlenbeck 평균회귀 (z-score) | XRPUSDT | 15m | 1.88 | 1.85 | 53 | +20.0% | 21% | 1x | [보기](C0731_zscore_mr_XRPUSDT_15m.md) |
| C736 | C | 변동성 수축 후 돌파 (볼린저 스퀴즈) | ZECUSDT | 1h | 1.79 | 2.08 | 54 | +70.7% | 31% | 1x | [보기](C0736_squeeze_ZECUSDT_1h.md) |
| C738 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | BNBUSDT/ZECUSDT | 30m | 1.95 | 1.98 | 31 | +12.7% | 6% | 4.5x | [보기](C0738_pairs_BNBUSDT-ZECUSDT_30m.md) |
| C740 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | XRPUSDT/ETHUSDT | 15m | 1.83 | 2.13 | 80 | +26.9% | 20% | 2x | [보기](C0740_pairs_XRPUSDT-ETHUSDT_15m.md) |
| C741 | C | 선형회귀 추세 유의성 | DOGEUSDT | 1h | 1.70 | 1.86 | 118 | +64.3% | 51% | 0.5x | [보기](C0741_linreg_DOGEUSDT_1h.md) |
| C745 | C | 아룬 추세 | DOGEUSDT | 30m | 1.63 | 1.96 | 92 | +32.7% | 45% | 1.5x | [보기](C0745_aroon_DOGEUSDT_30m.md) |
| C747 | C | 일목균형표 | ALL | 4h | 1.90 | 1.95 | 164 | +22.4% | 21% | 1x | [보기](C0747_ichimoku_ALL_4h.md) |
| C748 | C | 페어 트레이딩 (공적분 스프레드 평균회귀) | ETHUSDT/TRXUSDT | 30m | 1.86 | 1.80 | 132 | +40.7% | 30% | 1.5x | [보기](C0748_pairs_ETHUSDT-TRXUSDT_30m.md) |
| C750 | C | 하락추세 반등 매도 (상승추세 눌림 매수) | LINKUSDT | 15m | 2.33 | 1.83 | 66 | +23.3% | 23% | 2.5x | [보기](C0750_rally_fade_LINKUSDT_15m.md) |
| C752 | C | 일목균형표 | DOGEUSDT | 4h | 1.89 | 1.84 | 63 | +36.7% | 25% | 1.5x | [보기](C0752_ichimoku_DOGEUSDT_4h.md) |
| C754 | C | 시계열 모멘텀 (변동성 정규화) | DOGEUSDT | 4h | 1.76 | 2.12 | 153 | +80.9% | 41% | 0.5x | [보기](C0754_tsmom_DOGEUSDT_4h.md) |
| C755 | C | OBV 거래량 모멘텀 | BNBUSDT | 30m | 1.68 | 1.70 | 62 | +30.5% | 38% | 1x | [보기](C0755_obv_BNBUSDT_30m.md) |
| C757 | C | 파라볼릭 SAR | XRPUSDT | 4h | 1.95 | 1.64 | 102 | +40.4% | 23% | 1x | [보기](C0757_psar_XRPUSDT_4h.md) |
| C759 | C | 이동평균 교차 추세추종 | ALL | 1h | 1.70 | 1.86 | 212 | +7.9% | 6% | 1.5x | [보기](C0759_ma_cross_ALL_1h.md) |
| C760 | C | 펀딩비 쏠림 | XRPUSDT | 30m | 1.92 | 1.90 | 69 | +53.5% | 41% | 1x | [보기](C0760_funding_XRPUSDT_30m.md) |
