Batch Job Monitoring and SLA Tracker

A personal Oracle SQL/PL/SQL project that simulates batch production support. All data is made up.

Features:
1.Package to start and end job runs and check SLAs, with custom errors
2.Trigger that opens a prioritised incident when a job fails
3.Downstream impact analysis using CONNECT BY NOCYCLE
4.Daily health, repeat failure and runtime trend reports


Tables:
Table                     Purpose
jobs                      Job master with SLA time and criticality
job_dependencies          Which job waits on which
job_runs	                One run per job per day
incidents	                Failures and SLA breaches


How to run:
In an empty Oracle schema (12c or later), run in order:
schema.sql
package_trigger.sql
sample_data.sql
reports.sql
