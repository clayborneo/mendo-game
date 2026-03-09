# Tennessee Energy Grid Challenge - Project Roadmap

## Project Info
- **Live site:** https://clayborneo.github.io/mendo-game/
- **Repo:** https://github.com/clayborneo/mendo-game
- **File:** Single-page app in `index.html` (~1550 lines)
- **Origin:** APES class game designed by friend, original spec in `zTNmap.pptx`

---

## Completed Features

### Core Game
- [x] 20x8 grid map of Tennessee with 12 regions
- [x] 8 energy sources: Coal, Oil, Gas, Nuclear, Wind, Solar, Hydro, Battery
- [x] Power line placement (cell-to-cell adjacency)
- [x] Region-level power model (plants auto-power their region, power lines bridge regions)
- [x] Intermittent backup rule (wind/solar need backup >= intermittent MW)
- [x] River constraint for hydro, city no-build zones
- [x] 30-year cost calculation (capital + operating)
- [x] Emissions tracking (CO2, SO2, NOx)
- [x] Undo system, keyboard shortcuts

### Added Features
- [x] Carbon Tax Slider ($0-$200/ton CO2, dynamically affects costs + leaderboard)
- [x] Event Cards (12 events: droughts, price spikes, regulations, tech breakthroughs)
- [x] Battery Storage (100 MW backup, zero emissions)
- [x] Save/Load + Class Leaderboard (localStorage, Pareto-optimal highlighting)
- [x] Power line visual indicator (dot on cells with power lines)
- [x] Rulebook modal with full game documentation
- [x] Solution validation checker

### Rule Changes
- [x] Region-level demand (not per-cell)
- [x] Plants auto-power their region
- [x] Power lines only needed between regions, not within
- [x] Not every region needs its own plant

---

## Known Balance Issue (Priority)

**Renewables are too dominant.** Wind+Hydro combo at ~$5.1M/MW is roughly half the cost of coal ($10.8M/MW). The cheapest solution (~$47.8B) is also zero-emission, which eliminates the core educational trade-off (cost vs. environment).

### Recommended Price Rebalancing
| Source | Current $/MW (30yr) | Suggested | Why |
|--------|---------------------|-----------|-----|
| Coal | $10.8M | ~$5M | Should be the cheap-but-dirty temptation |
| Gas | $13M | ~$7M | Moderate middle ground |
| Oil | $20.4M | Remove or give unique niche | Currently useless |
| Nuclear | $20.6M | ~$10M | Expensive-but-clean baseload |
| Wind | $4.2M | ~$4.5M | Slight increase |
| Solar | $5.5M | ~$5M | Bring closer to wind |
| Hydro | $6M | ~$7M | Reduce backup advantage |
| Battery | $7.4M | ~$9M | Make backup costlier |

**Target balance:** Fossil cheapest per MW, renewables 15-30% more expensive, creating real strategic tension.

---

## Improvement Ideas (Prioritized)

### High Priority - Gameplay & Education
- [ ] **Rebalance energy costs** so fossil fuels are genuinely cheaper, creating authentic cost-vs-environment trade-off
- [ ] **Battery rework** - batteries should provide backup only, not generate (more realistic)
- [ ] **Reduce hydro availability** - 22 river cells is too many; 8-10 would create scarcity
- [ ] **Region labels on map** - show region names directly on cells so students don't have to hover
- [ ] **Region border visualization** - clearer visual distinction where regions meet

### Medium Priority - Features
- [ ] **Capacity factors** - wind/solar produce rated output only 30-40% of the time (more realistic)
- [ ] **Regional resource constraints** - wind only in certain regions, solar bonus in west TN, etc.
- [ ] **Demand growth phase** - after initial build, demand grows 20%, testing flexibility
- [ ] **Comparison mode** - side-by-side comparison of two saved solutions
- [ ] **Tutorial/guided first play** - step-by-step walkthrough for new students
- [ ] **Timer/turn-based mode** - for classroom competition

### Lower Priority - Polish
- [ ] **Mobile/tablet support** - current 3-column layout doesn't work on small screens
- [ ] **Color-blind accessibility** - ensure region colors are distinguishable
- [ ] **Power flow visualization** - show MW flowing through power line connections
- [ ] **Network summary on hover** - show connected regions and total network stats
- [ ] **Export/share** - generate shareable link or image of solution
- [ ] **Sound effects** - optional placement/event sounds

---

## Technical Notes
- Single HTML file, no build step, no dependencies
- CSS Grid for map layout, SVG overlay for power lines
- Union-find algorithm for region-level network analysis
- Event modifier system: `getEffective*()` functions layer on base values
- Leaderboard stores base scores in localStorage, recalculates with current carbon tax
- GitHub Pages deploys from `master` branch automatically
