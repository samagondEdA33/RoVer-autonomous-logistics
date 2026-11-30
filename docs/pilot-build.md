# Tashkent pilot build proposal

The next pilot build is for short, mapped café deliveries on one agreed route in Tashkent. We develop the software and mechanical design in-house. The build budget includes labor and additional use of available workshop equipment. The [Rover6 test summary](test-results.md) describes the current prototype. The requirements below guide the next build and its acceptance tests.

## Build priorities

| Area | Design priority | Acceptance evidence |
| --- | --- | --- |
| Motion and stopping | A hardware stop path independent of the main computer and cellular connection. A deliberate operator check before motion resumes after a stop. | Record stop time and distance with the speed, load and surface documented. Test commanded stops and the loss of communications or navigation data on a controlled course. |
| Perception and navigation | Choose sensors for the actual route, including direct sun, shadow, dust and nearby obstacles. The [A1 datasheet](https://bucket.download.slamtec.com/7fe7e3656e811ab1a645753af40809f05fa7ddcd/LD108_SLAMTEC_rplidar_datasheet_A1M8_v2.4_en.pdf) limits its suitability outdoors to conditions without direct sunlight exposure. | Record localization interruptions, obstacle detection, operator assists and unintended stops along the same surveyed route and across intended conditions. |
| Power and protection | Serviceable battery and electrical enclosure, protected wiring and connectors, thermal management and access for cleaning. | Record energy per trip and charging time. Check temperatures under load and enclosure protection on the assembled machine before extending the operating conditions. |
| Handoff and cargo | Cleanable compartment, clear lock state, secure access for the intended customer and separation of orders where needed. | Record correct handoffs, failed unlocks, pack condition and delay. Test two orders at the same handoff point before expanding to separate stops. |
| Service and remote support | Accessible replaceable modules, versioned software and recoverable trip records. The first pilot uses dedicated operator coverage and a courier fallback. | Record recovery time, actual operator minutes, repairs and completed orders after interruptions. |

## Release sequence

1. Record the exact hardware, firmware and software versions. Confirm the command path on the [drive-power-disconnected bench](../jury_demo/README.md) before measuring stop time and distance on a controlled course.
2. Survey the café route. Measure surface transitions and check crossings, coverage, waiting points and room for pedestrians. Run supervised tests under the conditions the route permits.
3. Agree the handoff window and fallback with the café before accepting paid orders. Start with one machine and link the [order and trip records](pilot-metrics.md) to the build revision.
4. Use the actual cost and service records before deciding whether to change the sensors, increase the route length or add a second machine.

The procurement estimate should identify the build revision, quantities and assembly costs. Track the costs of route setup, operator coverage, maintenance and fallback through the pilot. Report cost per completed order alongside comparable courier time and costs at the same café.

## Budget options for one rover

We estimated the reference build at **UZS 26.84 million** in the 28 November 2026 parts-and-assembly worksheet. It includes ordinary assembly and bench checks. The options below add proposed incremental labor, workshop time, materials and a 10% contingency on those additions. They are planning estimates before freight and import charges.

| Option | Planning budget | Purpose and trade-off |
| --- | ---: | --- |
| Budget | UZS 31.6m | Controlled testing and restricted routes. Includes the independent stop requirement. Sensor and enclosure choices limit weather and direct-sun operation. |
| Mid-range | UZS 39.7m | Proposed for the first outdoor café route after acceptance. Adds allowance for outdoor sensors, enclosure and thermal work, monitoring and access for repairs. |
| Extended | UZS 62.4m | Adds allowance for more robust outdoor perception, a quick-change battery mechanism, diagnostics and separately accessible order spaces. These features require integration and demand validation. A spare battery is budgeted separately. |

| Paid handoffs per shift | Paid handoffs per month | Capital allocation per handoff | Available per handoff for other costs at UZS 7,500 |
| ---: | ---: | ---: | ---: |
| 6 | 156 | UZS 7,061 | UZS 439 |
| 10 | 260 | UZS 4,237 | UZS 3,263 |
| 14 | 364 | UZS 3,026 | UZS 4,474 |

This illustration uses the exact mid-range planning figure of UZS 39,654,622, 26 worked shifts a month and a 36-month straight-line capital allocation. Calculation per handoff is `39,654,622 ÷ 36 ÷ (26 × paid handoffs per shift)`. The utilization and tariff are assumptions. The remaining amount must cover operator time, energy, repairs, courier fallback and any capital or other costs excluded from the build estimate. See the [market benchmark](tashkent-market.md) for how we will compare the pilot with courier delivery.
