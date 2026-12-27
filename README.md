# Awesome-Global-Equity-Cap-Table-Management

## Top Global Equity & Cap Table Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Cap Table Modeling, ESOP/RSU Vesting Administration, 409A Valuations, Dilution Forecasting & Open Cap Format (OCF)*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Equity & Cap Table Management**. These tools maintain single-source-of-truth capitalization tables, automate employee stock option (ISO/NSO/EMI/ESOP) and RSU vesting schedules, generate SAFE and priced-round dilution waterfalls, streamline 409A/IFRS 2 valuations, and ensure cross-border equity tax compliance.



**Examples** include Deel Equity Management, Carta, Pulley, Eqvista, Cake Equity, Shareworks, Vestd, Ledgy, Captable.io, and Rippling (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted cap table platforms, Open Cap Table Format (OCF) schemas/CLIs, waterfall dilution calculators, and on-chain/off-chain equity registries — ideal for startup founders, CFOs, legal counsel, and developers building transparent, vendor-lock-in-free equity infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Paid Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Morgan Stanley at Work (Shareworks)](https://morganstanley.com)** | Enterprise equity compensation and global stock plan administration platform serving late-stage private and public corporations across 150+ countries. | Enterprise custom quote (modular SaaS, typically $10,000+/yr) | No free tier or free trial (free mobile app only for employees of paying clients) | ~$263.6B market cap (NYSE: MS); $70.65B net revenue (2025) |
| **[Deel Equity Management](https://deel.com)** | Global equity and token management hub enabling companies to issue, track, and report compliant stock options and grants across 90+ countries directly alongside payroll and HR. | Core equity sync $0 with Deel HR; Deel Compensation from $15/user/mo; Payroll from $24–$29/employee/mo; EOR from $599/employee/mo | Deel HR free forever up to 200 employees; no self-service free trial for paid modules (demo only) | $17.3B valuation (Series E); $1B+ ARR (~$1.4B–$1.5B annualized) |
| **[Rippling Equity Management](https://rippling.com)** | HRIS-integrated equity administration module automating option grant approvals, board consents, vesting tracking, and global tax withholding upon employee lifecycle events. | Starts at $8/employee/mo + monthly base platform fee (requires separate equity platform like Carta) | No free tier or free trial (sales-led demo only) | $16.8B valuation (Series G); $1B+ ARR |
| **[Carta](https://carta.com)** | End-to-end equity management platform offering digital cap tables, 409A valuations, employee equity portals, tender offer execution, and investor reporting from seed to IPO. | Paid plans (Build/Grow/Scale) start around $3,000/yr (median ~$14,000–$15,000/yr) | Launch plan free forever up to 25 stakeholders and <$1M raised (excludes 409A valuations) | $7.4B peak valuation (~$5.8B implied at 9.2x); ~$633M ARR (2026 est.) |
| **[Pulley](https://pulley.com)** *(sunset)* | Founder-focused cap table and equity management software specializing in rapid onboarding, SAFEs/convertible note modeling, 409A valuations, and waterfall simulations. | Starter plan was $100–$120/mo (~$1,200/yr) for up to 25 stakeholders; Growth plan ~$3,500/yr | No free forever tier; 14-day free trial (platform sunset, migrating to Carta) | ~$114M total funding raised (Series B) |
| **[Ledgy](https://ledgy.com/)** | European-leading equity and executive compensation platform supporting multi-jurisdiction share plans across 47+ countries, IFRS 2 reporting, and interactive round modeling. | Growth plan starts at €3/stakeholder/mo; Scale/Enterprise from €300/mo | Launch plan free forever up to 25 stakeholders, 5 equity plan grants, 1 scenario, and 50MB storage | $97M–$120M valuation (Series B, $33.5M–$34M raised); ~$5M–$10M ARR |
| **[Cake Equity](https://cakeequity.com)** | Startup equity and cap table platform built for international teams with automated ESOP/option pool management, SAFE note execution, investor data rooms, and employee equity apps. | Build plan starts at $1,000/yr (~$83.33/mo) for up to 25 stakeholders; Team plan $2,750/yr | Free forever up to 5 stakeholders (read-only import above 5 stakeholders) | ~$37M+ estimated valuation; ~$3.4M+ ARR |
| **[Vestd](https://vestd.com)** | UK and European share scheme and equity management platform automating Companies House filings, EMI/CSOP option schemes, board resolutions, and dynamic cap tables. | Essentials/Lite starts at £25/mo; Starter/Self-Serve from £220/mo (up to 5 recipients); Guided from £420/mo | Free forever plan for basic digital cap table, Companies House sync, and round modeling (no time-limited trial) | ~$5.17M total funding raised; ~$9.4M ARR |
| **[Eqvista](https://eqvista.com/)** | Comprehensive equity management and valuation platform providing cap table tracking, NACVA-certified 409A valuations, Waterfall/Round modeling, and electronic share issuance. | Premium Cap Table at $2/stakeholder/mo; 409A + Cap Table bundles start at $990/yr (pre-revenue) | Free forever up to 20 stakeholders and fewer than 3 users | ~$5M total funding raised (Series A) |
| **[Captable.io (LTSE Equity)](https://captable.io)** *(sunset)* | Accessible cap table and equity modeling platform enabling early-stage founders to track shareholders, model dilution scenarios, and manage option grants cleanly. | Fundamentals plan was $60/mo; Boost plan from $330/mo | Basic plan was free forever up to 10 stakeholders and <$1M raised (platform shut down) | Subsidiary of LTSE (Long-Term Stock Exchange) |



## Open-Source GitHub Projects



- **[Open Cap Table Coalition (`Open-Cap-Format-OCF`)](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF)**  

  Industry-standard open-source JSON Schema, TypeScript types, and CLI toolkit (`@open-captable/cli`) defining portable, vendor-neutral capitalization table data structures.



- **[OpenCap Stack (`Open-Cap-Stack/opencap`)](https://github.com/Open-Cap-Stack/opencap)**  

  Full-featured open-source cap table and equity management platform aligned with OCF schemas, supporting share classes, SAFE notes, vesting schedules, 409A tracking, and data rooms.



- **[Captable (`captableinc/captable`)](https://github.com/captableinc/captable)**  

  Self-hosted open-source cap table alternative built with TypeScript, PostgreSQL, and MinIO for managing stakeholders, equity grants, vesting, and investor access.



- **[Capy (`zain/capy`)](https://github.com/zain/capy)**  

  Clean, open-source cap table management web application featuring Pulley Excel import, pre/post-money SAFE round modeling, vesting schedules, and CSV/Excel exports.



- **[CapTablex (`captablex/captablex`)](https://github.com/captablex/captablex)**  

  Real-time, OCF 1.0.0-compliant capitalization table manager built with Elixir/Phoenix LiveView featuring a built-in liquidation preference waterfall calculator.



- **[Open Cap eXcel (`Open-Cap-Table-Coalition/ocx`)](https://github.com)**  

  Official open-source utility converting machine-readable Open Cap Format (OCF) packages into standardized, human-readable Excel cap table workbooks.



- **[OCF-Tools (`Open-Cap-Table-Coalition/OCF-Tools`)](https://github.com)**  

  Open-source TypeScript rules engine for cap table security sequencing, event validation, and ownership aggregation across OCF objects.



- **[Open Cap Table Protocol (`Open-Captable-Protocol/ocp`)](https://github.com/Open-Captable-Protocol/ocp)**  

  Open-source Solidity smart contract suite implementing the Open Cap Format (OCF) standard for programmable on-chain equity, warrants, and stock plans across EVM networks.



- **[Transfer Agent Protocol (`transfer-agent-protocol/tap-cap-table`)](https://github.com/transfer-agent-protocol/tap-cap-table)**  

  Hybrid on-chain/off-chain cap table platform combining Solidity contracts with a Node.js API server implementing OCF standards for compliant equity ledgers.



- **[NanoCapTable (`PubInv/nano-cap-table`)](https://github.com/PubInv/nano-cap-table)**  

  Lightweight, browser-based open-source equity tracking tool designed for early-stage projects and cooperatives to track contributor share splits prior to formal incorporation.



- **[The Open Guide to Equity Compensation (`jlevy/og-equity-compensation`)](https://github.com)**  

  Community-maintained open-source handbook and financial modeling reference covering ISOs, NSOs, RSUs, 83(b) elections, AMT tax calculations, and dilution math.



- **[Documenso](https://github.com)**  

  Leading open-source DocuSign alternative for executing board resolutions, founder stock purchase agreements (RSPAs), SAFE notes, and employee option grant notices.



- **[DocuSeal](https://github.com)**  

  Self-hosted open-source document signing and fillable form platform ideal for collecting 83(b) election acknowledgments, accredited investor questionnaires, and grant acceptances.



- **[Docassemble](https://github.com)**  

  Open-source guided legal interview engine capable of generating customized equity incentive plans, option grant agreements, and board consent packages.



- **[Y Combinator / Series Seed / NVCA Open Legal Templates](https://github.com)**  

  Open-source repositories of standardized venture financing documents, post-money SAFEs, and corporate equity charter templates.



- **[ERPNext (Frappe Share Management)](https://github.com)**  

  Open-source ERP featuring a native Shareholder and Share Transfer module tracking share classes, folio numbers, dividend distributions, and ledger entries.



- **[Paperless-ngx](https://github.com)**  

  Self-hosted open-source document management system with OCR for organizing signed stock certificates, 409A valuation reports, and board minutes.



- **[NocoDB / Baserow](https://github.com)**  

  Open-source relational spreadsheet databases widely used by founders and legal ops teams to build customizable vesting trackers and SAFE conversion tables.



### Additional Strong Open-Source Options



- **[Tevatron (`Open-Cap-Table-Coalition/Tevatron`)](https://github.com/Open-Cap-Table-Coalition)** for open-source tooling converting Carta OpenAPI schemas into portable OCF data formats.

- **[Startup Dilution & Waterfall Simulators](https://github.com)** in Python and TypeScript for modeling participating preferred stock, anti-dilution ratchets, and exit payouts.

- **[ASC 718 / IFRS 2 Stock-Based Compensation Calculators](https://github.com)** using Black-Scholes-Merton and lattice models in Python/R for financial statement expense recognition.

- **[Decidim / Loomio](https://github.com)** for open-source shareholder governance, proxy voting, and board resolution approvals.

- Many community **83(b) Election Generators**, **EMI/ESOP Vesting Schedule Parsers**, and **Google Sheets / Excel OCF Validators** for startup finance teams.



**Frameworks for building custom systems**: Combine **OpenCap Stack** or **CapTablex** (core OCF-compliant cap table & waterfall engine) with **Open-Cap-Format-OCF CLI** (portable JSON backup & validation), **Documenso** (option grant & SAFE e-signatures), and **Paperless-ngx** (409A & signed certificate vault) for a complete, sovereign equity management platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.
