# Co-DKG Pilot Demonstrator

Co-DKG (Co-Creating Design Knowledge Graphs) is a project developing a method and toolkit that lets designers collectively map design knowledge as an interactive knowledge graph. The page presenats an interactive design knowledge graph built from the outputs of two co-design workshops. The pilot tested a method and toolkit for turning workshop activity into an interactive knowledge graph of sustainable design trade-offs for architecture. 

**See the pilot outcomes:** [Co-DKG Pilot Demonstrator](https://mahmud-tantoush.github.io/CoDkgPilot/)
**Use the toolkit for your own Co-DKG:** [mahmud-tantoush.github.io/CoDkgToolkit](https://mahmud-tantoush.github.io/CoDkgToolkit/)

## About the pilot

Across two workshops, approx. 15 master's architecture students and 15 guest practitioners from industry worked in six theme groups. The groups were based on the six themes of the RIBA Climate Framework:

- Human Factors
- Circular Economy
- Energy & Carbon
- Water
- Ecology & Biodiversity
- Connectivity & Transport

Participants named, described and sketched ideas on cards. Each card was one of these types: goal, design measure, barrier, enabler, typology, precedent or evidence. They then linked the cards, recording the direction, impact and reasoning of each link. Every card and link was transcribed from photographs of the participants' work, and each was given a translation confidence rating (high, medium or low).

**The data has not been validated.** It is a record of what the workshop groups produced, not a verified evidence base.

## Using the demonstrator

- **Layout:** choose from three layouts:
  - **Floating graph:** a free force-directed network.
  - **Layers by theme:** cards arranged in bands from top to bottom, one band per workshop theme.
  - **Layers by card type:** cards arranged in bands from top to bottom, one band per card type.
- **Ask the graph:** preset questions highlight parts of the network, for example:
  - trade-offs and conflicts
  - what the barriers block
  - what supports the goals
  - links between themes
  - evidence and precedents
- **Filters:** narrow the graph by theme, by link impact (positive, negative or not marked) and by minimum number of connections.
- **Details:** tap a card to see its description, sketch, theme, translation confidence and links. Tap a link to see its type, impact, the participants' reasoning and its translation confidence.
- **Link matrix:** the table below the graph counts how the cards currently shown link to each other, grouped by theme or by card type.

Line styles show translation confidence: solid for high, dashed for medium and dotted for low. Line colours show impact: green for positive, red for negative and grey for not marked. Cards with no links are not shown.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | The demonstrator. It is a single self-contained page, with the data and sketches embedded. |
| `README.md` | This file. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

The page loads one external library, [D3.js v7](https://d3js.org/), from cdnjs. It needs no build step or server.

## Credits

Co-DKG pilot, Manchester School of Architecture. Funded by a Manchester Metropolitan University Research Accelerator Grant. Published 14/12/2026 by Mahmud Tantoush, project lead.

For data access, questions and collaborations, email [Mahmud.tantoush@mmu.ac.uk](mailto:Mahmud.tantoush@mmu.ac.uk).

- Website: [mahmudtantoush.com](https://mahmudtantoush.com)
- [CPU]lab: *link to be added*
- Co-DKG toolkit: *link to be added*

## Copyright

© 2026 Co-DKG pilot, Manchester School of Architecture, Manchester Metropolitan University. All rights reserved.

The workshop content and participant sketches are shared for viewing only. Please contact the project lead before reusing the data.
