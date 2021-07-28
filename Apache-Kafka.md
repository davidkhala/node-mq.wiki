- [ksqlDB](https://ksqldb.io/) is well worth checking out for developers looking to build streaming applications while taking advantage of their familiarity with relational databases.
- Oracle Database 19c introduces Kafka application compatibility with Oracle database, powered by TEQ 


## Configuring Transactional Event Queues (TEQ) in Oracle Database
- Create a database user.
- Grant the following user privileges.
    - grant connect, resource to user.
    - grant execute on dbms_aq to user.
    - grant execute on dbms_aqadm to user.
    - grant execute on dbms_aqin to user.
    - grant execute on dbms_aqjms to user.
    - grant select_catalog_role to user.
