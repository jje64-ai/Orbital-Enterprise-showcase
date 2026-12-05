# Orbital Enterprise

Orbital Enterprise is a turn-based space-station business simulation. You run a company in orbit: commission a station, book launches, take client contracts, and keep the books, the crew, and life support in order. Its north star is EA's Earth Orbit Stations — not as a remake, but as the scope to improve on and broaden, without drifting far from that core idea.

Joe Eichelberger ([GitHub](https://github.com/jje64-ai), X [@ProfessorHubris](https://x.com/ProfessorHubris)) designs the game and teaches in the aviation program at the Community College of Baltimore County.

## Screenshots

These captures are from the **0.4.7-preview.9** development interface. They show the current working UI, not finished presentation art. The final art pass has not been done, and a fair amount of visual polish is still to come.

![Title screen](images/title-screen.png)

*Title screen, with the development playtest chrome still visible.*

![Station construction](images/station-construction.png)

*Operations construction: placing modules in the 3D station view. This is the current development look, before the final art pass.*

![Executive Finance](images/fiscal-summary.png)

*Executive Finance, with quarterly actuals, the current plan, and forecasts based only on what has already been disclosed.*

![ICX, the Space Industries Index Exchange](images/icx-exchange.png)

*ICX, the Space Industries Index Exchange: six sector indexes. Quotes are the public figures for the current quarter; orders settle the next quarter at the locked quote.*

![PULSE, the Planetary Unified Listing & Securities Exchange](images/pulse-exchange.png)

*PULSE, the Planetary Unified Listing & Securities Exchange: shares in fictional listed companies, including dividends and related corporate actions.*

![Transport offers](images/transport-offers.png)

*Logistics: comparing quoted launch offers for a shipment in the current build.*

## What's in the game

The heart of the game is a deep, turn-based economy, played in quarters.

- Company finance tracks Operating Funds and Savings, corporate lending at EOS Bank, insurance, and claims, including a path through financial distress.
- Two markets sit alongside the bank. **ICX**, the Space Industries Index Exchange, trades six industry sector indexes (Energy, Science, Manufacturing, Medicine/Pharma, Agriculture, and Mining). **PULSE**, the Planetary Unified Listing & Securities Exchange, lists shares in twelve fictional companies, with dividends, splits, and tenders.
- The economic path for a run is planned in advance and deliberately hidden from the player. Sector indexes, share prices, news, dividends, and related events follow a deterministic course that is revealed one quarter at a time, so the economy stays coherent from quarter to quarter instead of being rerolled at random, and the player's decisions can still influence it. Finance forecasts work only from what has already been revealed. Exchange orders settle the next quarter at the quote locked when you place them.
- You also build and run a station in a 3D view, with live Life, Welfare, Power, Heat, and efficiency readouts; sign fixed-term client work at the Contract Desk; book quoted delivery on a finite eight-provider launch market; and manage research, personnel, and crew.
- Executive, Corporate, and Operations modes organize that work. A canonical set of in-game organizations — regulators, industry bodies, and EOS Bank among them — is in place to generate news, events, and some of the surrounding environment.

The current build uses test scenarios to exercise those systems. The final campaign design is still to come.

## Current status

Development is in the open 0.4.7 UI and UX pass. The current source build is **0.4.7-preview.9**. This is still a prototype, and 0.4.x is not closed. As the screenshots show, the interface is the development UI; finished art and visual polish remain ahead.

## Design philosophy

The aim is to deliver a finished game, not a public work-in-progress:

> We write finished games. Not almost-finished games, not early access games, not open beta games. Finished. Out the door. Done.

There will be no open beta or early access release, and no ongoing subscription or microtransactions:

> No subscriptions, micro-transactions, or in-game purchases. When a game is released, it's released. You buy it, it's yours. Nothing more to buy.

## How it's built with Grok

Joe directs the design and reviews every change. The code is written with Grok — specifically Bob, a Grok Bot titled Chief of Software Development — and reaches the private repository through pull requests that Joe reviews and squash-merges. Lily, another Grok collaborator, helps with design and narrative.

Orbital Enterprise development moved from Codex to Grok because Grok offered a better experience.

## Tech

Godot 4.6.3 and GDScript. The project runs locally, with no online dependency for play.

## Source

The game source stays in a private repository. This showcase is a public description and screenshots only. It does not include source code.
