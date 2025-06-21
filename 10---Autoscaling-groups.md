## 📁 11 - Auto Scaling Groups (Basic to Intermediate Q\&A)

1. **What is an Auto Scaling Group (ASG)?**
   An ASG manages a group of EC2 instances and can automatically scale the number of instances based on demand.

2. **What are the key components of an ASG?**
   Launch template/configuration, scaling policies, minimum/maximum/desired capacity, health checks.

3. **What is a launch configuration vs launch template?**

   * Launch configuration: older, cannot be modified after creation.
   * Launch template: supports versioning, more flexible and recommended.

4. **How does Auto Scaling work?**
   Automatically increases or decreases the number of EC2 instances based on policies or schedules.

5. **What types of scaling policies are available?**

   * Target tracking
   * Step scaling
   * Simple scaling
   * Scheduled scaling

6. **What is target tracking scaling policy?**
   Automatically adjusts instance count to maintain a metric (e.g., CPU = 60%).

7. **What is step scaling?**
   Adds/removes instances in steps based on the severity of metric thresholds.

8. **What is a cooldown period?**
   Time to wait after a scaling activity before starting another to prevent flapping.

9. **What are lifecycle hooks in ASG?**
   Allow custom actions when an instance is launched or terminated (e.g., install software).

10. **What is the difference between desired, minimum, and maximum capacity?**

* Desired: actual number of instances to maintain.
* Min/Max: bounds to which ASG can scale.

11. **How does ASG integrate with Load Balancers?**
    Automatically registers new instances and deregisters terminated ones.

12. **What are health checks in ASG?**
    Used to replace unhealthy instances. Can be EC2 status checks or ELB health checks.

13. **What happens if an instance fails health check?**
    It is terminated and a new one is launched automatically.

14. **What is warm pool in ASG?**
    A pool of pre-initialized instances that can be launched quickly for faster scaling.

15. **How do you use multiple AZs with ASG?**
    Distribute instances across AZs for high availability.

16. **Can ASG launch Spot Instances?**
    Yes, using mixed instance policies with On-Demand and Spot.

17. **How do you roll out updates with ASG?**
    Use Instance Refresh or blue/green deployments with launch template versions.

18. **How does Instance Refresh work?**
    Replaces existing instances gradually with new ones based on latest template.

19. **What is predictive scaling?**
    Uses ML to forecast demand and scale in advance.

20. **What tools monitor ASG activity?**
    CloudWatch metrics and alarms, ASG activity history, EventBridge rules.

21. **Can you manually scale an ASG?**
    Yes, by updating desired capacity or using scheduled actions.

22. **How do you test scaling policies?**
    Manually trigger metrics or use test alarms.

23. **What causes an ASG not to scale up?**
    Launch configuration errors, failed health checks, hitting max capacity.

24. **How do you secure ASG instances?**
    Use IAM roles, security groups, and ensure hardened AMIs.

25. **How do you automate app bootstrapping in ASG?**
    Use user-data scripts or lifecycle hooks.

26. **How do you stop ASG from terminating a specific instance?**
    Use instance protection feature (`--instance-protected` flag).

27. **What happens during a scale-in event?**
    Instances are terminated based on termination policies (e.g., oldest instance).

28. **How do you use scheduled scaling in ASG?**
    Set scaling actions based on cron expressions (e.g., scale out at 8 AM).

29. **How is Auto Scaling different from Elastic Beanstalk?**

* ASG: Lower-level control of scaling logic.
* Beanstalk: Abstracted PaaS with ASG internally managed.

30. **Best practices for Auto Scaling in production?**

* Enable detailed monitoring
* Use launch templates
* Test scaling policies
* Secure user-data
* Distribute across AZs

