# Scope

This index lists **other people's** open-source work on the movement, storage and buying of physical goods. It is a lookup surface, not a project.

## In scope

- Logistics / supply-chain / WMS / TMS platforms and their modules
- Single-problem solvers: palletizing, container loading, picking routes, order batching, demand forecasting, network design
- Procurement and e-procurement software, tendering and sourcing tools
- Inventory and stock-control software general enough to be reused
- Libraries and datasets for supply-chain analytics
- Published standards, data models and ontologies (ISO 6346, IATA ONE Record) where the spec itself is the thing being looked up
- Coded lists, reference datasets and lookup APIs (container codes, container databases), including docs-only repos for an external API
- Curated lists maintained by others, kept as a feed of candidates for this index
- GitHub topic pages and other live discovery surfaces
- MCP servers that expose any of the above to an agent

## Out of scope

- **My own projects.** Everything in `~/repos/github/logistics-procurement/` — the Eurobox programme, `Wheres-My-Stuff-Deployment`, the storage-container calculators, the Yosibox catalogues. Those are the work; this is the reading list.
- **Israel-specific reference material.** Import and customs law, local supplier lists, the Arkalit bin standard — those belong in the Israel-facing repos (`Israel-Import-Customs-Research`, `Israel-Procurement-Morsels`) and in `Israel-Reference-Repos`.
- **Software supply chain.** `github.com/topics/supply-chain` mixes SBOM, dependency-provenance and package-signing repos into the physical-goods sense. Those go to the security group, not here. This is the single most common misfile.
- **Label printing.** Warehouse labelling overlaps, but printer drivers, bridges and label designers have their own index: [Label-Printing-Resources](https://github.com/danielrosehill/Label-Printing-Resources).
- **3D-printable storage models.** STL/GLB bin and tote models belong with the storage-box model repos.
- Commercial SaaS with no open-source component, unless it publishes an API worth documenting.

## Edge cases

- **Fleet and last-mile delivery.** In scope when framed as logistics operations (Fleetbase). A generic GPS-tracking or mapping library is not — it is infrastructure that happens to be used by logistics software.
- **ERP suites.** Listed only when the warehouse or procurement module is the reason to look at them, with the entry description saying so.
- **Tutorial repos.** Worked examples like `samirsaci/picking-route` are in scope — the method is the payload even though the code is demo-scale. Say so in the description so nobody mistakes it for a production library.
- **Docs-only repos.** In scope when the documented API or spec is the resource (`bic-org/Boxtech`, `IATA-Cargo/ONE-Record`). Say in the description that there is no code, so nobody clones it expecting a client library.
- **Abandoned projects.** Kept, with the staleness noted in the entry. The `Last commit` badge makes it visible anyway, and a dead-but-documented approach is still worth finding.
