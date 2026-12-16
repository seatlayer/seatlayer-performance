# How a very big sale works

> **Enterprise** feature for exceptional demand, such as a stadium concert or a final. Everyday events don't need it. [Contact us](https://seatlayer.io/contact/)

When far more people arrive than there are seats, three things must hold: the line is fair, every seat goes to one person, and the sale keeps going when something restarts. This page shows how SeatLayer does that, step by step, with the result of the [15 December 2026 benchmark](../results/2026-12-15/big-sale-benchmark.md) beside each step.

```mermaid
flowchart TB
  A["Come early:<br>random draw for a place"] --> E["The waiting line"]
  C["Come after the opening:<br>place in order of arrival"] --> E
  E -->|as fast as the seats allow| F["Your turn:<br>choose on the map"]
  F --> G{"Is the seat free?"}
  G -->|already taken| F
  G -->|free| H["Seat held while you pay"]
  H -->|paid| I["Ticket"]
  H -->|time is up| J["Seat back on sale"]
```

| Step | What happens | What the benchmark showed |
| --- | --- | --- |
| **1. The line opens before the sale** | People who come early get a place by a random draw. Refreshing faster gives no advantage. | 70,183 joined early. Between 38% and 40% got a turn, whichever ten seconds they arrived in. |
| **2. Later buyers queue in order of arrival** | After the opening, each new buyer goes behind the people already waiting. | 72,735 buyers waited at once. |
| **3. People go in at a pace the seats can take** | The line counts seat requests every second. It lets fewer people in as the requests near what the event can take, and nobody in while the event is busy. Each person gets a timed turn. | 95% of seat requests took 0.6 s or less in 116 of 128 five-second periods. |
| **4. Everyone sees the map, every click is checked** | People who are looking read a shared copy of the map, a few seconds old. Choosing a seat always asks the event itself. | 816,846 reads. All but 904 were answered from the shared copy. |
| **5. One event, one decision for each seat** | Each event has one place that decides who gets a seat. The first request wins and the next one is refused. | 857 requests for a taken seat were refused. No seat was sold twice. |
| **6. Unpaid seats go back on sale** | A held seat stays with the buyer while they pay, 15 minutes by default. Then it is free again. | 33,119 free and 2,881 sold: all 36,000 accounted for. |
| **7. A restart does not lose anyone** | Places in the line, held seats and orders are saved, so the sale continues where it was. | Restarted on purpose about two minutes after the opening. No buyer saw an error. |

## Where the waiting line sits

In a ticketing platform, buyers wait on the platform's own page. SeatLayer runs the line and the seats. The platform keeps its checkout and its payments.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/waiting-line-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/waiting-line-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/waiting-line-dark.svg">
  <img alt="Your page, SeatLayer and your server, with the seven steps of a big on-sale between them" src="images/waiting-line-light.svg">
</picture>

1. Your server sets when sales open and switches on the line for that event. You can also do it in the dashboard.
2. The seat picker joins the line on its own and shows how many people are ahead.
3. The buyer's turn comes. Buyers can't hold a seat without a turn.
4. The buyer holds seats.
5. Your page gets the hold ID and opens your checkout.
6. The buyer pays with your own payment provider.
7. Your server books the hold with the hold ID and your secret key.

[How a big on-sale works](https://docs.seatlayer.io/platform/big-on-sale-architecture/) explains each part, and what the line does not do. [Guide for developers](https://docs.seatlayer.io/buyer-sdk/big-on-sales/) has the requests.

## What this means for a sale

- **A turn comes first.** Buyers can't hold a seat without a turn from the line. A request without one is refused.
- **Each event stands alone.** It [keeps its own seats and makes its own decisions](event-isolation.md).
- **It works in both ways of selling:** on your own site with the JavaScript SDK 1.7 or later, and in SeatLayer's own checkout.

The waiting line works on single events, for enterprise customers. [Virtual waiting room](https://seatlayer.io/virtual-waiting-room/) shows it in pictures. [Contact us](https://seatlayer.io/contact/)
