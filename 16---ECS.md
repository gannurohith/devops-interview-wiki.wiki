# 🐳 AWS ECS Scenario-Based Questions & Answers

> 30 real-world ECS (Fargate & EC2) interview and troubleshooting questions
> Format: ✅ Q\&A | 🧠 Explanation | 🔧 Fix

---

## ✅ 1. Task stuck in `PROVISIONING` state

**Q:** Why is my Fargate task stuck in `PROVISIONING`?
**A:** The task is waiting for sufficient capacity or IP addresses.

**🔧 Fix:**

* Check **Fargate CPU/Memory quota** (Service Quotas)
* Ensure **private subnet has enough free IPs**
* Use multiple subnets across AZs

---

## ✅ 2. Deployment fails due to circuit breaker

**Q:** My ECS deployment rolls back with a circuit breaker error. Why?
**A:** The circuit breaker detected unhealthy tasks during deployment.

**🔧 Fix:**

* Review **container logs**
* Validate **ALB health check settings**
* Increase `healthCheckGracePeriodSeconds`

---

## ✅ 3. ALB returns 502/503 for ECS app

**Q:** Why is ALB returning 502/503 after deploying my ECS app?
**A:** ALB can’t connect to the container.

**🔧 Fix:**

* Confirm container is listening on `0.0.0.0`
* Check **container port vs. target group port**
* Validate **security group and VPC route tables**

---

## ✅ 4. ECR Image Pull Failure

**Q:** Why does my ECS task fail to pull image from ECR?
**A:** The task execution role lacks permissions.

**🔧 Fix:**
Add the following policy to the **task execution IAM role**:

```json
{
  "Effect": "Allow",
  "Action": [
    "ecr:GetAuthorizationToken",
    "ecr:BatchCheckLayerAvailability",
    "ecr:GetDownloadUrlForLayer",
    "logs:CreateLogStream",
    "logs:PutLogEvents"
  ],
  "Resource": "*"
}
```

---

## ✅ 5. ECS Task stuck in `PENDING` state

**Q:** Why are tasks stuck in `PENDING`?
**A:** ECS can’t find suitable instances or Fargate capacity.

**🔧 Fix:**

* Verify CPU/memory compatibility in task definition
* For EC2: check instance memory & CPU availability
* For Fargate: check service quota

---

## ✅ 6. ECS task has no internet access

**Q:** Why can't my ECS task access the internet?
**A:** Likely missing a NAT Gateway or internet gateway.

**🔧 Fix:**

* **Public subnet + IGW** → use public IP
* **Private subnet + NAT Gateway** → access via NAT
* Verify route table and security group

---

## ✅ 7. Inter-service ECS communication fails

**Q:** Two ECS services can't communicate with each other. Why?
**A:** Misconfigured networking or security group.

**🔧 Fix:**

* Use `awsvpc` mode for each task
* Allow traffic between ENIs via SG rules

---

## ✅ 8. ECS service not scaling with CPU

**Q:** My ECS service has 80% CPU but isn’t scaling. Why?
**A:** Auto scaling policies may not be configured correctly.

**🔧 Fix:**

* Check target tracking policy on ECS service
* Ensure CloudWatch metric alarms are active

---

## ✅ 9. Task keeps restarting due to OOM

**Q:** ECS task is restarting repeatedly. Logs show “Out of memory.”
**A:** The container is exceeding its memory limit.

**🔧 Fix:**

* Increase memory in task definition
* Tune application memory usage

---

## ✅ 10. Task fails after deploying secret

**Q:** After adding secrets from AWS Secrets Manager, the task fails. Why?
**A:** Task execution role lacks permission to access the secret.

**🔧 Fix:**

* Add `secretsmanager:GetSecretValue` to task execution role

---

## ✅ 11. ECS task can't connect to RDS

**Q:** Why is my ECS app not able to connect to RDS?
**A:** Likely VPC networking or SG issues.

**🔧 Fix:**

* Place both in same VPC/subnet group
* Open SG port (e.g., 3306 for MySQL)

---

## ✅ 12. Logging not showing in CloudWatch

**Q:** Why don’t ECS logs show up in CloudWatch?
**A:** Either logging config or IAM role is missing.

**🔧 Fix:**

* Add logging section to task definition
* Add CloudWatch permissions to task execution role

---

## ✅ 13. Blue/Green Deployment in ECS

**Q:** How do I do Blue/Green deployments on ECS?
**A:** Use **CodeDeploy with ECS**, or separate services behind ALB.

**🔧 Fix:**

* Integrate CodeDeploy with ECS
* Configure deployment group

---

## ✅ 14. Scheduled job in ECS

**Q:** How do I run a one-time or cron job in ECS?
**A:** Use **Amazon EventBridge + ECS task target**.

**🔧 Fix:**

* Create EventBridge rule
* Set target as ECS task definition

---

## ✅ 15. Run sidecar container with ECS

**Q:** How do I run a logging or monitoring sidecar with my app?
**A:** Add both containers in the same task definition.

**🔧 Fix:**

* Ensure shared volumes if needed
* Use `dependsOn` for startup order

---

## ✅ 16. Attach static IP to ECS task

**Q:** How do I assign static IPs to ECS tasks?
**A:** Use **Elastic IP + ENI** in `awsvpc` mode.

---

## ✅ 17. Debugging task crash loop

**Q:** My task crashes immediately after start. How to debug?
**A:** Use CloudWatch Logs and `docker inspect`.

---

## ✅ 18. Expose ECS service on HTTPS

**Q:** How do I expose my ECS service using HTTPS?
**A:** Use **ALB + ACM SSL certs + HTTPS listener**.

---

## ✅ 19. Task fails due to platform version

**Q:** Why does my task only work on platform version 1.4.0?
**A:** Newer features (e.g., secrets) require latest platform.

---

## ✅ 20. Switch from EC2 to Fargate

**Q:** How do I migrate ECS EC2 workload to Fargate?
**A:** Update task definitions & services to Fargate launch type.

---

## ✅ 21. Secure S3 access for ECS task

**Q:** How can ECS task access specific S3 bucket securely?
**A:** Use **task role** with limited S3 IAM policy.

---

## ✅ 22. ECS service fails after scaling

**Q:** Why does scaling my ECS service break it?
**A:** Likely stateful app or DB connection limit.

---

## ✅ 23. ECS task drains during instance termination

**Q:** How do I gracefully stop tasks on EC2 termination?
**A:** Use **ECS lifecycle hooks + Lambda** to call `drain`.

---

## ✅ 24. Tasks not stopping after deregister

**Q:** Why do tasks stay RUNNING after I deregister a service?
**A:** Manually launched tasks won’t auto-stop.

---

## ✅ 25. ECS Task takes long to start

**Q:** Why is task launch time too slow?
**A:** Image pull from ECR or subnet capacity.

---

## ✅ 26. How to roll back ECS deployment

**Q:** My latest ECS deployment failed. How do I roll back?
**A:** Re-deploy previous task definition revision.

---

## ✅ 27. ECS Fargate: high cost issue

**Q:** My ECS bill is high. Why?
**A:** Overprovisioned CPU/Memory in Fargate tasks.

---

## ✅ 28. Scale ECS with SQS queue depth

**Q:** How do I scale ECS tasks with number of messages in SQS?
**A:** Use **CloudWatch metric + target tracking policy**.

---

## ✅ 29. ECS task IAM vs instance IAM role

**Q:** What’s the difference between task role and instance role?
**A:** Task role applies to containers; instance role is for host.

---

## ✅ 30. ECS Container health checks

**Q:** How to set container-level health checks in ECS?
**A:** Define `healthCheck` in container definition (command, interval).
