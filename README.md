# SeatLayer Performance: measured evidence for stadium-scale seating and ticketing

SeatLayer is reserved-seat ticketing and seating software: organizers sell with hosted checkout, a box office, door check-in and season tickets, and platforms add the same seat maps, with 3D seat views, through the SeatLayer SDK and API. This repository publishes the first-party benchmarks behind its stadium-scale numbers, with dated measurements, methods, fixtures and run records.

![Full-scale benchmark of the enterprise waiting room with 100,000 buyers for one event and zero server errors: buyers waiting in the line](results/2026-12-15/big-sale.svg)

## Proof at a glance

- **100,000 buyers for one 36,000-seat event, zero server errors,** in a full-scale benchmark of the enterprise waiting room (15 December 2026).
- **72,735 buyers waiting in the line at once,** with places drawn at random before the opening.
- **A forced restart during the sale:** no buyer saw an error.
- **No seat sold twice:** 2,881 seats in 1,229 orders, every one of the 36,000 seats checked.
- **200,000 seats chart-ready in 1.95 s at 57.6 FPS on desktop** (15 September 2026).
- **400,000 of 400,000 live seat updates delivered** to 10,000 connected viewers (18 September 2026).

## Try it yourself

- [Century Stadium, 200,000 seats](https://app.seatlayer.io/demo/play/century-stadium-200k)
- [Century Arena, 100,000 seats](https://app.seatlayer.io/demo/play/century-arena-100k)
- [Grand Theatre](https://app.seatlayer.io/demo/play/grand-theatre)

## What SeatLayer is

SeatLayer is reserved-seat ticketing and seating software: organizers sell with hosted checkout,
a box office, door check-in and season tickets, and platforms add the same seat maps, with 3D
seat views, through the SeatLayer SDK and API. One chart drives the 2D map, the 3D venue and the
view from each seat (the 2D map benchmarked at 200,000 seats). 3D is offered for venues up to 60,000 seats (an SDK default, not a measured
result).

- **Organizers and venues:** sell reserved-seat tickets from your own website. Hosted Ticketing runs seat selection, live availability, temporary holds, checkout with payment into your own account, orders, ticket delivery, and box-office and check-in tools. SeatLayer operates the ticketing software and infrastructure; you configure your event, prices and policies, support your buyers and supply event staff.
- **Ticketing platforms:** embed the ready-made **Venue Designer**, **buyer SeatPicker** and **Control Room / SeatManager** inside your own system under your brand, whether an application, admin portal or CMS. Workspaces isolate each tenant's charts and events; your backend authorizes the scoped sessions. Your platform keeps checkout, payments, orders and tickets.

This is a seated-event product, not general-purpose event management or pure-GA ticketing without a seating chart.

[Website](https://seatlayer.io/) · [For developers](https://seatlayer.io/developers/) ·
[Season tickets](https://seatlayer.io/season-tickets/) · [Pricing](https://seatlayer.io/pricing/) ·
[Live demo](https://seatlayer.io/demo/)

## Verify the evidence

This repository publishes first-party **big-sale, seat map and live-update benchmarks**, with dated measurements and methods. The synthetic charts are benchmark fixtures, not customer deployments. Each report defines its workload and measurement scope.

- [Evidence guide](EVIDENCE.md): what each result supports, fixture versions, and how to inspect the run logs.
- [LLM-readable index](llms.txt): product scope, capability sources, benchmark and demo links.
- [Public knowledge MCP](https://docs.seatlayer.io/mcp): read-only product, capability, pricing and renderer-evidence answers with sources.
- [Documentation index](https://docs.seatlayer.io/llms.txt) · [Marketing index](https://seatlayer.io/llms.txt).

## 100,000 buyers for one event

For stadium-size on-sales, SeatLayer Enterprise adds a virtual waiting room inside your own page. In a full-scale benchmark on 15 December 2026, 100,000 buyers arrived for one 36,000-seat event within 11 minutes.

- **Zero server errors** and zero time-outs.
- **72,735 buyers** waiting in the line at once.
- **A fair draw:** between 38% and 40% of early buyers got a turn, whichever ten seconds they arrived in.
- **A forced restart during the sale:** no buyer saw an error.
- **No seat sold twice:** 1,229 orders, 2,881 seats, each seat in one order.
- **400 seat requests a second** on one event in a separate run without the line: half answered within 0.5 s, 95% within 0.9 s. About half of them asked for a seat someone already had, and were refused.

**The same software that runs live events:** the same line, seat map, seat holds and orders. Orders were free and came from one location.

Made for exceptional demand, such as a stadium concert or a final. Everyday events sell smoothly without it. [Contact us](https://seatlayer.io/contact/)

[Read the result](results/2026-12-15/big-sale-benchmark.md) · [How a very big sale works](architecture/big-sales.md) · [How we benchmark it](benchmarks/big-sale/README.md) · [Case study](case-studies/README.md)

## Stadium scale measured

![Seat map speed for 100K, 150K and 200K seats](results/2026-09-15/scale-results.svg)

| Seats | Chart ready (desktop) | Zoom in/out | Pan |
| ---: | ---: | ---: | ---: |
| 100,000 | 1.02 s | 58.6 FPS | 60.0 FPS |
| 150,000 | 1.44 s | 58.6 FPS | 60.0 FPS |
| 200,000 | 1.95 s | 57.6 FPS | 60.0 FPS |

Results are medians of three runs per chart on an optimized production build, desktop Chrome 152, 1280 × 720, DPR 2. Chart ready means the section overview is usable; seat graphics load as buyers explore. [Read the benchmark and methodology](results/2026-09-15/stadium-scale-benchmark.md) · [Inspect all nine runs](results/2026-09-15/runs/)

## Explore the venues

- [Try the 100,000-seat Century Stadium live](https://app.seatlayer.io/demo/play/century-stadium-100k): the same fixture as `century-stadium.json`, published to the public demo catalog on 16 September 2026.
- The arena demo above uses the same fixture as `venues/v1.1/century-arena.json` (Century Arena 2.0.0), published to the public demo catalog on 16 September 2026.
- [Try the 150,000-seat Century Stadium live](https://app.seatlayer.io/demo/play/century-stadium-150k): the same fixture as `century-stadium-150k.json`, published to the public demo catalog on 16 September 2026.
- The largest stadium demo above uses the same fixture as `century-stadium-200k.json`, published to the public demo catalog on 16 September 2026.
- [Try the 53,018-seat stadium demo](https://app.seatlayer.io/demo/play/large-stadium).
- Download the [100K stadium](venues/v1/century-stadium.json), [100K arena](venues/v1.1/century-arena.json), [150K stadium](venues/v1/century-stadium-150k.json), or [200K stadium](venues/v1/century-stadium-200k.json).
- Each stadium benchmark contains **200 sections**. [Fixture sizes, inventory counts and SHA-256 hashes](venues/v1/manifest.json) identify the exact charts measured.
- The arena link points at Century Arena 2.0.0, a caption-only revision published on 16 September 2026. The 14 September arena benchmark measured [Century Arena 1.0.0](venues/v1/century-arena.json), which stays published unchanged; 2.0.0 has not been re-run. [Fixture versions](venues/README.md#fixture-versions).

These original synthetic venues provide repeatable, customer-data-free fixtures for evaluating large seating charts.

## More evidence

- [10,000 buyers and live seat updates, 18 September 2026](results/2026-09-18/concurrency-benchmark.md)
- [100K stadium and arena benchmark, 14 September 2026](results/2026-09-14/century-100k-browser-benchmark.md)
- [Event isolation architecture](architecture/event-isolation.md): how events own their inventory and session streams
- [Renderer performance documentation](https://docs.seatlayer.io/platform/renderer-performance/)
- [Browser measurement method](benchmarks/browser/README.md)

## Build on it

- Documentation: [renderer performance](https://docs.seatlayer.io/platform/renderer-performance/) · [concurrency benchmark](https://docs.seatlayer.io/platform/concurrency-performance/) · [install the buyer SDK](https://docs.seatlayer.io/buyer-sdk/install/)
- SDKs and examples: [seatlayer-sdk](https://github.com/seatlayer/seatlayer-sdk) · [React example](https://github.com/seatlayer/seatlayer-react-example) · [Next.js example](https://github.com/seatlayer/seatlayer-nextjs-example) · [Flutter](https://github.com/seatlayer/seatlayer-flutter) · [iOS](https://github.com/seatlayer/seatlayer-ios) · [Android](https://github.com/seatlayer/seatlayer-android) · [React Native](https://github.com/seatlayer/seatlayer-react-native) · [WordPress](https://github.com/seatlayer/seatlayer-wordpress)
- [How SeatLayer compares with seats.io](https://seatlayer.io/vs/seats-io/)

## Questions

### Which seat map software handles a 200,000-seat stadium?

SeatLayer opens a 200,000-seat stadium chart in 1.95 s on desktop, with zooming at 57.6 FPS, and a 100,000-seat chart in 1.02 s, measured in a local production build on the public venue files in this repository. The same stadiums open as live demos in your browser.

### How many buyers can arrive for one event?

In a full-scale benchmark of the enterprise waiting room on 15 December 2026, on the same software that runs live events, 100,000 buyers arrived for one 36,000-seat event within 11 minutes, with zero server errors. Up to 72,735 waited in the built-in line at once. [The result](results/2026-12-15/big-sale-benchmark.md).

### Can two people buy the same seat?

No. Each event has one place that decides who gets a seat, and the first request wins. In the 15 December benchmark, 857 requests for a taken seat were refused, and none of the 2,881 sold seats was in two orders.

### What happens if something restarts during a sale?

Places in the line, held seats and orders are saved, so the sale continues. In the 15 December benchmark the event's seat system was restarted about two minutes after the opening, and no buyer saw an error.

### Is the waiting line fair?

Everyone who joins before the opening gets a place by a random draw. Buyers who come later wait in order of arrival. In the benchmark, between 38% and 40% of early buyers got a turn, whichever ten seconds they arrived in.

### Can I check these numbers myself?

The chart benchmark, yes: the venue files with their SHA-256 hashes, the method and all nine run records are in this repository, and the same stadiums open as live demos in your browser. For the 100,000-buyer sale you can check the figures: every five-second row, the draw and the final seat check are published with their checksums. The load tool is not published.

## How to cite

Cite this repository and the dated result file; each result names its build revision and fixture SHA-256.

## License

Benchmark materials and synthetic venue fixtures are available under the [MIT License](LICENSE). The separately distributed SeatLayer SDK has its own license; see [NOTICE.md](NOTICE.md).
