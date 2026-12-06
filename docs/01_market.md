# 01. 시장조사: K-뷰티 글로벌 트렌드 분석 자동화

> **한 줄 요약:** 아마존 랭킹·구글 트렌드·틱톡을 K-뷰티 기준으로 한 화면에 묶어 주는 툴은 없어서, 지금은 채널별 툴 2~3개를 구독하거나 엑셀로 수작업 통합하는 수밖에 없다.

- 조사일: 2026-12-06 (웹 검색)
- 내 문제: 국내외 K-뷰티 트렌드 분석을 자동화하고 싶다. 아마존 랭킹, 구글 트렌드 키워드, 틱톡 데이터처럼 실제 엔드마켓 소비자 데이터가 들어가야 한다. 지금은 채널마다 따로 조사하고 정리해야 해서 불편하다.

---

## 1. 경쟁자 3단 표

| 유형 | 서비스·방법 | 누가 쓰나 | 잘하는 것 | 불만 | 출처·날짜 |
|---|---|---|---|---|---|
| **직접 경쟁** | **Spate**: 뷰티 트렌드 SaaS. 구글 검색 신호 200억 건과 틱톡 영상 6천만 건을 분석 | 로레알, 에스티로더 같은 글로벌 대기업의 인사이트·마케팅팀 | 구글 검색과 틱톡을 함께 보고 국가별 트렌드를 추적. K-뷰티 리포트도 발행 | **가정**: 아마존 판매·랭킹 데이터는 다루지 않는 것으로 보임. 대기업용 계약형이라 1인·중소 브랜드에는 비쌀 것으로 추정 | [Spate 뷰티](https://spate.nyc/beauty), [Spate K-뷰티 블로그](https://www.spate.nyc/blog/k-beauty-beyond-skincare-where-consumer-demand-is-moving-across-hair-scalp-and-body) (날짜 미확인) |
| **직접 경쟁** | **Trendier AI**: K-뷰티 특화 인텔리전스. 글로벌 마켓플레이스 25~30곳 이상의 데이터를 LLM으로 질의 | K-뷰티 브랜드, 리테일러, 소싱 바이어 (자사 주장 3,000곳 이상) | 미국·한국·일본·동남아·유럽 마켓 데이터를 통합하고 K-뷰티 연간 전망을 냄 | **가정**: 가격을 공개하지 않음. 데이터 범위는 자료마다 다름(25곳 이상, 30곳 이상). 틱톡 소비자 반응이나 구글 검색 데이터는 약할 수 있음 | [Bizcommunity 2026 전망](https://www.bizcommunity.com/article/innovation-experience-and-expansion-trendier-ai-2026-k-beauty-forecast-174776a), [Personal Care Insights](https://www.personalcareinsights.com/news/k-beauty-ai-trends.html), [Retail Dive (2025-06-25)](https://www.retaildive.com/press-release/20250625-how-data-is-reshaping-k-beauty-sourcing-a-look-at-the-2025-trend-summit-1) |
| **간접 경쟁** | **Helium 10**: 아마존 셀러 툴(키워드, BSR, 판매량 추정) | 아마존 셀러, 아마존 대행사 | 아마존 키워드 검색량, 경쟁 상품 분석, 판매량 추정 | 아마존 실제 수치와 맞지 않는다는 후기가 있음. 중소 셀러에게 비싸고 키워드 추적 한도가 적음. 해지 후에도 결제됐고 환불받지 못했다는 후기. 판매 이력을 2년치만 보관 | [Trustpilot](https://au.trustpilot.com/review/www.helium10.com?page=3), [Capterra (2026 페이지)](https://www.capterra.com/p/193503/Helium10/reviews/), [GorillaROI](https://www.gorillaroi.com/compare/helium-10-review) (개별 후기 날짜 미확인) |
| **간접 경쟁** | **Kalodata / FastMoss**: 틱톡샵 분석(상품, 크리에이터, 매출 추정) | 틱톡샵 셀러, 어필리에이트, 브랜드 마케터 | 틱톡샵에서 뜨는 상품과 영상, 크리에이터를 빨리 찾음 | Kalodata: 결제 후에야 한도를 알게 됨, 해지 후 결제, 응답 지연(Trustpilot 3.4점, 17건). 무료 체험에서 막힌 기능이 많음. 두 툴 모두 틱톡 공식 데이터가 아닌 추정치 | [Copyfy](https://www.copyfy.io/en/blog/kalodata-review), [Capterra Kalodata](https://www.capterra.com/p/10013207/Kalodata/), [Movable Ad](https://movablead.net/blogs/kalodata-fastmoss) (날짜 미확인) |
| **현상 유지** | **구글 트렌드와 무료 리포트를 직접 확인**: 화해 글로벌 랭킹, 컨설팅 리포트, 뉴스레터 | 1인 메이커, 중소 브랜드의 해외영업·마케팅 담당 | 무료이고 바로 볼 수 있음. 국가별 관심도 흐름을 파악할 수 있음 | 구글 트렌드는 0~100 상대 지수라 절대 검색량을 알 수 없고 시장 규모를 판단하기 어려움. 리포트는 월 단위라 늦고, 내 카테고리에 맞춰 볼 수 없음(**가정**) | [Google Trends FAQ](https://support.google.com/trends/answer/4365533?topic=13975), [G2 Google Trends](https://www.g2.com/products/google-trends/), [화해 글로벌 랭킹 (2025-10)](https://business.hwahae.co.kr/insight/en-global-kbeauty-trends-2025-10/) |
| **현상 유지** | **엑셀에 수작업 정리**: 아마존, 틱톡, 구글을 각각 보고 복사해 붙여 넣음 | 나 같은 실무자 | 내 관점에 맞게 자유롭게 정리할 수 있고 비용이 들지 않음 | 엑셀만 쓰면 금방 엉망이 된다는 실무자 글이 있음. 틱톡 트렌드는 수작업으로 따라가기에 너무 빠름. 반짝 유행과 실제 트렌드를 구분하기 어려움 | [Sprout Social 커뮤니티](https://community.sproutsocial.com/get-give-advice-44/influencer-log-tracking-375), [Gumloop](https://www.gumloop.com/blog/brand-marketing-workflows), [GCI/WGSN](https://www.gcimagazine.com:443/consumers-markets/news/22892751/wgsns-tiktok-analytics-platform-sorts-out-the-social-media-chaos) (날짜 미확인) |

---

## 2. 핵심 불만 1~2개

1. **채널이 쪼개져 있다.** 아마존은 Helium 10, 틱톡은 Kalodata, 구글·틱톡은 Spate처럼 채널마다 툴이 따로다. 결국 여러 툴을 구독하거나 엑셀로 수작업 통합해야 하고, 그 정리는 금방 엉망이 된다.
2. **숫자를 믿기 어렵고 값이 비싸다.** 서드파티 툴의 아마존·틱톡 수치는 추정치이고, 실제 수치와 다르다는 후기가 있다. 구글 트렌드는 상대 지수다. 여기에 결제·해지 문제와 높은 가격까지 겹친다.

---

## 3. 확인한 것과 가정

### 확인한 것 (출처 있음)
- 아마존, 구글, 틱톡을 K-뷰티 기준으로 한 번에 묶어 보여주는 툴은 검색 결과에 없었다.
- Spate는 구글과 틱톡을 다루고, 아마존을 다룬다는 근거는 찾지 못했다.
- Helium 10에는 정확도, 가격, 결제·해지, 데이터 보관 기간에 대한 실사용자 불만이 있다(Trustpilot, Capterra).
- Kalodata에는 결제·해지, 페이월에 대한 불만이 있다(Trustpilot 3.4점, 17건, Capterra).
- 구글 트렌드는 상대 지수이고 절대 검색량을 주지 않는다(구글 공식 FAQ, G2 요약).
- 엑셀 수작업 관리가 금방 엉망이 된다는 실무자 글이 있다(Sprout Social 커뮤니티).

### 가정 (근거 부족, 인터뷰로 확인 필요)
- Spate와 Trendier AI는 대기업용이라 1인·중소 브랜드에는 비쌀 것이다(가격 비공개, 독립 후기 없음).
- Trendier AI는 틱톡·구글 같은 소비자 반응 데이터가 약할 것이다.
- 무료 리포트는 너무 늦고 내 카테고리에 맞지 않아 실무에 바로 쓰기 어렵다.
- 실무자들이 실제로 아마존, 구글, 틱톡을 모두 확인하고 있다. 이 부분은 인터뷰 질문 2번으로 확인한다.

### 조사 한계
- Reddit 원문 스레드는 이번 검색 결과에 나오지 않았다.
- 일부 출처(Copyfy, GorillaROI 등)는 제휴 링크가 있는 블로그라 편향됐을 수 있다.
- 개별 후기 날짜를 확인하지 못한 항목은 "날짜 미확인"으로 표시했다.
