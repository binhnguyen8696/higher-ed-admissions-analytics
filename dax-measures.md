# DAX measures

Measures for the Higher Education Admissions & Recruitment Analytics project. All data is synthetic sample data. Measures live in a table called `Measures_tbl`. The fact table is `applications_fact`.

## Core measures (Dashboards 1 and 2)

```dax
Total Applications = DISTINCTCOUNT( applications_fact[ApplicationID] )
```
Counts each application once. One row in the fact table is one application.

### Reached (cumulative)

How many applications got at least this far.

```dax
Reached Offered =
CALCULATE( [Total Applications], applications_fact[Status] IN { "Offered", "Accepted", "Enrolled" } )

Reached Accepted =
CALCULATE( [Total Applications], applications_fact[Status] IN { "Accepted", "Enrolled" } )

Reached Enrolled =
CALCULATE( [Total Applications], applications_fact[Status] = "Enrolled" )
```

### Currently (snapshot)

How many applications are at this status right now.

```dax
Currently Applied  = CALCULATE( [Total Applications], applications_fact[Status] = "Applied" )
Currently Offered  = CALCULATE( [Total Applications], applications_fact[Status] = "Offered" )
Currently Accepted = CALCULATE( [Total Applications], applications_fact[Status] = "Accepted" )
Currently Enrolled = CALCULATE( [Total Applications], applications_fact[Status] = "Enrolled" )
```

### Conversion rates

```dax
Offer Rate         = DIVIDE( [Reached Offered],  [Total Applications] )
Acceptance Rate    = DIVIDE( [Reached Accepted], [Reached Offered] )
Enrolment Rate     = DIVIDE( [Reached Enrolled], [Reached Accepted] )
Overall Conversion = DIVIDE( [Reached Enrolled], [Total Applications] )
```

`DIVIDE` returns blank instead of an error when the denominator is zero.

## Agent performance (Dashboard 3)

Applications without an agent carry the ID AG999, named "Direct (No Agent)".

```dax
Agent Applications =
CALCULATE( [Total Applications], Agents[AgentName] <> "Direct (No Agent)" )

Direct Applications =
CALCULATE( [Total Applications], Agents[AgentName] = "Direct (No Agent)" )

Agent Conversion =
DIVIDE(
    CALCULATE( [Reached Enrolled], Agents[AgentName] <> "Direct (No Agent)" ),
    [Agent Applications]
)

Direct Conversion =
DIVIDE(
    CALCULATE( [Reached Enrolled], Agents[AgentName] = "Direct (No Agent)" ),
    [Direct Applications]
)

Top 3 Agents Share =
VAR T = ADDCOLUMNS(
    FILTER( VALUES( Agents[AgentName] ), Agents[AgentName] <> "Direct (No Agent)" ),
    "@Apps", [Total Applications]
)
VAR Top3 = TOPN( 3, T, [@Apps], DESC )
RETURN DIVIDE( SUMX( Top3, [@Apps] ), [Agent Applications] )
```

Agent conversion is a pooled rate (total enrolled divided by total applications), not an average of each agent's rate. This stops a small agent with a high rate from counting as much as a large one.
