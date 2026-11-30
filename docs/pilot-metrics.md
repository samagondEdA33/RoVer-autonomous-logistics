# Metrics for the first café pilot

Agree on one mapped route with one café before the first shift. Record the partner's commitments on test dates and order windows, order volume expected and offered, loading and handoff responsibilities, service window, pilot price and payment terms. Agree on what counts as a successful handoff, when to intervene, and how to log cancellations and incidents. Use route and handoff IDs in shared records.

## Records to keep

| Record | Grain | Fields |
| --- | --- | --- |
| Trips | One row per rover dispatch, keyed by `trip_id` | Date, shift ID, rover configuration, route ID, mapped one-way distance and measurement method, actual outbound and return distance, surface and conditions, payload mass, loading, departure, arrival, return and ready-for-next-order times, battery energy or state of charge, outcome and evidence reference. |
| Orders | One row per order request, keyed by `order_id` | Request and ready times, eligibility, accepted or declined, assigned mode and `trip_id`, actual fulfillment mode, handoff ID, promised and actual handoff times, final outcome and reason, agreed fee, amount received after refunds and payment status. Two orders can share a trip ID. Preserve previous trip assignments if an order is retried. |
| Interventions | One row per intervention, keyed by event ID and linked to `trip_id` | Timestamp, reason, location by route segment, response and operator minutes. Use the same record for remote or on-site assistance, unexpected stops, and fallback to a courier. |
| Shifts | One row per shift, keyed by shift ID | Scheduled and available minutes, paid staffing time, charging and downtime, maintenance, connectivity and other operating costs, plus links to courier baseline records. |

Mark each closed trip as completed without unplanned assistance, completed with assistance, or unsuccessful. A trip carrying multiple orders counts as completed when the rover completes all assigned deliveries under the agreed handoff criteria. Record the individual order outcomes even when a trip is unsuccessful. Record the return and any downtime before the rover is ready again.

## How to report results

- **Order completion.** For orders accepted for Rover6 with a final outcome, show how many the rover completed, how many the fallback courier completed, and how many failed or were canceled. Count each order once, including accepted orders that fail before dispatch. Show pending and declined requests separately. For on-time rover completion, count handoffs by Rover6 within the agreed window over the same denominator.
- **Trip completion and assistance.** Report each of the three trip outcomes over all dispatched trips with a final outcome. Include interventions and operator minutes per dispatched trip. Keep the numerator and denominator with every percentage.
- **Pairing.** For feasibility, report how many attempts carrying two orders completed both handoffs on time out of all paired attempts with a final outcome. Track distinct handoff points. For usage, divide trips that depart with two orders by all dispatched trips. Record whether available orders were eligible to share a trip.
- **Cycle time and throughput.** Measure time from loading start to readiness for the next order, with separate times for loading, outbound, handoff and return. Report completed orders per scheduled shift and per scheduled rover-hour. Include time spent charging or awaiting service in scheduled hours.
- **Cost and revenue.** Track paid completed orders, actual order and shift fees received, energy, paid staff time, service and parts, connectivity, and fallback courier spend. Divide recurring pilot operating costs by distinct completed orders and state which modes the denominator includes. Report the number of paid orders alongside order revenue, and show setup and capital costs separately. Record paid shift coverage once, including when one operator supports multiple runs.

## Courier baseline

Collect actual courier time and cost on the same route for comparable cargo, service windows and order volumes. Include dispatch or waiting, handoff, failures and repeat attempts, and record rates, minimum fees and surcharges used. Compare completion, on-time performance, elapsed service time and recurring cost per completed order over the matched sample. Record how many matched observations support the comparison.
