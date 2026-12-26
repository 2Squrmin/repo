# 검증 실험 물품 구매목록

[`06-equipment-list.md`](06-equipment-list.md)의 필요 물품을 기준으로 제품과 가격을 정한 목록이다. 팀 목록의 사양을 만족하는 범위에서 싼 제품을 골랐고, 이미 있거나 다른 물건으로 대신할 수 있는 것은 뺐다. 가격은 2026년 12월 21일부터 26일까지 조사한 값이며 국내 제품은 부가세를 포함한다. 달러 가격은 12월 18일 환율 1,338.6원으로 바꿨다. 수량과 단가를 고칠 수 있는 파일은 [`pem-cell-purchase-list.xlsx`](pem-cell-purchase-list.xlsx)이다.

## 금액

| 항목 | 금액 (원) |
|---|---|
| 물품 합계 | 907,642 |
| 셀의 관세와 수입 부가세, 추정 | 55,364 |
| 합계, 배송비 별도 | 963,006 |

셀의 관세 8 %와 부가세 10 %는 물품값에만 적용한 추정값이며, 해외 배송비가 정해지면 함께 늘어난다. 셀은 배송과 통관 기간을 미리 알 수 없으므로 가장 먼저 주문한다.

## 구매할 물품

번호는 [`06-equipment-list.md`](06-equipment-list.md)의 번호이다.

| 번호 | 품목 | 사양 | 수량 | 단가 (원) | 금액 (원) | 구매처 |
|---|---|---|---|---|---|---|
| 1 | 소형 PEM 전해 셀 | H-TEC E208, 활성면적 16 cm², 2 V에서 최대 4 A, 애노드 물 5~60도, 수소와 산소 관 분리 | 1 개 | 294,492 | 294,492 | [Fuel Cell Store, 220달러](https://www.fuelcellstore.com/fuel-cell-education-products/educational-single-cells/electrolysis-single-cell/1-cell-rebuildable-pem-electrolyzer-kit-htec-e208) |
| 2 | 프로그래머블 직류 전원 모듈 | M5Stack M137, 0.5~30 V, 0~5 A, 정전류 | 1 개 | 47,960 | 47,960 | [디바이스마트 M137](https://www.devicemart.co.kr/goods/search?search_text=M137) |
| 2 | 전원 모듈 제어기 | M5Stack Basic V2.7, 전원 모듈에 끼워 전류와 전압 상한을 설정 | 1 개 | 72,820 | 72,820 | [디바이스마트 K001-V27](https://www.devicemart.co.kr/goods/search?search_text=M5Stack+Basic+v2.7) |
| 2 | 전원 모듈용 어댑터 | 12 V, 3 A, 5.5/2.1 mm | 1 개 | 8,030 | 8,030 | [디바이스마트 HT-AD147](https://www.devicemart.co.kr/goods/search?search_text=HT-AD147) |
| 3 | 차단용 MOSFET | 5 V 신호로 켜지는 로직 레벨 | 1 개 | 1,430 | 1,430 | [디바이스마트 IRLZ44NPBF](https://www.devicemart.co.kr/goods/view?no=15947109) |
| 4 | 션트저항 | 0.1 Ω, 10 W, 4단자, 실제 저항은 교정으로 정함 | 1 개 | 19,580 | 19,580 | [디바이스마트 RMF-R100-0.5-P](https://www.devicemart.co.kr/goods/view?no=20614) |
| 5 | DAQ 보드 | 아두이노 우노 R3 호환 | 1 개 | 6,050 | 6,050 | [디바이스마트 SZH-EK107](https://www.devicemart.co.kr/goods/search?search_text=SZH-EK107) |
| 5 | DAQ 전압 입력 | ADS1115, 16비트, 셀 전압과 션트 전압의 차동 2채널 | 1 개 | 4,730 | 4,730 | [디바이스마트 VLT-AD004](https://www.devicemart.co.kr/goods/search?search_text=VLT-AD004) |
| 5, 9 | 열전대 판독 모듈 | MAX6675, K형 | 2 개 | 7,370 | 14,740 | [디바이스마트 SZH-CH031](https://www.devicemart.co.kr/goods/search?search_text=SZH-CH031) |
| 7 | 항온수조용 순환 가열기 | 오쿠 OCC-SV1200 수비드 기기, 25~90도, 0.1도 단위 설정, 물통에 끼워 씀 | 1 대 | 171,390 | 171,390 | [다나와](https://plan.danawa.com/info/?nPlanSeq=4155) |
| 8 | 눈금 실린더 | 100 mL, 폴리프로필렌, 두 개를 번갈아 씀 | 2 개 | 26,290 | 52,580 | [캐시바이 Nalgene 3662-0100PK](https://cacheby.com/@daeilscience/products/9ceacf84-b05f-11ea-b3de-0242ac130004) |
| 8 | 수상치환용 물통 | 눈금 실린더를 거꾸로 세울 수 있는 깊이 | 1 개 | 12,474 | 12,474 | [캐시바이 Supertek CH11869/3](https://cacheby.com/@cacheby/products/dfb41892-92ff-11eb-a8b3-0242ac130003) |
| 9 | K형 열전대 | 프로브형, 애노드 물 입구와 출구에 하나씩 | 2 개 | 10,120 | 20,240 | [디바이스마트 RT-03K](https://www.devicemart.co.kr/goods/search?search_text=RT-03K) |
| 10 | 기압계 | BMP280 모듈 | 1 개 | 2,860 | 2,860 | [디바이스마트 VLT-THM028](https://www.devicemart.co.kr/goods/search?search_text=VLT-THM028) |
| 11 | 탈이온수 | 저항률 1 MΩ cm 이상 | 1 통, 20 L | 24,750 | 24,750 | [캐시바이 대정화금 Water CP 20L](https://cacheby.com/@cacheby/products/921155ec-e732-40cc-ae05-ee0068b70ce5) |
| 14 | 기준 전압원 | LM4040, 전압 교정 비교용 | 1 개 | 15,070 | 15,070 | [디바이스마트 Adafruit LM4040](https://www.devicemart.co.kr/goods/view?no=1272379) |
| 18 | 전도도 측정기 | 휴대용 TDS, EC 측정기, 세션 전 탈이온수 점검용 | 1 개 | 14,080 | 14,080 | [디바이스마트 Coms HD416](https://www.devicemart.co.kr/goods/view?no=1385797) |
| 19 | 4선식 배선 | 바나나 악어 케이블 4쌍 | 1 세트 | 7,040 | 7,040 | [디바이스마트 Voltly](https://www.devicemart.co.kr/goods/view?no=15960156) |
| 19 | 2 mm 바나나 변환 어댑터 | 셀 단자용, 빨강과 검정 하나씩 | 1 세트 | 10,626 | 10,626 | [디바이스마트 해외 부품 973600101, 973600100](https://www.devicemart.co.kr/goods/search?search_text=973600101) |
| 20 | 기체 튜브와 연결구 | 셀 수소 출구에서 눈금 실린더까지, 내경 4 mm | 1 세트 | 11,770 | 11,770 | [캐시바이 고려에이스 KA-22-47](https://cacheby.com/@cacheby/products/347b9e3e-1458-11ec-82a8-0242ac130003) |
| 7 | 연동 펌프 | 12 V, 분당 최대 100 mL, 데운 물을 셀로 순환 | 1 개 | 49,830 | 49,830 | [디바이스마트 Adafruit ada-1150](https://www.devicemart.co.kr/goods/view?no=14600697) |
| 7 | 펌프 전원 | 12 V 1 A 어댑터와 DC 잭 단자 | 1 세트 | 6,820 | 6,820 | [디바이스마트](https://www.devicemart.co.kr/goods/view?no=1317329) |
| 7 | 물 순환용 실리콘 튜브 | 내경 4 mm, 외경 6 mm | 3 m | 1,430 | 4,290 | [디바이스마트 SZH-GNP158](https://www.devicemart.co.kr/goods/view?no=1329772) |
| 24 | 보호안경 |  | 4 개 | 3,850 | 15,400 | [캐시바이 3M Virtua](https://cacheby.com/@cacheby/products/26ffe662-5bd4-11eb-ae93-0242ac130002) |
| 25 | 수소 누출 감지기 | MQ-8 센서 | 1 개 | 18,590 | 18,590 | [디바이스마트 DFRobot MQ-8](https://www.devicemart.co.kr/goods/view?no=39193) |

7번의 연동 펌프와 튜브는 팀 목록에 따로 적혀 있지 않지만, [`01-setup.md`](01-setup.md)의 두 방식 가운데 수조 물을 셀 급수로 순환시키는 방식을 쓰는 데 필요하다.

## 사지 않는 것

| 번호 | 품목 | 준비 방법 |
|---|---|---|
| 6, 12, 13, 16 | 오실로스코프, 자, 멀티미터, 정밀 저울 | 팀이 가진 것을 쓴다. |
| 15 | 기준 저항, 전류계 | 팀 멀티미터로 션트를 교정한다. |
| 7 | 수조로 쓸 물통, 1 L 플라스틱병, 단열재 | 순환 가열기가 들어가는 깊은 냄비나 아이스박스, 깨끗한 병, 포장용 스티로폼을 쓴다. |
| 8 | 스탠드와 클램프 | 학교 실험실의 것을 쓴다. 쓸 수 있는지 먼저 확인한다. |
| 17 | 얼음물 | 냉동실 얼음으로 만든다. |
| 21 | 방수 처리 재료 | 셀을 물에 담그지 않으므로 쓰지 않는다. |
| 22 | 실험 대장과 라벨 | [`05-logbook-and-device-care.md`](05-logbook-and-device-care.md)의 표와 집에 있는 라벨을 쓴다. |
| 23 | 환기되는 실험 공간 | 학교 실험실을 쓴다. |
| 선택 | 포텐시오스탯 | 사지 않는다. 옴 저항은 E5로 구한다. |

## 셀을 E208로 정한 까닭

팀 문서는 정격 약 2 V, 1 A인 셀을 25, 35, 45, 55도에서 재도록 정하고 있다. 같은 회사의 E103은 88달러로 더 싸지만 설명서가 실온에서만 운전하도록 정해 네 온도를 잴 수 없다. 그래서 데운 물을 넣을 수 있는 셀 가운데 활성면적이 공개된 E208을 골랐다. 온도 조건을 실온 하나로 줄이기로 하면 E103으로 바꾸고 순환 가열기와 펌프도 뺄 수 있다.

## 주문 전에 확인할 것

- E208의 막 종류와 두께를 판매처에 묻는다. 팀 목록의 구매 전 확인 항목이며 제품 설명에는 나와 있지 않다.
- 순환 가열기가 25도와 35도에서 ±0.5도를 유지하는지 받은 뒤 열전대로 확인한다. 제품 설명에는 설정 범위와 단위만 나와 있다. 가격도 판매처마다 다르므로 주문할 때 다시 본다.
- 전원 모듈의 전류 정확도는 약 5 mA이다. 실제 전류는 션트로 재므로 측정값에는 영향이 작지만, 낮은 전류는 션트 값을 보며 맞춘다.
- 전도도 측정기는 물이 오염되지 않았는지 보는 데만 쓴다. 저항률은 탈이온수 제품의 사양으로 확인한다.
