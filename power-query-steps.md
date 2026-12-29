# Power Query steps

Data preparation for the Higher Education Admissions & Recruitment Analytics project. All data is synthetic sample data.

## Source files

Dimension tables come from CSV files: Agents, Countries, Programs and Students. The fact table holds one row per application.

## Steps

1. **Point the source files to the right path** for Countries, Agents and Students (Transform data, then Source).
   - Check: Countries contains C000 = Singapore. Agents contains AG000 to AG012 and AG999 = Direct (No Agent). Students has 1,567 rows.
2. **Fact table: replace blank AgentID with AG999.** Applications without an agent are direct applications.
   - Check: no nulls remain in AgentID.
3. **Fact table: rename `Year ` (with a trailing space) to `Intake Year`.** This is the year the student plans to start.
4. **Fact table: convert ApplicationDate to a single Date type.** The raw file mixed two formats (m/d/yyyy and dd-mm-yy), so the dates were split by format, converted with the matching locale, and combined.
   - Check: no null or error dates, a sensible minimum and maximum, and a spot-check of five rows.
5. **Fact table: clean Status** so it has exactly four values: Applied, Offered, Accepted and Enrolled.
6. **Fact table: one row per application.** Remove duplicates on ApplicationID.
   - Check: 3,500 rows and 3,500 distinct IDs.
7. **Set data types.** Keep ID columns as Text.
8. **Close and Apply.**

## Model steps after Power Query

- Removed the ApplicationProgram_bridge table, because each application has one program.
- Created `DimDate` from the minimum to the maximum ApplicationDate, with Year, Month Number, Month Name and Year-Month. It is marked as the date table, and Month Name is sorted by Month Number.
- Created five one-to-many relationships, single direction, from dimension to fact: Countries[CountryID], Agents[AgentID], Programs[ProgramID], Students[StudentID] and DimDate[Date].
- Hid ID and foreign key columns, and personal-looking columns such as email and date of birth.
