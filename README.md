# Batch Job SLA Tracker

I made this to practise SQL and PL/SQL on something close to production support. It tracks batch jobs, raises an incident when a job fails or runs late, and shows which jobs are stuck behind a failed one.

All the data is made up. I ran it on Oracle FreeSQL.

## Files
Run them in this order:

1. 01_schema.sql - creates the 4 tables
2. 02_package_trigger.sql - package and failure trigger
3. 03_sample_data.sql - 10 jobs with 7 days of runs
4. 04_reports.sql - health, failures, runtime, impact and open incidents

## How it works
- start_job and end_job record each run
- A trigger opens an incident if a run fails
- check_sla looks for late jobs
- CONNECT BY finds the downstream jobs

## Output
### Failure test
![Failure test](test_result.png)
### Daily health
![Daily health](daily_health.png)
### Impact analysis
![Impact analysis](impact_analysis.png)
### Open incidents
![Open incidents](open_incidents.png)
