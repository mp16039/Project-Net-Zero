# Project Net Zero

A turn-based strategy game about decarbonising a New Zealand town. You choose one of four regions and play as its mayor from 2026 to 2050. The aim is to cut emissions without causing blackouts, hurting the local economy or losing an election.

![Gameplay](screenshots/gameplay.png)

## Why I made it

Public discussion of the energy transition often treats it as a simple choice between fossil fuels and renewables. In practice a council has to keep the existing system running while new capacity is researched, funded, built and connected. This game is my attempt to model that balance. Coal and gas stay online until something firm can replace them. Research has to happen before some technologies become affordable. A "do nothing" version of the town runs alongside your own so you can see what each decision changed.

## How to play

Open `index.html` in any modern browser. There is nothing to install and the game runs offline apart from two web fonts.

Each turn is one year. You can approve up to three projects or policies per year from the tabs along the bottom of the map. Selecting a tab highlights the sites where those projects can go. Clicking a pin shows the options for that site, including cost, build time and what it does to emissions, firm capacity and approval.

The council agenda on the right lists incidents that need a decision, such as a heatwave, a gas supply warning or a request from a local business. Advisors comment on the current state of the town and point to the sites they think matter most.

At the end of each year a review shows what happened. Every number in the top bar and in the reports can be hovered to see how it was calculated.

![Hover breakdown](screenshots/hover-breakdown.png)

Elections are held every three years from 2028. If approval falls below 40% at an election you are voted out and the game ends early.

## Regions

Each region has its own fictional town built from real New Zealand figures. They differ in resources, demand and policy options.

| Region and town | Main challenge | Options only found here |
| --- | --- | --- |
| All-rounder, Kaharoa | A mix of industry, farms and housing with access to geothermal | None, this is the standard map |
| City, Port Kōtare | Large demand with very little local generation, so the grid link and network upgrades matter most | Community solar and time-of-use pricing |
| North Island rural, Tōtara Plains | Dairy processing and freight with good geothermal and solar | Farm solar, rail freight and geothermal process heat |
| South Island, Glenmorven | Cold winters, hydro lakes that can run low in dry years and no geothermal | Clean wood burner replacement and lake level rules |

![All-rounder](screenshots/region-all.png)
![City](screenshots/region-city.png)
![North Island rural](screenshots/region-rural.png)
![South Island](screenshots/region-south.png)

## What the model includes

The game uses a simple yearly model rather than an hourly dispatch simulation.

Electricity is supplied in a fixed order. Renewables are used first, then imports over the national grid link, then biomass, gas and coal. Any shortfall is counted as unserved demand.

Firm capacity is tracked separately from energy. Wind and solar contribute only a small share of their rated output at peak, while batteries contribute less each time more are added. A dry-year check warns you if the town could not meet peak demand with low hydro and low wind.

Hydro lakes carry their storage from one year to the next, so two dry years in a row are much harder than one.

Electrifying transport, buildings and industry increases demand on the local network. If the network is congested, the extra load waits in a backlog until it is upgraded.

The economy, liveability and approval scores are each built from several parts that can all be inspected in the game.

![Site options](screenshots/site-options.png)
![Event report](screenshots/event-report.png)
![Reports](screenshots/reports.png)
![Year review](screenshots/year-review.png)

## Final analysis

At the end of the game you receive a score out of 100 across emissions, economy, liveability, reliability, elections and efficiency. The analysis also shows emissions by sector against the do nothing case and lists what the run teaches about the transition.

![Final analysis](screenshots/final-analysis.png)

## Testing and balance

I used scripted bots to play each region across many random seeds to look for strategies that worked in the game but would not work in reality. An early version could be won by building only wind and batteries. The model now limits wind sites, reduces the firm value of each extra battery, raises costs when power is being spilled and penalises holding large unspent budgets. After these changes a careful plan scored between about 70 and 94 in most seeds, while a wind and battery only plan scored between 30 and 60 and doing nothing scored between 15 and 42.

## Sources and simplifications

Figures used in the model come from public sources such as the Ministry of Business, Innovation and Employment, the Electricity Authority, Transpower, the Ministry for the Environment and regional councils. The Sources button in the top bar lists each figure with a link.

All four towns are fictional and the numbers are scaled to a town rather than the whole country. Costs, build times and approval effects are simplified so that the game can be played in about half an hour. The game is meant to show how the main trade-offs relate to each other and should not be read as a forecast.

## Built with

The game is one HTML file with plain JavaScript and an inline SVG map. It has no frameworks or build step. Testing used Node for the bot runs and Playwright for the screenshots.
