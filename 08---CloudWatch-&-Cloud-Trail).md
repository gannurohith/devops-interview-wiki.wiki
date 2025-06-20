
### CloudWatch:

1. **What is Amazon CloudWatch?**
   A monitoring and observability service for AWS cloud resources and applications.

2. **What components does CloudWatch offer?**
   Metrics, Logs, Alarms, Dashboards, and Events (now Amazon EventBridge).

3. **What are custom metrics in CloudWatch?**
   User-defined metrics published to CloudWatch using CLI, SDKs, or CloudWatch Agent.

4. **How do you monitor memory and disk usage in EC2 via CloudWatch?**
   Install and configure the CloudWatch agent to publish OS-level metrics.

5. **What are CloudWatch Alarms?**
   They watch metrics and trigger actions (e.g., SNS notification, Auto Scaling).

6. **What are metric filters in CloudWatch Logs?**
   Rules to extract metric data from logs to trigger alarms.

7. **What is CloudWatch Logs Insights?**
   Interactive query tool for log data using a SQL-like language.

8. **Difference between standard and detailed monitoring?**

   * Standard: 5-minute intervals
   * Detailed: 1-minute intervals (extra cost)

9. **Can CloudWatch trigger Lambda functions?**
   Yes, using EventBridge rules or alarm actions.

10. **How do you visualize metrics?**
    Use CloudWatch Dashboards to create custom visual panels.

### CloudTrail:

11. **What is AWS CloudTrail?**
    A service that logs all API calls made within an AWS account for auditing.

12. **What types of events does CloudTrail record?**

* Management events (e.g., IAM, EC2 actions)
* Data events (e.g., S3 object access, Lambda invokes)
* Insights events (unusual activity)

13. **What is a CloudTrail trail?**
    A configuration to deliver events to an S3 bucket and optionally CloudWatch Logs.

14. **Difference between single-region and multi-region trails?**

* Single-region: logs events only from one region.
* Multi-region: captures all global and regional API calls.

15. **Where are CloudTrail logs stored?**
    Typically in an S3 bucket defined during trail creation.

16. **Can you create multiple trails in an account?**
    Yes, multiple trails can exist, but each logs the same events.

17. **How do you ensure CloudTrail logs haven’t been tampered with?**
    Enable log file validation using SHA-256 hashes and digest files.

18. **What is the use of CloudTrail Insights?**
    Detects unusual activity patterns like spikes in API call volume.

19. **How can CloudTrail be integrated with CloudWatch?**
    Events can be streamed to CloudWatch Logs for real-time analysis and alerting.

20. **How do you restrict access to CloudTrail logs?**
    Use S3 bucket policies, enable encryption, and IAM permissions.

21. **How do you identify who deleted a resource?**
    Search CloudTrail logs for Delete actions and examine the `userIdentity` field.

22. **What are CloudTrail event selectors?**
    Filters to include/exclude data events (e.g., log only certain S3 buckets).

23. **How long does AWS store CloudTrail event history?**
    Default event history is available for 90 days in the console. Longer retention via S3.

24. **Can CloudTrail track CLI, SDK, and Console activity?**
    Yes, it logs all API calls regardless of the access method.

25. **How can you analyze CloudTrail logs?**
    Use Amazon Athena, CloudWatch Logs Insights, or third-party SIEM tools.

26. **How do you automate response to suspicious activity?**
    Use EventBridge rules to trigger Lambda functions for remediation.

27. **Can you monitor cross-account activity with CloudTrail?**
    Yes, by setting up organization-level trails in AWS Organizations.

28. **What is the default log delivery delay in CloudTrail?**
    Within 15 minutes of the API call.

29. **How can CloudTrail help in compliance audits?**
    It provides immutable API history that helps prove who did what and when.

30. **What is the pricing model for CloudTrail?**

* First copy of management events: free
* Additional copies, data events, insights: charged per usage

-------------------------------------------------
### **09. CloudWatch & CloudTrail (Q\&A)**

1. **What is Amazon CloudWatch and its main purpose?**
   **Answer:** CloudWatch is a monitoring service for AWS resources and applications, providing metrics, logs, dashboards, alarms, and automated actions.

2. **What is AWS CloudTrail and how is it different from CloudWatch?**
   **Answer:** CloudTrail records AWS API calls for auditing and compliance; CloudWatch focuses on metrics, logs, and performance monitoring.

3. **What is the use of CloudWatch Alarms?**
   **Answer:** Alarms trigger actions based on metric thresholds (e.g., send notification, stop/start EC2, auto-scale).

4. **How do you monitor memory usage in EC2 via CloudWatch?**
   **Answer:** Memory is not available by default. You must install the CloudWatch agent and configure it to publish memory metrics.

5. **What is the retention policy for CloudWatch logs?**
   **Answer:** Logs are stored indefinitely unless a custom retention period is set per log group.

6. **How do you troubleshoot missing CloudWatch logs?**
   **Answer:** Check IAM role permissions, agent configuration, network connectivity, and ensure log group/stream exists.

7. **What is a metric filter in CloudWatch Logs?**
   **Answer:** It converts log data into numerical metrics based on pattern matching (e.g., count 500 errors in logs).

8. **How can CloudWatch be used in Auto Scaling?**
   **Answer:** Alarms based on metrics (CPU, requests) can trigger Auto Scaling policies to launch/terminate EC2s.

9. **What is a custom metric in CloudWatch?**
   **Answer:** A user-defined metric (e.g., queue depth, memory usage) sent using `PutMetricData` API or CloudWatch Agent.

10. **What are CloudWatch dashboards?**
    **Answer:** Visual tools for monitoring multiple resources in a single view using widgets (graphs, numbers, text).

11. **How do you aggregate logs from multiple instances?**
    **Answer:** Use the CloudWatch Agent or Fluent Bit to push logs from all EC2s to a central CloudWatch Logs group.

12. **What’s the pricing model for CloudWatch?**
    **Answer:** Based on API usage, metrics ingested, dashboards, alarms, logs stored and analyzed. Free tier covers basic usage.

13. **What is Insight in CloudWatch Logs?**
    **Answer:** A query engine to search and analyze structured/unstructured logs using a SQL-like syntax.

14. **What is a log stream and log group in CloudWatch?**
    **Answer:** A log group is a container for logs, typically per application or service. Log streams are sequences of log events (usually per instance).

15. **How to monitor RDS or ELB using CloudWatch?**
    **Answer:** AWS automatically publishes metrics (CPU, connections, latency, etc.) to CloudWatch for services like RDS, ELB.

16. **What types of events does CloudTrail record?**
    **Answer:** Management events (API activity), data events (e.g., S3 object access), and insights (unusual patterns).

17. **How do you analyze CloudTrail logs?**
    **Answer:** Store them in S3, then use Athena, CloudTrail Insights, or third-party SIEM tools for querying and alerting.

18. **How can CloudTrail support compliance audits?**
    **Answer:** It offers a detailed audit trail of user and service activity, useful for security audits, governance, and legal compliance.

19. **Can CloudTrail monitor across multiple accounts?**
    **Answer:** Yes. Use organization trails in AWS Organizations to record activity across all member accounts.

20. **What is CloudTrail Insights?**
    **Answer:** A feature that analyzes CloudTrail events to detect unusual activity (e.g., sudden spikes in API calls).

21. **What’s the difference between real-time and historical monitoring?**
    **Answer:** Real-time uses metrics and alarms for immediate alerting (CloudWatch); historical uses log/event review (CloudTrail).

22. **How do you set up notifications for CloudWatch alarms?**
    **Answer:** Create an SNS topic, subscribe (email/SMS/Lambda), then attach it as an action in the alarm configuration.

23. **How does CloudWatch Logs Agent differ from the unified agent?**
    **Answer:** Logs Agent only sends logs; Unified Agent can collect both logs and system-level metrics.

24. **What is an anomaly detection alarm in CloudWatch?**
    **Answer:** Uses ML to set dynamic thresholds based on historical patterns, reducing false positives.

25. **How do you secure CloudWatch and CloudTrail logs?**
    **Answer:** Use encryption (KMS), restrict access via IAM policies, enable log integrity validation (CloudTrail), and restrict S3 access.

