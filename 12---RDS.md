## 📁 12 - RDS (Relational Database Service) (Basic to Intermediate Q\&A)

1. **What is Amazon RDS?**
   A managed relational database service that simplifies setup, operation, and scaling of databases in the cloud.

2. **Which database engines are supported by RDS?**
   MySQL, PostgreSQL, Oracle, SQL Server, MariaDB, and Amazon Aurora.

3. **What are the key components of an RDS instance?**
   DB instance, storage, DB engine, DB parameter group, security groups, subnet groups.

4. **What is Multi-AZ deployment in RDS?**
   Provides high availability by automatically replicating data to a standby instance in another AZ.

5. **What is the difference between Multi-AZ and Read Replica?**

   * Multi-AZ: automatic failover, not for read scaling.
   * Read Replica: for scaling read traffic and offloading analytics.

6. **How do backups work in RDS?**
   Automated backups are stored in S3 and occur daily with transaction logs.

7. **How do you restore an RDS backup?**
   You can restore to a point-in-time using automated backups or snapshots.

8. **What are RDS snapshots?**
   Manual backups of the DB that you can restore at any time.

9. **What is RDS Performance Insights?**
   A tool to monitor database performance metrics and query activity.

10. **How do you monitor RDS health and performance?**
    Use CloudWatch metrics, Enhanced Monitoring, and Performance Insights.

11. **What is Enhanced Monitoring in RDS?**
    Provides real-time OS metrics with a 1-second granularity.

12. **What are DB Parameter Groups?**
    Configuration settings applied to a DB engine.

13. **What is the default storage type in RDS?**
    General Purpose SSD (gp3); others include Provisioned IOPS and Magnetic (legacy).

14. **Can you encrypt an RDS instance?**
    Yes, during creation using KMS keys. At-rest and in-transit encryption are supported.

15. **How do you scale an RDS database?**

* Vertical scaling: change instance class.
* Horizontal scaling: use Read Replicas.

16. **What is the max retention period for automated backups?**
    Up to 35 days.

17. **How do you restrict access to an RDS instance?**
    Use security groups, subnet groups, and IAM policies.

18. **What is RDS Proxy?**
    A fully managed database proxy that improves application scalability and availability.

19. **Can RDS be accessed publicly?**
    Only if placed in a public subnet with public IP enabled (not recommended).

20. **What happens during a failover in Multi-AZ RDS?**
    DNS is automatically updated to point to the standby DB within minutes.

21. **What are some best practices for RDS?**

* Enable Multi-AZ and automated backups
* Use IAM authentication
* Enable Enhanced Monitoring
* Use TLS for encryption

22. **What is IAM Database Authentication in RDS?**
    Lets users log in to MySQL/PostgreSQL databases using IAM credentials.

23. **How do you patch RDS?**
    During the preferred maintenance window, AWS handles patching automatically.

24. **What is the difference between Aurora and RDS MySQL?**
    Aurora is faster, highly available by default, and scales storage automatically.

25. **Can you migrate an existing DB to RDS?**
    Yes, using AWS Database Migration Service (DMS) or native tools like mysqldump.

26. **How do you replicate data from on-prem to RDS?**
    Use AWS DMS, VPN connection, and proper VPC routing.

27. **What happens if storage is full in RDS?**
    If autoscaling is disabled, the DB becomes unresponsive.

28. **How do you troubleshoot performance issues in RDS?**
    Use Performance Insights, slow query logs, and CloudWatch metrics.

29. **Can you stop an RDS instance?**
    Yes, but only for non-Aurora DBs and for a maximum of 7 days.

30. **How is failover different in Aurora vs RDS?**
    Aurora has faster failover due to shared storage and replicas.

---
