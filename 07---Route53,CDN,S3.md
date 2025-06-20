
### **08. Route53, CDN, and S3 (Q\&A)**

1. **What is Route53 and its primary use case in AWS?**
   **Answer:** Route53 is a scalable DNS web service used for domain registration, DNS routing (public/private), and health checking.

2. **Explain how routing policies work in Route53.**
   **Answer:** Routing policies include: Simple, Weighted, Latency-based, Failover, Geolocation, and Multivalue Answer.

3. **How do you configure a custom domain name with an S3 static website?**
   **Answer:** Point Route53 alias/A record to the S3 website endpoint. Enable static hosting in S3 and match bucket name to domain.

4. **What is an S3 bucket policy and how does it differ from IAM policy?**
   **Answer:** Bucket policies are resource-based, attached directly to the bucket. IAM policies are identity-based and attached to users, roles, or groups.

5. **How do you restrict S3 access to only requests from your CloudFront distribution?**
   **Answer:** Use OAC (Origin Access Control) or OAI (legacy) with a bucket policy allowing access only from that identity.

6. **Explain how CloudFront works with dynamic and static content.**
   **Answer:** CloudFront caches static content at edge locations and forwards dynamic content to origin servers like EC2 or ALB.

7. **What are the use cases for different S3 storage classes?**
   **Answer:** Standard (frequent), IA (infrequent), One Zone-IA (lower durability), Glacier/Deep Archive (long-term), Intelligent-Tiering (automated tiering).

8. **How do you troubleshoot 403 errors from S3?**
   **Answer:** Check bucket policy, IAM policy, object ACLs, and ensure correct URL usage.

9. **How does CloudFront reduce latency?**
   **Answer:** By delivering content from globally distributed edge locations close to users.

10. **What is a TTL in CloudFront and how does it affect caching?**
    **Answer:** TTL (Time to Live) defines how long objects are cached at edge. Short TTL = frequent fetch; Long TTL = higher cache hit.

11. **What is the use of invalidation in CloudFront?**
    **Answer:** Invalidation removes cached objects before TTL expiry. Useful for forcing updates.

12. **How to set up Route53 failover for a multi-region deployment?**
    **Answer:** Create health checks and use failover routing policy with primary and secondary records.

13. **What is a hosted zone in Route53?**
    **Answer:** A container for DNS records of a domain, either public or private.

14. **Can you point Route53 to a non-AWS resource?**
    **Answer:** Yes, by creating an A or CNAME record pointing to an external IP or domain.

15. **How does versioning in S3 work?**
    **Answer:** Allows multiple versions of objects. Deletes become non-permanent unless all versions are deleted.

16. **What is S3 lifecycle policy and why use it?**
    **Answer:** Automates transition of objects between storage classes or expiration to manage cost and compliance.

17. **Explain signed URLs and signed cookies in CloudFront.**
    **Answer:** Used for secure access to private content. URLs grant time-limited access; cookies work for session-based access.

18. **How do you prevent hotlinking of content in CloudFront?**
    **Answer:** Use signed URLs or restrict referrer headers in behavior settings.

19. **Can CloudFront serve HTTPS content? How?**
    **Answer:** Yes. Attach an ACM certificate and enforce HTTPS-only behavior in distribution settings.

20. **What are origin groups in CloudFront?**
    **Answer:** Allow failover between two origins, such as S3 and EC2, improving availability.

21. **How do you use S3 for log storage from CloudFront or ELB?**
    **Answer:** Enable logging in CloudFront/ELB settings and specify the S3 bucket destination.

22. **What’s the difference between CloudFront and Global Accelerator?**
    **Answer:** CloudFront is for HTTP/HTTPS content delivery; Global Accelerator is for improving latency and availability of TCP/UDP apps.

23. **How to ensure high availability for static websites using S3 + CloudFront?**
    **Answer:** Use multiple S3 buckets in different regions, Route53 failover routing, and CloudFront with fallback origins.

24. **What is the maximum number of records per hosted zone in Route53?**
    **Answer:** 10,000 records (soft limit), can be increased via support.

25. **What monitoring tools are available for Route53 and S3?**
    **Answer:** Route53: Health checks, query logs, CloudWatch. S3: CloudWatch metrics, CloudTrail, server access logs.

