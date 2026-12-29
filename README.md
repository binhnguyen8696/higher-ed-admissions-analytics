# Higher Education Admissions & Recruitment Analytics

Three Power BI dashboards that track international application demand, follow conversion from applied to enrolled, and classify agent performance into clear actions.

> **Sample data, not real student data.** All records are synthetic and were created for this portfolio project.

## Business questions

| Dashboard | Question it answers |
|---|---|
| 1. Application Demand | Where do applications come from, and how does demand change over time? |
| 2. Admissions Funnel | How many applications reach offer, acceptance and enrolment? |
| 3. Agent Performance | Which agents should we protect, scale up, fix first or review? |

## Dashboard 1: Application Demand

![Application Demand dashboard](images/dashboard-1-demand.png)

- Across the whole period (3,500 applications over 48 months) the average is 72.92 applications per month.
- India (434) and China (423) lead by country. Australia (323) is the only onshore country in the top 10.
- 90.8% of applications are offshore and 9.2% are onshore.
- The top programs are IT (333), Business (325) and Nursing (294).

## Dashboard 2: Admissions Funnel

![Admissions Funnel dashboard](images/dashboard-2-funnel.png)

All intakes: **3,500 applied → 2,414 offered → 1,523 accepted → 1,058 enrolled.**

| Step | Rate | Calculation |
|---|---|---|
| Offer rate | 69.0% | Offered ÷ Applied |
| Acceptance rate | 63.1% | Accepted ÷ Offered |
| Enrolment rate | 69.5% | Enrolled ÷ Accepted |
| Overall conversion | 30.2% | Enrolled ÷ Applied |

## Dashboard 3: Agent Performance

![Agent Performance dashboard](images/dashboard-3-agents.png)

- 2,145 applications came through agents and 836 came direct.
- Agent conversion is 36.8% and direct conversion is 32.1%.
- The top 3 agents account for 55.1% of agent applications (430 + 404 + 347 = 1,181). The average agent submits 165 applications.
- Each agent gets one action. Its volume is compared with the average agent volume (165), and its conversion with the overall agent conversion (36.8%): **Protect** (high volume, high conversion), **Scale Up** (low volume, high conversion), **Fix first** (high volume, low conversion) or **Review** (low on both).
- Example results: AG011 and AG008 are Scale Up, AG003 and AG002 are Protect, AG006 and AG007 are Fix first, and AG012 is Review.
- Selecting an agent does not cross-filter the other visuals (edit interactions set to None).
- The 2026 point in the agent-versus-direct trend covers only intake 2026 (452 applications, applied up to 3 Jul 2026), so it is a smaller sample.

## Data model

A star schema with one fact table and five dimension tables.

- **Fact:** `applications_fact`. One row is one application with its current status (3,500 rows).
- **Dimensions:** `Agents`, `Countries`, `Programs`, `Students` (1,567 students) and `DimDate`.
- **Agents:** 13 agents (AG000 to AG012) plus AG999, which stands for "Direct (No Agent)".
- **Relationships:** five one-to-many relationships, single direction, from each dimension to the fact table.

## Key definitions

- **Reached (cumulative):** how many applications got at least to a stage. For example, "Reached Offered" counts Offered, Accepted and Enrolled.
- **Currently (snapshot):** how many applications are at a stage right now.
- **Intake 2027 is excluded** from the rates on Dashboards 2 and 3, because those 519 applications are not yet enrollable. Agent (2,145) plus direct (836) is 2,981, which equals 3,500 minus 519.

## Repository contents

| File | What it holds |
|---|---|
| [`dax-measures.md`](dax-measures.md) | DAX measures with a short explanation of each |
| [`power-query-steps.md`](power-query-steps.md) | Data preparation steps and model setup |
| `powerbi/` | The Power BI file |
| `data/` | The synthetic CSV files |
| `images/` | Dashboard screenshots |

## Tools

Power BI, DAX, Power Query.

## Author

Binh Nguyen, Melbourne, Australia.
[Portfolio](https://binh-nguyen-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/binhnguyen686/)
