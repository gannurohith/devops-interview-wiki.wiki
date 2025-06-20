

### **10. Load Balancers – ALB, NLB, CLB (Q\&A)**

1. **What are the three types of Elastic Load Balancers in AWS?**
   **Answer:** Application Load Balancer (ALB), Network Load Balancer (NLB), and Classic Load Balancer (CLB).

2. **When should you use ALB over NLB?**
   **Answer:** ALB for HTTP/HTTPS traffic with Layer 7 routing; NLB for high-performance TCP/UDP traffic at Layer 4.

3. **What is the role of target groups in ALB?**
   **Answer:** Target groups contain registered targets (instances, IPs, or Lambda) and are the routing destination for listeners.

4. **Can an ALB route traffic based on path or hostname?**
   **Answer:** Yes. ALB supports advanced content-based routing using path and host-based rules.

5. **What is a listener in context of ELB?**
   **Answer:** A process that checks for incoming connections using protocol and port rules, forwarding them to target groups.

6. **How does NLB handle millions of requests per second?**
   **Answer:** NLB is designed for ultra-high throughput and low latency using static IPs and optimized Layer 4 routing.

7. **How does health check differ between ALB and NLB?**
   **Answer:** ALB uses HTTP/HTTPS health checks; NLB uses TCP or custom health checks.

8. **What is stickiness (session affinity) and how is it used?**
   **Answer:** Stickiness binds a user session to a specific target. Enabled using cookies in ALB or client IP in NLB.

9. **How can you redirect HTTP to HTTPS in ALB?**
   **Answer:** Add a listener rule on HTTP port to return a redirect (302) to HTTPS.

10. **What is cross-zone load balancing?**
    **Answer:** Distributes traffic evenly across all targets in all AZs. Enabled by default in ALB, optional in NLB/CLB.

11. **Can an ALB support WebSocket or gRPC traffic?**
    **Answer:** Yes. ALB supports WebSocket and gRPC (HTTP/2) for real-time and streaming protocols.

12. **What happens if all targets fail the health check?**
    **Answer:** The load balancer stops routing traffic to unhealthy targets. 5xx errors or timeouts may occur.

13. **How do you secure access to your ALB endpoints?**
    **Answer:** Use HTTPS listeners with ACM TLS certs, restrict access using security groups and WAF.

14. **What is the role of SNI in ALB?**
    **Answer:** Server Name Indication allows ALB to support multiple SSL certificates on the same listener for different domains.

15. **How do you log traffic from a Load Balancer?**
    **Answer:** Enable access logs and store them in an S3 bucket. Logs include request/response details.

16. **What’s the difference between instance and IP mode in target groups?**
    **Answer:** Instance mode routes to EC2 instance ID; IP mode routes to any IP (e.g., ECS tasks, on-prem systems).

17. **How can you integrate ALB with Auto Scaling?**
    **Answer:** Attach the target group to the Auto Scaling group so new instances register automatically.

18. **How to troubleshoot high latency in ELB?**
    **Answer:** Analyze CloudWatch metrics (TargetResponseTime, HealthyHostCount), check app/server logs, and confirm health check paths.

19. **What is deregistration delay in ALB?**
    **Answer:** Time period before stopping traffic to a target during scale-in or manual removal (default: 300s).

20. **How does NLB handle sudden traffic spikes?**
    **Answer:** NLB scales automatically and is optimized for spike traffic with low latency.

21. **When should you choose CLB?**
    **Answer:** Only for legacy workloads or apps that do not require advanced routing or modern protocols.

22. **Can you use Lambda with ALB?**
    **Answer:** Yes. ALB supports invoking Lambda functions as targets in target groups.

23. **How do you protect your ALB from DDoS attacks?**
    **Answer:** Use AWS Shield Standard (default), Shield Advanced (paid), WAF rules, and rate-based protection.

24. **What is Gateway Load Balancer (GLB)?**
    **Answer:** Specialized LB for deploying and scaling third-party virtual appliances like firewalls.

25. **How do you monitor ELB performance?**
    **Answer:** Use CloudWatch metrics (RequestCount, TargetResponseTime, HTTPCode\_ELB\_5XX, etc.), enable access logs, and X-Ray tracing.

