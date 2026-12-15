# How we benchmark a big sale

This is the method behind the [15 December 2026 result](../../results/2026-12-15/big-sale-benchmark.md).

## Where it runs

On a SeatLayer environment of its own. It is separate from the live service and runs the same software: the same line, seat map, seat holds and orders.

## Who the buyers are

A load tool creates them. They are not people. Each one is a separate buyer who makes the main requests of a buyer's page: join, read the line, read the map, hold seats, order. The requests cross the public internet, and the load tool may send them for all buyers from one location.

| Step | What each buyer does |
| --- | --- |
| Arrive | 70,000 in the two minutes before the opening, 10,000 over the next seven minutes, 20,000 in a second rush of two minutes |
| Wait | Reads the line's state every few seconds. Some leave while they wait |
| Choose | Looks at the map for 5 to 30 seconds, then asks for seats the map shows as free |
| Seat already taken | Tries other seats, up to four times |
| Decide | Orders, lets the seats go, or leaves them until the time runs out |

Orders are free and limited to about two a second, so this benchmark does not measure payments. It does not open the live seat updates of a buyer's page either; the [September run](../../results/2026-09-18/concurrency-benchmark.md#live-inventory-updates) measured those.

## What we do during the sale

- **Forced restart.** Four minutes after the benchmark starts, the event's seat system is restarted on purpose, in the middle of the rush.
- **Stop rules.** The benchmark stops by itself on three server errors or three time-outs.

## What we check afterwards

1. Sold, free and held seats add up to every seat of the event.
2. The seats in confirmed orders are exactly the seats marked as sold.
3. No seat is in two orders, and no order is without seats.
4. Every unpaid seat is back on sale.
5. Nobody whose place in the line came up was passed over.

## How times are measured

From the moment the load tool sends a request to the moment it has the answer, network included. "95% within 0.6 s" means 95 of 100 requests were answered in that time or less, counted in five-second periods.

The run files give every five-second row. The load tool itself is not published.
