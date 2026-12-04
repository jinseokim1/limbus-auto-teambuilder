# limbus-auto-teambuilder
One-click roster optimizer and auto-teambuilder for Limbus Company. Input the Identities and E.G.O.s you own to generate optimal frontline and bench comps.
An automated, roster-constrained team generator for **Limbus Company**. Instead of manually cross-referencing Sin affinities and Support Passives across 100+ Identities, this solver models team composition as a Mixed-Integer Linear Program (MILP) to find optimal frontline and bench lineups in milliseconds.
## Core Features
* **Roster-Aware Optimization:** Generates teams strictly from the Identities and E.G.O.s you own, weighted by Uptie/Threadspin tier.
* **Status & Sin Fuel Balancing:** Maximizes target status potency/count (Bleed, Rupture, Sinking, etc.) while guaranteeing enough Sin generation to fuel E.G.O.s and bench passives.
* **12-Sinner Constraint Engine:** Enforces the 1-Identity-per-Sinner rule across 6 active combat slots and 6 support bench slots.
* **Automated Patch Sync:** Weekly GitHub Actions pipeline to ingest and normalize new Identity and E.G.O. data.
