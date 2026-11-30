# Food delivery in Tashkent

[Back to RoVer](../README.md) · [Pilot metrics](pilot-metrics.md)

We are looking for a Tashkent café or bakery for a paid pilot on one mapped route. Our initial route-screening target is about 600 m one way, measured along the actual path. The numbers below give context for selecting a site and a courier benchmark. We will measure address eligibility, willingness to pay and operating cost at the pilot site.

## City and restaurant demand

Tashkent City's statistics department counted **6,299 active commercial enterprises in public catering** on 1 October 2026, including 77 large enterprises and 6,222 small enterprises and microfirms. Its preliminary January–September 2026 release put public-catering turnover at **UZS 37.5763 trillion** and reported 21.4% growth against the same period of 2025. The citywide turnover measure covers the sector across sales channels. [Tashkent City Statistics Department, section III, p. 3](https://toshstat.uz/2026/savdo/ichkisent.pdf#page=3) · [National Statistics Committee turnover series](https://siat.stat.uz/data/2827/?lang=en)

On 1 March 2026 the city counted 5,678 enterprises under the same public-catering definition. A separate national business-register series covers both accommodation and catering. It recorded 8,029 active enterprises and organizations in that broader category in Tashkent City on 1 November 2026. [March city release, section III, p. 3](https://toshstat.uz/2026/savdo/savdo2.pdf#page=3) · [National Statistics Committee business-register series](https://siat.stat.uz/data/1987/?lang=en)

Dodo IS provides an example of delivery volumes at three selected Tashkent locations. We checked the units' city in the Dodo IS location metadata and read the October 2026 monthly totals from `UnitRevenue.DeliveryCount` and `UnitRevenue.Count`. Deliveries per day use the 31 calendar days in October.

| Location | Reported delivery orders | Orders across channels | Deliveries per calendar day | Delivery share of orders |
| --- | ---: | ---: | ---: | ---: |
| [Tashkent-1 · unit 7](https://publicapi.dodois.io/uz/api/v1/unitinfo/7/monthrevenue/2026/10) | 2,411 | 8,109 | 77.8 | 29.7% |
| [Tashkent-3 · unit 10](https://publicapi.dodois.io/uz/api/v1/unitinfo/10/monthrevenue/2026/10) | 1,734 | 6,351 | 55.9 | 27.3% |
| [Tashkent-5 · unit 17](https://publicapi.dodois.io/uz/api/v1/unitinfo/17/monthrevenue/2026/10) | 1,482 | 5,916 | 47.8 | 25.1% |

The three locations belong to one chain and the monthly figures aggregate deliveries across distances and times. We will size the pilot from seven consecutive days of anonymized orders at the candidate site. For each order, we will check the mapped path, order-ready time, promised window, package and handoff conditions. We will measure whether two eligible orders can share a trip while meeting both delivery windows.

## Courier benchmark

Yandex Pro's Tashkent courier guide, updated 19 October 2026, lists UZS 6,000 per customer delivery and a base UZS 1,700 per kilometre. Paid route distance covers the courier's approach to the restaurant and the leg to the customer. A location demand factor of 1–3 applies to the distance component, with additional rules for some shifts and orders. [Yandex Pro Tashkent courier pay guide](https://pro.yandex.com/uz-ru/tashkent/knowledge-base/courier/dohod/money-for-delivery)

For a single order with a 1.5 km approach and a 0.6 km delivery leg, the example payout is **UZS 9,570** at demand factor 1 and **UZS 16,710** at factor 3, before other adjustments. The calculation is `6,000 + 1,700 × (1.5 + 0.6) × demand factor`. This measures the courier's payout. We will use the café's actual invoice or payment record to compare merchant costs, and measure both modes on the same route, delivery window and handoff terms. [Yandex Pro pay calculation](https://pro.yandex.com/uz-ru/tashkent/knowledge-base/courier/dohod/money-for-delivery) · [Yandex Delivery's dynamic customer pricing in Uzbekistan](https://delivery.yandex.uz/ru/)

## Yandex R4 benchmark

Yandex introduced its fourth-generation delivery robot for series production in 2025. It reports a 61 L cargo bay with up to 25 kg capacity and two independently accessible compartments. It also reports up to 70 km on one charge and about 10 hours of operation on average, with a replaceable battery. The figures describe Yandex's R4. We use them to identify measurements for Rover6, including separate handoffs, energy per complete trip, time on charge, and time to restore service. [Yandex R4 engineering overview](https://autonomy.yandex.ru/blog/ot-prototipa-iz-fanery-do-dvuh-millionov-uspeshnyh-dostavok-kak-za-sem-let-izmenilis-rovery-yandeksa)

We aim to build a lower-cost vehicle for our initial operating conditions in Tashkent. A comparable R4 unit manufacturing cost remains unverified in the cited Yandex materials. We will evaluate hardware cost at a stated production volume using an equivalent scope for components, labor, tooling, integration and acceptance testing. We will evaluate service cost separately using measured shift costs and completed handoffs. [Yandex R4 launch announcement](https://www.yandex.ru/company/news/23-10-2025-02)
