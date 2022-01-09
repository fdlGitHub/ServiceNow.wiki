This page is a draft...

MariaDB version
Till May 2022 (due to end-of-life), the version 10.2 is the recommended version to use.
Starting May 2022, any version upper than 10.2 could be used.
At ServiceNow they will use their own MariaDB version

Examples
Task table is alone and contains all records for incident, change requeest, problem, etc...
Queries on task table are like:
SELECT * FROM task WHERE sys_class_name = 'incident' (AND other conditions) (AND sys_domain_path conditions)

New Query
How ^NQ is applied on database level? Need to be determined

Index limitation
InnoDB (service in front of MariaDB) is limiting the quantity of indexes to 64 with the version 10.2
It could be up to 128 indexes authorized with an upper version (needs confirmation)

Index usage
ServiceNow tables are configured as BTREE.
Thanks to this configuration, InnoDB is checking the where condition to see which indexes can be applied and which index will be apply for a given query
There is no prediction possible from application point of view.

Order By and Group By
Order By and Group By action should be performed on indexed fields 