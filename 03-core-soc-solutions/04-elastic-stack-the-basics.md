# Elastic Stack: The Basics

- **Section:** 3. Core SOC Solutions
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/investigatingwithelk101?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 8 December 2026

## What I Learned

### 1. Introduction to Elastic Stack (ELK)

- Learned that Elastic Stack was originally developed to store, search, and visualize large amounts of data.
- Understood how organizations use Elastic Stack to monitor application performance and search large datasets.
- Learned that many SOC teams use ELK similarly to a SIEM solution because of its data searching and visualization capabilities.
- Understood that ELK is not a traditional SIEM but provides features useful for security monitoring, log analysis, and investigations.
- Learned that Elastic Stack is a collection of open-source components that work together to collect, process, store, search, and visualize data.

### 2. Core Components of Elastic Stack

Learned about the four major components of ELK and their responsibilities.

**A. Elasticsearch**

- A full-text search and analytics engine for JSON-formatted documents.
- Stores, searches, analyses, and correlates data.
- Supports a RESTful API for interacting with stored data.

**B. Logstash**

- A data processing engine that collects data from different sources.
- Filters and normalizes incoming logs before sending them to a destination.
- Understand the three sections of a Logstash configuration file:
  - **Input:** Defines the source from which data is collected.
  - **Filter:** Processes and normalizes incoming data.
  - **Output:** Defines where the processed data is sent, such as Elasticsearch, a file, or a listening port.
- Learned that Logstash supports different input, filter, and output plugins.

**C. Beats**

- Lightweight, host-based agents known as data shippers.
- Collect data from endpoints and transfer it to Elasticsearch.
- Each Beat is designed for a specific purpose.
- Examples:
  - **Winlogbeat:** Collects Windows event logs.
  - **Packetbeat:** Collects network traffic flows.

**D. Kibana**

- A web-based data visualization tool that works with Elasticsearch.
- Used to analyze, investigate, and visualize data.
- Allows users to create visualizations and dashboards for better visibility.

**ELK workflow:**

```text
Beats → Logstash → Elasticsearch → Kibana
```

- Beats collect data from endpoints.
- Logstash processes, parses, and normalizes the data.
- Elasticsearch stores and provides search and analytics capabilities.
- Kibana displays the data through visualizations and dashboards.

### 3. Kibana Discover Tab

Learned that the Discover tab is the main workspace SOC analysts use to explore, search, and investigate ingested logs.

Understood its important interface elements:

1. **Logs:** Each row represents an individual log containing event information, fields, and values.
2. **Fields Pane:** Displays the normalized fields available in the selected logs.
3. **Index Pattern:** Identifies which Elasticsearch data Kibana should explore.
4. **Search Bar:** Used to enter search queries and filter logs.
5. **Time Filter:** Restricts displayed logs to a specific time range.
6. **Time Interval:** Displays the number of events occurring over time.
7. **Top Bar:** Provides options to save, open, and share searches.
8. **Discover Tab:** Main workspace for exploring and analyzing raw data.
9. **Add Filter:** Allows filters to be applied to specific fields without manually entering complete queries.

**Index Pattern**

- Learned that an index pattern tells Kibana which Elasticsearch data should be explored.
- Different log sources can have different structures and fields.
- A single index pattern can point to multiple indices.
- Used the `vpn_connections` data view for investigating VPN logs.

**Fields Pane**

- Displays normalized fields extracted from available logs.
- Clicking a field displays its top five values and their occurrence percentages.
- Learned that this lab uses up to 500 loaded records for the Fields Pane's top-value information.
- For total-count questions, the Hits count above the Discover chart should be used.
- The `+` option includes logs containing a selected value.
- The `-` option excludes logs containing a selected value.

**Time Filter**

- Used to restrict logs based on a selected time period.
- Learned the difference between relative time ranges and absolute date ranges.
- Configured the lab to include January 2022 VPN logs.

**Timeline**

- Displays event counts over time.
- Clicking a particular bar filters logs to that time interval.
- Learned that sudden increases in event counts can indicate unusual activity that requires investigation.
- Observed the unusual spike highlighted by the room on **11 January 2022**.

**Create Table**

- Learned to select important fields from raw logs to create a customized table.
- Removing unnecessary fields reduces noise and makes information easier to investigate.
- Learned that the customized table format can be saved for later use.

### 4. KQL – Kibana Query Language

Learned that KQL (Kibana Query Language) is used in Kibana's search bar to search and filter documents stored in Elasticsearch.

Explored two types of searches:

**A. Free-text Search**

Used to search for text without specifying a particular field.

Examples:

```text
United States
```

Searches for the phrase `United States`.

```text
United
```

The room demonstrated that this search returned no results in the example because KQL looks for the whole term.

```text
United*
```

Uses the wildcard `*` to match United followed by additional characters.

**B. Logical Operators**

Learned how to use AND, OR, and NOT to combine search conditions or exclude specific terms.

**AND Operator**

Both conditions must match.

```text
"United States" AND "Virginia"
```

Finds logs containing both United States and Virginia.

**OR Operator**

Either condition can match.

```text
"United States" OR "England"
```

Finds logs containing either United States or England.

**NOT Operator**

Excludes the specified term from the search results.

```text
"United States" AND NOT ("Florida")
```

Finds United States logs while excluding Florida.

Also understood that parentheses are useful for grouping multiple conditions.

Example:

```text
"United States" AND NOT ("Florida" OR "Texas")
```

**C. Field-based Search**

Learned that field-based searches use the syntax:

```text
Field: Value
```

Examples:

```text
UserName: "Suleman"
```

Searches for logs where the username is Suleman.

```text
Source_ip: 238.163.231.224
```

Searches for logs containing the specified source IP address.

Combined field-based search:

```text
Source_ip: 238.163.231.224 AND UserName: Suleman
```

Finds logs where both the source IP and username match the specified values.

### 5. VPN Log Investigation

Used the `vpn_connections` data view to work with the VPN logs provided in the lab.

Configured the absolute time range:

- **Start:** December 31, 2021 – 00:00:00.000
- **End:** February 2, 2022 – 23:59:59.999

Learned how to:

- Explore VPN connection records.
- Search for specific usernames and IP addresses.
- Filter logs using country, username, source IP, and action fields.
- Identify failed and non-failed VPN connection attempts.
- Use the timeline to identify unusual increases in log activity.
- Use the Hits count to determine the number of matching records.

Practised constructing queries for the lab questions.

**Example 1: Search for users from the United States**

```text
Source_Country: "United States" AND (UserName: "James" OR UserName: "Albert")
```

This query searches for logs where the country is United States and the username is either James or Albert.

**Example 2: Find VPN activity for a terminated user**

```text
UserName: "Johny Brown" AND @timestamp > "2022-01-01"
```

This query was used to search for records belonging to Johny Brown after the specified termination date.

**Example 3: Exclude failed connection attempts**

```text
NOT action: failed
```

Excludes failed connection records so that the remaining records can be analysed.

For the two most-connections questions, learned to:

- Apply the `NOT action: failed` query.
- Open `Source_ip` or `UserName` in the Fields Pane.
- Select Visualize.
- Open Inspect in Lens.
- Check the top value by Count of records.
- Return to Discover and clear the KQL query before continuing with other questions.

### 6. Kibana Visualizations

Learned that Kibana can represent log data through different visualization types, including:

- Tables.
- Pie charts.
- Bar charts.

**Creating Visualizations**

- Opened the Discover tab and explored the Visualize option available from a selected field.
- Learned to create visualizations using selected fields.
- Understood how visualizations make log information easier to interpret.

**Correlation Option**

- Learned how to examine relationships between multiple fields.
- Used `Source_IP` and `Source_Country` as an example of fields that can be compared.
- Explored a pie-chart visualization showing the top five source countries.
- Learned how to create a table comparing IP addresses, countries, and record counts.

**Saving Visualizations**

- Learned to click Save after creating a visualization.
- Add a descriptive title and description.
- Select Save and add to library to save the visualization for later use.

### 7. Failed VPN Connection Attempts Visualization

Learned how to create a table containing information about failed VPN connection attempts.

Configuration used:

**Data view:**

```text
vpn_connections
```

**Time range:** Include January 2022.

**KQL filter:**

```text
action: failed
```

This filter displays only failed VPN connection records.

Selected fields:

```text
UserName
Source_ip
```

The purpose of the table is to display the usernames and source IP addresses associated with failed VPN connection attempts.

Important distinction:

```text
action: failed
```

Includes failed connection attempts.

```text
NOT action: failed
```

Excludes failed connection attempts.

### 8. Creating Custom Dashboards

Learned how Kibana dashboards provide a centralized view of multiple saved searches and visualizations.

Steps followed in the dashboard workflow:

1. Open the Dashboard tab.
2. Click Create dashboard.
3. Click Add from Library.
4. Select previously saved visualizations and searches.
5. Add the selected items to the dashboard.
6. Adjust their positions and layout.
7. Save the dashboard.

**Importance of Dashboards in SOC:**

- Provides visibility into collected logs.
- Combines multiple visualizations and saved searches.
- Allows analysts to monitor important information in one place.
- Makes it easier to identify unusual and potentially malicious patterns.

## Key Concepts

- Elastic Stack (ELK) has four main components: Elasticsearch, Logstash, Beats and Kibana.
- Typical flow: Beats collect, Logstash processes, Elasticsearch stores and searches, Kibana visualises.
- Kibana Discover is the analyst's main workspace for exploring and investigating logs.
- An index pattern (data view) tells Kibana which Elasticsearch data to explore.
- KQL supports free-text searches, wildcards, field-based searches and AND, OR and NOT operators, with parentheses for grouping.
- Visualizations and dashboards make log data easier to understand and monitor.

**Key takeaway (from my notes):** This room provided an introduction to using Elastic Stack for SOC-related log analysis and investigations.

I learned how the ELK components work together, how Kibana is used to explore VPN logs, how KQL helps search and filter records, and how visualizations and dashboards improve security monitoring.

**Main learning:** Collecting logs is only one part of security monitoring. Being able to search, filter, investigate, interpret, and visualize those logs is equally important for a SOC analyst.

## Practical Work

- Started the TryHackMe Elastic Stack lab environment.
- Accessed the Kibana web interface using the provided Analyst credentials.
- Opened the Discover tab and selected the `vpn_connections` data view.
- Configured the absolute time range to include January 2022.
- Explored the available VPN log records and fields.
- Worked with fields such as `Source_ip`, `source_state`, `action`, `UserName`, and `Source_Country`.
- Explored how to include and exclude specific field values using filters.
- Used the timeline to examine changes in VPN log activity and the unusual spike highlighted on January 11, 2022.
- Practised KQL free-text searches, wildcard searches, logical operators, and field-based queries.
- Worked through VPN investigation queries involving countries, usernames, IP addresses, and connection actions.
- Explored visualization options, including tables and pie charts.
- Practised creating a failed VPN connection attempts table using `UserName` and `Source_ip`.
- Learned how saved visualizations and searches can be combined into a custom dashboard.
- Explored the dashboard creation workflow using Add from Library.

## Commands and Tools

**Tools and interfaces:**

- Elastic Stack (ELK)
- Elasticsearch
- Logstash
- Beats
- Kibana
- Kibana Discover
- Kibana Lens
- KQL (Kibana Query Language)

**Search queries practised:**

```text
United States
United
United*
```

```text
"United States" AND "Virginia"
```

```text
"United States" OR "England"
```

```text
"United States" AND NOT ("Florida")
```

```text
Source_ip: 238.163.231.224 AND UserName: Suleman
```

```text
Source_Country: "United States" AND (UserName: "James" OR UserName: "Albert")
```

```text
UserName: "Johny Brown" AND @timestamp > "2022-01-01"
```

```text
NOT action: failed
```

```text
action: failed
```

## Observations

- Elastic Stack consists of four main components, each responsible for a different stage of data collection, processing, storage, and visualization.
- Kibana provides a user-friendly interface for exploring and investigating Elasticsearch data.
- The Discover tab makes it possible to search large amounts of log data without manually examining every record.
- The Fields Pane provides useful information about available fields and their common values.
- The timeline helps identify sudden increases in event activity that may require further investigation.
- January 11, 2022 was highlighted in the lab as an unusual VPN log spike.
- KQL makes log searches more efficient by supporting free-text searches, wildcards, field-based searches, and logical operators.
- Filters can be used to include or exclude specific records.
- Visualizations make log data easier to understand by representing it through charts and tables.
- Dashboards combine multiple saved searches and visualizations to provide a centralized view for SOC monitoring.

### What confused me

- Understanding the difference between Elasticsearch, Logstash, Beats, and Kibana initially.
- Understanding the difference between an index pattern and the individual fields present in logs.
- Understanding the `+` and `-` filter options in the Fields Pane.
- Understanding how the KQL wildcard `*` works.
- Understanding the use of parentheses when combining multiple AND, OR, and NOT conditions.
- Understanding the difference between `action: failed` and `NOT action: failed`.
- Learning how to create a table using selected fields and save the customized view.
- Understanding how to use the Lens Inspect option to identify the top values by Count of records.
- Understanding how saved searches and visualizations are added to a dashboard through the library.

## Additional Background (added, not from my room notes)

- **Naming:** ELK originally meant Elasticsearch, Logstash and Kibana. Beats was added later, so the whole set is now called the Elastic Stack. Newer Kibana versions call an index pattern a **data view**, which is why my notes use both terms.
- **Plain explanation of the four parts:** Beats and Logstash bring the data in, Elasticsearch stores and searches it, and Kibana is the screen the analyst uses.
- **Beats and Logstash:** Beats can send data directly to Elasticsearch. Logstash is added when the data needs heavier processing or parsing.
- **Normalised fields:** Mapping logs from different sources to common field names lets one query work across them. Elastic's common schema (ECS) is an example.
- **A habit to build:** Always check the time range first. A search over the wrong period can look like "no results" even when the logs exist.
- **More KQL patterns to try** (my examples, not tested in the lab):

```text
UserName: J*
Source_Country: ("United States" or "England")
not action: failed and UserName: "James"
```

## Relevance to SOC Work

Many SOC teams use Elastic or similar SIEM tools to search logs during triage. Being able to pick a time range, write a precise KQL query, inspect fields and turn results into a table or chart is a core L1 skill. This room supports the earlier rooms on SIEM, workbooks and alert triage, because analysts use these searches to find the evidence behind an alert.

## Points to Verify

- [ ] **"ELK is not a traditional SIEM":** Elastic also offers security features (Elastic Security). Check where the line is between a log search platform and a SIEM.
- [ ] **Beats to Logstash to Elasticsearch:** This is the room's workflow. Check when Beats ship straight to Elasticsearch, or via Elastic Agent.
- [ ] **KQL matching:** The room shows `United` returning nothing. Check how KQL treats terms, wildcards and case, and how text fields differ from keyword fields.
- [ ] **Fields Pane:** The top five values come from a sample of loaded records (up to 500 in this lab). Check how this can mislead, and why the Hits count is used for totals.
- [ ] **Time range and `@timestamp`:** Check how time zones affect the time filter and timestamp queries.
- [ ] **Index pattern vs data view:** Check the current Kibana naming and what the room's interface shows.
- [ ] **Wildcard performance:** Check why leading wildcards (such as `*abc`) can be slow on large datasets.

## Interview Questions

1. What are the four components of the Elastic Stack, and what does each one do?
2. What is the role of Logstash, and what are the three sections of its configuration?
3. What is KQL? Write a query to find failed VPN connections for a specific user.
4. Why is the time range important when searching in Kibana Discover?
5. How would you find an unusual spike in log activity, and what would you do next?
