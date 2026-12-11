# Lane Studio guide

Lane Studio is a road and lane editor for OpenStreetMap, built on iD. It draws every road lane by lane at its real
width over the imagery, and you edit lanes where they are drawn. Everything else (saving, history, imagery, other
features) works as in iD.

> **Tag what is on the ground, not what makes the drawing look right** (wiki: [Tagging for the renderer](https://wiki.openstreetmap.org/wiki/Tagging_for_the_renderer)). Where the
> tags leave something out, Lane Studio's drawing is a guess. If the tags are right and the drawing is wrong,
> report it from the Report pane (`K`).

> **Made for UK roads.** Lane Studio has been built around UK roads: lane widths, signs and markings follow British
> practice; speed limits are in each country's unit (mph or km/h). Support for other countries will come later
> ([FAQ](FAQ)).

## Using Lane Studio

| Page | What it covers |
| --- | --- |
| [Getting started](Getting-Started) | Zoom levels, the top bar, the sidebar, the panes, settings, brand logos |
| [Lanes](Lanes) | Selecting and editing lanes, the lane tools, lane types, turn arrows, widths, labels |
| [Road fields](Road-Fields) | Number of lanes, centre line, speed limits, structure, active traffic management |
| [Access](Access) | Who may use a road: the Allowed Access field, and the roads coloured by it |
| [Roadside](Roadside) | Pavements, cycle lanes and tracks, hard shoulders, bus bays, the + menu |
| [Street parking](Street-Parking) | Parking per side, no-waiting lines, parking spaces and car parks |
| [Junctions](Junctions) | How junctions are drawn, roundabouts, look ahead |
| [Crossings and markings](Crossings-And-Markings) | Crossings, stop and give way, signals, traffic calming, road markings |
| [Areas and surfaces](Areas-And-Surfaces) | Surfaces, paths, mapped road areas, bridges and tunnels, roads being built, solar panels |
| [Signs](Signs) | Traffic signs, cameras, road numbers, speed roundels |
| [Railways](Railways) | Track, level crossings, platforms, signals |
| [Water](Water) | Rivers, streams, drains and ditches at their width, water areas, weirs, dams, lock gates |
| [Routing](Routing) | Where traffic in a lane can go, for each vehicle |
| [Connectivity](Connectivity) | How lanes connect through junctions, and `type=connectivity` relations |
| [Tools](Tools) | Speed Limit and the Map key |
| [Checks](Checks) | The Lane tags rule in the Issues pane |
| [Reporting](Reporting) | The Report pane: sending a drawing problem, and the reports already made |

Questions: [FAQ](FAQ). Which of the wiki's keys and tags Lane Studio draws: [Tag coverage](TAGS) (proposed ones: [Proposed tags](Tags-Proposed)). Developers: [Architecture](ARCHITECTURE), [Running locally](Running-Locally),
[Code map](Code-Map), [API](API), [Releasing](RELEASING), [Reports](Reports). What changed: [Changelog](CHANGELOG).

Not built yet: turbo roundabouts with one way per lane (drawn, not specially handled), `:conditional` lane tags
other than access and speed limits (kept and shown), translations of Lane Studio's own strings, and browser tests against the dev server.
