# 100,000 buyers for one event: full-scale benchmark, 15 December 2026

In a full-scale benchmark on 15 December 2026, 100,000 buyers arrived for one 36,000-seat event within 11 minutes, with zero server errors. They joined the waiting line. Those whose turn came chose seats on the map and ordered. It ran on the same software that runs live events.

![Buyers waiting in the line during the full-scale benchmark](big-sale.svg)

## Result

| What | Result |
| --- | --- |
| Buyers who joined the line | 100,000, at up to 620 a second |
| Most buyers waiting at once | 72,735 |
| Let in to choose seats | 27,525 |
| Server errors | 0 |
| Time-outs | 0 |
| Restart of the event's seat system during the sale | 1, forced on purpose. No buyer saw an error |
| Seats sold twice | 0 |
| Time to hold a seat | 95% within 0.6 s in 116 of 128 five-second periods |

Holding a seat was slowest in the first 20 seconds after the opening, when 95% of requests took up to 1.8 s. The slowest period after that was 1.3 s. These are times for the whole request, not only our part of it.

## Was the line fair?

Everyone who joins before the opening gets a place by a random draw, so refreshing the page or arriving a second earlier gives no advantage. The benchmark shows it: whichever ten seconds buyers arrived in, between 38% and 40% of them got a turn.

| Arrived (seconds after the first buyer) | Joined | Got a turn |
| --- | ---: | ---: |
| 0 to 10 | 5,825 | 39.9% |
| 10 to 20 | 5,834 | 39.1% |
| 20 to 30 | 5,839 | 39.8% |
| 30 to 40 | 5,828 | 38.8% |
| 40 to 50 | 5,835 | 38.7% |
| 50 to 60 | 5,834 | 39.2% |
| 60 to 70 | 5,831 | 39% |
| 70 to 80 | 5,837 | 39.7% |
| 80 to 90 | 5,830 | 38.4% |
| 90 to 100 | 5,834 | 39.9% |
| 100 to 110 | 5,832 | 39.1% |
| 110 to the opening | 6,024 | 39% |

- 70,183 buyers joined before the opening. Nobody was let in before it.
- Nobody whose place had come up was passed over.
- The 29,817 buyers who joined after the opening waited behind the draw. None of them had a turn yet when the benchmark ended, 11 minutes after the opening.

## Was every seat accounted for?

We checked all 36,000 seats after the last unpaid cart ran out.

| Seats | |
| --- | ---: |
| Sold | 2,881 |
| Free | 33,119 |
| Left in a cart | 0 |
| **Total** | **36,000** |

- 1,229 confirmed orders hold exactly the 2,881 sold seats. No seat is in two orders, and no order is without seats.
- 857 requests asked for a seat another buyer already had. Each one was refused.

## How many seat requests can one event answer?

A second run on the same day left the line out and sent seat requests straight to one 36,000-seat event. The limit was 95% of requests answered within 1 second. The highest step inside that limit was 400 requests a second.

| Seat requests a second | Seat held | Seat already taken | Half answered within | 95% answered within | Server errors |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 119/s | 75/s | 0.37 s | 0.74 s | 0 |
| 300 | 163/s | 132/s | 0.40 s | 0.76 s | 0 |
| 400 | 197/s | 199/s | 0.48 s | 0.86 s | 0 |

The times are the slowest five-second period of each step. Buyers in this run chose from the same seats on purpose, so about half of the requests at 400 a second asked for a seat that was already taken. The run began with a step of 100 a second, and its first 20 seconds were slower than the limit.

In a real sale the line keeps the number of requests well below this, so seats stay quick to hold.

## Conditions

- **Where:** a SeatLayer environment that is separate from the live service and runs the same software.
- **Buyers:** created by a load tool, from one location. They joined, waited, opened the map, chose one to four seats, and then ordered, let go or left.
- **Orders:** free orders, limited to about two a second, so most carts ran out unpaid and their seats went back on sale. The event did not sell out.
- **Not in this benchmark:** payments, and live seat updates to open pages. The [September run](../2026-09-18/concurrency-benchmark.md#live-inventory-updates) delivered 400,000 of 400,000 live updates to 10,000 viewers.
- **Length:** the benchmark was stopped 11 minutes after the opening, with 72,471 buyers still waiting.
- **Repeated requests:** 1,546 requests out of about 973,000 were turned away on the load tool's own shared connections and sent again.

The result describes this event and these conditions. It is not a promise of the same times for every event.

## Files

| File | What is in it |
| --- | --- |
| [`results.json`](results.json) | The headline figures in one small file |
| [`runs/sale-with-line.json`](runs/sale-with-line.json) | The whole sale, in five-second rows |
| [`runs/draw-check.json`](runs/draw-check.json) | Who got a turn, by arrival time |
| [`runs/seat-requests-without-line.json`](runs/seat-requests-without-line.json) | The steps from 100 to 400 seat requests a second |
| [`seat-check.json`](seat-check.json) | The check of all 36,000 seats after the sale |
| [`SHA256SUMS`](SHA256SUMS) | Checksums of these files |

[How a very big sale works](../../architecture/big-sales.md) · [How we benchmark a big sale](../../benchmarks/big-sale/README.md) · [All results](../README.md)
