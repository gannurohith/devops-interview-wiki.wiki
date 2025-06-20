

### **06. VPC – Virtual Private Cloud (Q\&A)**

1. **What is a VPC in AWS? Why is it important?**
   **Answer:** VPC is a logically isolated network in AWS where you can launch AWS resources. It gives control over IP range, routing, and security.

2. **How do subnets work within a VPC?**
   **Answer:** Subnets divide a VPC’s IP range into smaller ranges. Public subnets are for internet-facing resources; private subnets for backend systems.

3. **How do you make a subnet public?**
   **Answer:** Attach an internet gateway to the VPC, add a route to `0.0.0.0/0` in the subnet’s route table, and ensure the instance has a public IP.

4. **Difference between Internet Gateway and NAT Gateway?**
   **Answer:** IGW allows inbound/outbound internet access for public subnets. NAT Gateway allows outbound access only for private subnets.

5. **How can you secure a VPC?**
   **Answer:** Use network ACLs, security groups, flow logs, route table restrictions, no open CIDR blocks, and enforce IAM policies.

6. **Explain the difference between stateful and stateless firewall in AWS.**
   **Answer:** Security groups are stateful—return traffic is automatically allowed. NACLs are stateless—you must explicitly allow return traffic.

7. **What is a route table and how does it affect traffic?**
   **Answer:** It defines how traffic is routed from subnets. Each subnet must be associated with one route table.

8. **Can a subnet span multiple AZs?**
   **Answer:** No. A subnet resides entirely in one Availability Zone.

9. **What is VPC Peering and when is it used?**
   **Answer:** VPC Peering connects two VPCs to route traffic between them privately. Useful for service communication across VPCs without internet.

10. **What is a Transit Gateway?**
    **Answer:** A scalable hub to connect multiple VPCs and on-premises networks via a central gateway.

11. **How do you troubleshoot connectivity issues in a VPC?**
    **Answer:** Check security groups, NACLs, route tables, instance network interfaces, DNS resolution, and use VPC Reachability Analyzer.

12. **What are Flow Logs? How are they used?**
    **Answer:** Flow Logs capture IP traffic going to/from interfaces. Used for troubleshooting, compliance, and monitoring.

13. **Difference between VPC endpoints and NAT?**
    **Answer:** VPC endpoints enable private access to AWS services without internet. NAT allows outbound internet access for private subnets.

14. **What’s the best practice for subnet sizing?**
    **Answer:** Plan based on instance count, reserve IPs for AZs, leave room for scaling (e.g., /24 for public, /26 or /28 for private subnets).

15. **How do you connect an on-premise network to AWS?**
    **Answer:** Use VPN (IPsec), AWS Direct Connect for dedicated links, or both for hybrid models.

16. **How do you restrict access between subnets?**
    **Answer:** Use separate security groups and NACLs to explicitly allow or deny communication.

17. **Can you have multiple route tables in a VPC?**
    **Answer:** Yes. Each subnet must be associated with one route table, but a VPC can have many.

18. **What is the default VPC and how does it differ from custom VPCs?**
    **Answer:** Default VPC comes pre-configured with public subnets and IGW. Custom VPCs offer full control over IPs, subnets, and routing.

19. **What happens if there’s no route to a destination in the route table?**
    **Answer:** The traffic is dropped. Explicit routing is required in route tables.

20. **How to connect VPCs in different AWS regions?**
    **Answer:** Use inter-region VPC peering or Transit Gateway with inter-region support.

21. **How do you implement high availability for NAT?**
    **Answer:** Use one NAT Gateway per AZ and configure subnet route tables accordingly.

22. **Can a VPC have overlapping CIDR ranges?**
    **Answer:** No. CIDR blocks must be unique across VPCs unless they are isolated (no peering or Transit GW).

23. **How to prevent IP spoofing in a VPC?**
    **Answer:** AWS automatically blocks spoofed traffic and enforces source/destination checks.

24. **How do you audit traffic within a VPC?**
    **Answer:** Use VPC Flow Logs, CloudTrail for API events, GuardDuty for threat detection.

25. **What tools can be used for VPC diagramming and documentation?**
    **Answer:** Lucidchart, draw\.io, Cloudcraft, or AWS Perspective tool.


