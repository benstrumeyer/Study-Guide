
# Scaling Out: Load Balancers, Auto Scaling, and the Edge

> **Elastic self-healing capacity**: teach AWS how big your fleet should be, and it will grow, shrink, and repair itself — without dropping a single in-flight request.

**Tier:** Advanced  ·  **Lesson handle:** Put a multi-AZ Auto Scaling Group behind an ALB with health checks, drive load until it scales out, then terminate an instance and watch the ASG replace it and the ALB drain connections — all without dropping live traffic.

---

## Intuition

Picture a highway toll plaza. On a quiet Sunday morning two booths are open and traffic flows freely. Friday at 5 p.m., cars are backed up a kilometre; the plaza opens six more booths automatically, and the backup clears. An hour later, one booth attendant calls in sick — traffic shifts immediately to the remaining booths, and a replacement is called in. By midnight the extra booths are closed again and costs drop.

That is exactly what an AWS Auto Scaling Group (ASG) behind an Application Load Balancer (ALB) does. The ALB is the plaza entrance — it sees every arriving car (request), picks the least-loaded open booth (healthy instance), and sends the car there. The ASG is the plaza manager — watching booth utilisation, opening new booths when the queue grows, closing them when it shrinks, and calling in a replacement the moment a booth goes dark.

The analogy extends to geography. AWS Regions are cities, Availability Zones (AZs) are districts within the city. Spreading your toll plaza across three districts means that if one district floods (an AZ loses power), the other two absorb the load without the highway closing.

CloudFront and Route 53 sit further upstream. CloudFront is a network of thousands of roadside rest stops worldwide — it serves cached copies of common content so cars never have to drive all the way to the city. Route 53 is the GPS system that tells each driver which city entrance is fastest right now.

Together, these four services — ALB, ASG, CloudFront, Route 53 — form the canonical AWS pattern for running a web workload that survives instance failure, AZ failure, and demand spikes, all without waking anyone up at 3 a.m.

---

## What's actually happening

### Elastic Load Balancing: two tools, two OSI layers

AWS Elastic Load Balancing (ELB) is the umbrella brand. Under it live three distinct products; at Advanced level you work with two of them constantly.

**Application Load Balancer (ALB)** operates at Layer 7 — it reads the HTTP/HTTPS request before deciding where to send it. That means it can route on:

- **Host header** (`api.example.com` vs `www.example.com`)
- **Path** (`/api/*` to one target group, `/static/*` to another)
- **Query string or HTTP header values**
- **Source IP CIDR** (useful for internal vs public traffic)

The ALB terminates TLS, so your backend instances never see raw encrypted bytes — they receive plain HTTP on their private port. This simplifies certificate management enormously: one ACM certificate on the ALB covers all instances regardless of how many you run.

**Network Load Balancer (NLB)** operates at Layer 4 — it routes on TCP/UDP/TLS port numbers and source IP only, without inspecting application content. Because it never parses HTTP, it is orders of magnitude faster (sub-millisecond latency at millions of requests per second) and preserves the client's source IP natively. Use NLB when you need extreme throughput, static Elastic IP addresses on the load balancer (useful for firewall allowlisting), or non-HTTP protocols (game servers, IoT, gRPC over TCP).

For the majority of web application workloads the answer is ALB.

#### Listeners and target groups

An **ALB listener** is a process that checks for connection requests on a protocol/port combination — most commonly HTTPS/443 and HTTP/80. A listener has an ordered list of **rules**. Each rule says: if the request matches this condition, forward to this target group (or redirect, or return a fixed response).

A **target group** is a logical pool of destinations. Targets can be EC2 instances, ECS tasks, Lambda functions, or IP addresses. The ALB performs health checks against each target in the group independently. A target that fails health checks is removed from rotation; it receives no new requests until it passes again. This is the foundational isolation mechanism — a crashed instance is invisible to users within seconds of failing its first health check.

Crucially, one ALB can have many target groups, and a single target group can hold instances in multiple AZs. Cross-zone load balancing (enabled by default on ALB) distributes traffic evenly across all healthy targets regardless of which AZ they live in.

### Auto Scaling Groups: desired state for your fleet

An **Auto Scaling Group** is a declaration of intent: "I want between *min* and *max* instances of this configuration, targeting *desired* at steady state." EC2 Auto Scaling reconciles reality toward that declaration continuously.

#### Launch templates

A **launch template** is the immutable blueprint for each new instance the ASG creates. It specifies:

- AMI ID (your golden image)
- Instance type (or a list of types for mixed-instances groups)
- IAM instance profile
- Security groups
- User data script (bootstraps the application on first boot)
- EBS volume configuration
- Network settings (subnet, public IP assignment)

Launch templates replaced the older Launch Configurations. Unlike configurations, templates are versioned — you can update to a new AMI, set it as the default version, and trigger an **instance refresh** to roll out the new image across the fleet in batches, with automatic rollback if health checks degrade beyond a configured threshold.

#### Scaling policies

Four mechanisms govern how the ASG moves toward capacity targets:

**Target tracking** is the default recommendation for most workloads. You pick a metric and a target value — for example "keep average CPU at 50%" or "keep ALBRequestCountPerTarget at 1000 requests per target" — and the ASG writes and manages the underlying CloudWatch alarms for you. It scales out aggressively (to not drop load) and scales in conservatively (to avoid thrashing). This is the right starting point for 90% of services.

**Step scaling** fires when a CloudWatch alarm crosses a threshold and applies a specified adjustment. You can define multiple steps: at CPU > 60% add 1 instance, at CPU > 80% add 3 instances. Step scaling gives you finer control when target tracking cannot express your metric shape, but you take on alarm management yourself.

**Scheduled scaling** changes desired capacity on a cron schedule. Use it for predictable traffic patterns: scale to 10 instances at 08:00 Monday–Friday, scale back to 2 at 20:00.

**Predictive scaling** uses machine learning to analyse your historical load patterns and proactively add capacity *before* the demand arrives. It works well for workloads with regular daily or weekly cycles and solves the latency problem inherent in reactive scaling: by the time a reactive policy has fired, launched an instance, and bootstrapped your application, the spike may already be receding.

#### Health checks: two layers, both mandatory

The ASG performs its own health checks and optionally delegates to the load balancer. Understanding the difference matters.

**EC2 health checks** (always active): the ASG watches the EC2 system status check and instance status check. If an instance fails either for a sustained period, the ASG marks it unhealthy, terminates it, and launches a replacement in the same AZ. This catches hardware failure, kernel panics, and networking problems at the hypervisor level.

**ELB health checks** (opt-in, strongly recommended): the ALB periodically sends an HTTP request to a dedicated health endpoint on each target (e.g., `GET /healthz`). Your application returns 200 if it is ready to serve traffic. If it returns anything else — or times out — the ALB removes the target from rotation. If you configure the ASG to respect ELB health checks, it will also terminate and replace an instance that the ALB has declared unhealthy, even if the EC2 status checks are clean. This catches application-level failures: deadlocked thread pools, exhausted database connections, corrupt application state — things the hypervisor cannot see.

Always enable ELB health checks on your ASG for production workloads. The combination of both layers means the system responds to a much wider class of failures automatically.

#### The scale-in lifecycle and connection draining

When the ASG decides to terminate an instance — either from a scale-in event or a health failure — it does not pull the network cable immediately. The process:

1. The ASG instructs the ALB to deregister the instance from its target group.
2. The ALB enters a **deregistration delay** (default 300 seconds, configurable from 0 to 3600). During this window, the instance receives no new connections but existing in-flight requests are allowed to complete.
3. After the delay expires, the ALB considers the target fully drained.
4. The ASG proceeds to terminate the EC2 instance.

```mermaid
sequenceDiagram
    participant ASG
    participant ALB
    participant Instance

    ASG->>ALB: Deregister instance from target group
    Note over ALB,Instance: Deregistration delay (default 300s)<br/>no new connections, in-flight requests finish
    ALB->>Instance: (existing requests complete)
    ALB-->>ASG: Target fully drained
    ASG->>Instance: Terminate EC2 instance
```

**The ALB finishes draining in-flight requests before the ASG kills the instance — that's why a healthy scale-in is invisible to users.**

This is connection draining (or "deregistration delay" in ALB terminology). It is the reason a healthy scale-in event appears seamless to users. Tune the deregistration delay to match your longest expected request duration — 30–60 seconds for typical APIs, longer for applications with slow streaming responses or large file uploads.

**Lifecycle hooks** extend this: you can pause an instance in a `Terminating:Wait` state for up to two hours — long enough to drain a custom queue, flush a write-back cache, or emit a final metric snapshot — before the instance is actually terminated.

### Statelessness: the precondition for all of this to work

Before you can put multiple instances behind a load balancer, you must solve state. If instance A holds a user's session in local memory and the ALB routes the user's next request to instance B, the user appears logged out. There are two naive solutions and one correct one.

**Sticky sessions (avoid for new systems):** The ALB can bind a user to a specific instance via a session cookie. The user always goes to the same booth. This defeats load balancing — a single slow instance becomes a bottleneck — and it means that when that instance terminates, the user's session is gone anyway.

**Correct approach: externalise all state.** Stateless instances are replaceable. Session state goes in ElastiCache (Redis). Database writes go to RDS/Aurora. File uploads go directly to S3 via presigned URLs. The instance itself holds no data that cannot be reconstructed by any other instance. An ASG can then terminate and replace an instance without the user noticing, because every instance can serve every request equally.

This is the mandatory prerequisite for scaling out. If your application is not stateless, fix that first. The rest of this lesson assumes it is.

### Multi-AZ spread: tolerating an AZ failure

Configure your ASG with subnets in at least two (preferably three) AZs. The ASG automatically balances instances across the configured AZs — if you have three AZs and desired capacity is 6, you get 2 instances per AZ.

When an entire AZ becomes unavailable:
- The ALB stops routing to targets in the failed AZ immediately (those targets fail their health checks).
- The ASG detects that its instances in the failed AZ are unreachable and launches replacements in the surviving AZs.
- Within a few minutes the full desired capacity is running in the surviving AZs, serving 100% of traffic.

This is the baseline resilience posture for a single-region service. Note the important nuance: **the ASG's desired capacity does not automatically increase when an AZ fails**. If desired is 6 (2 per AZ) and one AZ vanishes, the ASG replaces the 2 lost instances in the remaining AZs, giving you 2 + 2 = 4 instances temporarily — potentially more load per instance. Size your instances and your minimum capacity with this in mind: your fleet at full AZ failure should still have enough headroom to handle peak load.

### CloudFront: the edge cache layer

**CloudFront** is AWS's globally distributed Content Delivery Network. It has 400+ edge locations (Points of Presence) worldwide, plus a second tier of Regional Edge Caches that sit between the edge and your origin.

When a user in Tokyo requests `https://www.example.com/logo.png`, CloudFront:

1. Routes the DNS request via Anycast to the nearest edge location (Tokyo).
2. Checks its cache. On a hit, returns the object immediately — round-trip latency of ~5–15 ms instead of the 150 ms it would take to reach a US-East origin.
3. On a miss, fetches from the Regional Edge Cache or origin, caches the response, and returns it.

CloudFront sits in front of your ALB origin for static and cacheable content. For dynamic, personalised content, you can still use CloudFront as a TLS termination and DDoS-absorption layer even if cache hit rate is low — AWS Shield Standard is included free with every CloudFront distribution.

Key concepts:

- **Distribution**: the CloudFront endpoint for your site (e.g., `d1a2b3c4.cloudfront.net`). You ALIAS your custom domain to it in Route 53.
- **Origin**: where CloudFront fetches on a cache miss — your ALB, an S3 bucket, or any HTTP endpoint.
- **Cache behaviour**: rules that map URL path patterns to origins and cache settings. `/*.jpg` can go to S3; `/api/*` bypasses the cache and goes directly to the ALB.
- **Cache-Control headers**: CloudFront obeys standard HTTP caching semantics. Your origin sets `Cache-Control: max-age=86400` for assets, `Cache-Control: no-store` for API responses, and CloudFront behaves accordingly.
- **Origin Shield**: an optional centralised caching tier that reduces the number of cache-miss requests that hit your origin — useful when you have many edge locations all potentially missing the same object simultaneously after a cache expiry.

### Route 53: DNS-based global routing

**Route 53** is AWS's authoritative DNS service. Beyond simple A/CNAME records it provides routing policies that make DNS an active participant in traffic management:

- **Simple**: one or more IP addresses, no intelligence. The client picks randomly from multiple values.
- **Weighted**: split traffic between record sets by percentage. Use it for canary deployments — send 5% to the new version, 95% to the old one, widen gradually.
- **Latency-based**: Route 53 measures round-trip time from the user's resolver to each configured AWS Region and sends traffic to the lowest-latency Region. This is how you do multi-region active-active without building a custom routing layer.
- **Failover**: a primary record and a secondary record with associated health checks. If the primary health check fails, Route 53 automatically begins resolving to the secondary. This is the DNS-layer fallback for a disaster recovery setup.
- **Geolocation**: route based on the geographic location of the request origin — useful for data residency requirements or serving region-specific content.
- **Geoproximity**: like geolocation but with a bias dial — you can shift traffic boundaries toward or away from a Region.
- **Multivalue answer**: return up to eight healthy records; the client picks one. A basic client-side load balancing primitive.

**Alias records** are Route 53's superpower: they let you point an apex domain (`example.com`, not `www.example.com`) directly at an AWS resource — an ALB, CloudFront distribution, S3 website endpoint, or Global Accelerator — without a CNAME (which the DNS spec forbids at the zone apex). Alias records are resolved internally by Route 53, do not incur per-query charges for the alias resolution, and automatically follow IP address changes to the target resource.

---

## The workflow (copy this)

This procedure builds the canonical ALB + ASG setup, drives load to observe scale-out, and then validates self-healing by terminating an instance manually.

**Prerequisites**: VPC with subnets in at least two AZs, an AMI with your application already baked in (or a user data script that installs it on boot), a security group for instances (port 80 inbound from the ALB's security group), and an ALB security group (port 443/80 inbound from 0.0.0.0/0).

---

### Step 1: Create the ALB and target group

```bash
# Create the ALB
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name my-app-alb \
  --subnets subnet-aaa subnet-bbb subnet-ccc \
  --security-groups sg-alb-xxxx \
  --scheme internet-facing \
  --type application \
  --query 'LoadBalancers[0].LoadBalancerArn' \
  --output text)

# Create the target group (HTTP health check on /healthz)
TG_ARN=$(aws elbv2 create-target-group \
  --name my-app-tg \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-xxxx \
  --health-check-path /healthz \
  --health-check-interval-seconds 15 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3 \
  --query 'TargetGroups[0].TargetGroupArn' \
  --output text)

# Add an HTTPS listener (with your ACM certificate)
aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTPS --port 443 \
  --certificates CertificateArn=arn:aws:acm:us-east-1:123456789012:certificate/xxxxx \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN

# Redirect HTTP to HTTPS
aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTP --port 80 \
  --default-actions \
    Type=redirect,RedirectConfig='{Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'
```

---

### Step 2: Create a launch template

```bash
aws ec2 create-launch-template \
  --launch-template-name my-app-lt \
  --version-description "v1-initial" \
  --launch-template-data '{
    "ImageId": "ami-0abcdef1234567890",
    "InstanceType": "t3.small",
    "IamInstanceProfile": {"Name": "my-app-instance-profile"},
    "SecurityGroupIds": ["sg-instances-xxxx"],
    "UserData": "'"$(base64 -w0 << 'EOF'
#!/bin/bash
# install and start your application here
yum install -y my-app
systemctl enable --now my-app
EOF
)"'",
    "TagSpecifications": [{
      "ResourceType": "instance",
      "Tags": [{"Key": "Name", "Value": "my-app"}]
    }]
  }'
```

---

### Step 3: Create the ASG

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name my-app-asg \
  --launch-template "LaunchTemplateName=my-app-lt,Version=\$Default" \
  --min-size 2 \
  --max-size 10 \
  --desired-capacity 2 \
  --target-group-arns $TG_ARN \
  --health-check-type ELB \
  --health-check-grace-period 120 \
  --vpc-zone-identifier "subnet-aaa,subnet-bbb,subnet-ccc"
```

`--health-check-grace-period 120` gives the application 120 seconds to finish booting before the ASG considers ALB health check results. Set this to at least your application's startup time.

---

### Step 4: Attach a target tracking scaling policy

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-app-asg \
  --policy-name cpu-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 50.0,
    "ScaleInCooldown": 300,
    "ScaleOutCooldown": 60
  }'
```

The asymmetric cooldowns are intentional: scale out quickly (60 s) when load arrives, scale in slowly (300 s) to avoid terminating instances prematurely.

---

### Step 5: Drive load to observe scale-out

From an EC2 instance or your laptop (install `wrk` or `hey`):

```bash
# hey: send 5000 concurrent requests for 120 seconds
hey -z 120s -c 500 https://my-app-alb-1234567890.us-east-1.elb.amazonaws.com/

# Watch in a separate terminal
watch -n 5 'aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names my-app-asg \
  --query "AutoScalingGroups[0].{Desired:DesiredCapacity,Min:MinSize,Max:MaxSize,Instances:length(Instances)}"'
```

Within 1–3 minutes you should see `Desired` and `Instances` increase as the target tracking policy responds to rising CPU.

Check the ALB metrics in CloudWatch — `TargetResponseTime` and `HTTPCode_Target_5XX_Count` should remain stable as new instances absorb load.

---

### Step 6: Validate self-healing by terminating an instance

```bash
# Grab one instance ID from the ASG
INSTANCE_ID=$(aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names my-app-asg \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId' \
  --output text)

# Terminate it (the ASG will replace it)
aws ec2 terminate-instances --instance-ids $INSTANCE_ID

# Watch the replacement
watch -n 5 'aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names my-app-asg \
  --query "AutoScalingGroups[0].Instances[*].{ID:InstanceId,State:LifecycleState,Health:HealthStatus}"'
```

Observe the sequence: the terminated instance transitions to `Terminating`, the ASG launches a new one (state `Pending`), then `Pending:Wait`, then `InService`. Meanwhile, the ALB has already stopped sending traffic to the dying instance as its health checks fail.

```mermaid
stateDiagram-v2
    [*] --> Pending: ASG launches replacement
    Pending --> PendingWait: health check grace period
    PendingWait --> InService: passes ELB health check
    InService --> Terminating: scale-in or health failure
    Terminating --> TerminatingWait: lifecycle hook (optional, up to 2h)
    TerminatingWait --> Terminated
    Terminating --> Terminated
    Terminated --> [*]

    state PendingWait: Pending:Wait
    state TerminatingWait: Terminating:Wait
```

**Every instance passes through explicit, observable lifecycle states — that's what lets you watch a replacement happen instead of just trusting it did.**

**While this is happening, keep the load test running.** Check the ALB's `RequestCount` metric — you should see no gap in successful responses. This is the core proof: the system absorbed an instance loss without dropping user traffic.

---

### Step 7: Set the deregistration delay (tune for your workload)

```bash
# For a fast API (30-second requests max), 60 seconds is plenty
aws elbv2 modify-target-group-attributes \
  --target-group-arn $TG_ARN \
  --attributes Key=deregistration_delay.timeout_seconds,Value=60
```

---

## Produce the artifact

The deliverable for this rung is a running AWS environment that demonstrates elastic, self-healing capacity under live load. Checklist:

### Architecture diagram (draw or describe)

```
Internet
   │
   ▼
[Route 53 Alias]
   │  (example.com → ALB DNS name)
   ▼
[ALB: HTTPS/443]────────────────────[HTTP→HTTPS redirect on :80]
   │
   │  Target Group (health check: GET /healthz → 200)
   ├──────────────────────────────────┐
   ▼                                  ▼
[EC2: us-east-1a]           [EC2: us-east-1b]
 instance i-aaa               instance i-bbb
   │                                  │
   └──────────┬───────────────────────┘
              │
         [Auto Scaling Group]
          min=2, max=10, desired=2
          Launch Template: my-app-lt
          Scaling: CPU target tracking @ 50%
          Health: ELB checks enabled
```

### Evidence of scale-out

Screenshot or CLI output showing:
- ASG `DesiredCapacity` increased from 2 to N during the load test
- New instances transitioned through `Pending → InService`
- ALB `RequestCount` remained continuous (no zeroes) during the event
- ALB `HTTPCode_Target_5XX_Count` stayed at zero (or baseline) during scale-out

### Evidence of self-healing

Screenshot or CLI output showing:
- Instance terminated manually
- ASG launched a replacement instance
- ALB health check for the terminated instance transitioned to `unused` during deregistration delay
- ALB `RequestCount` remained continuous throughout
- Replacement instance reached `InService` and began receiving traffic

### Optional: add CloudFront in front

```bash
aws cloudfront create-distribution \
  --distribution-config '{
    "Origins": {
      "Quantity": 1,
      "Items": [{
        "Id": "alb-origin",
        "DomainName": "<your-alb-dns>.us-east-1.elb.amazonaws.com",
        "CustomOriginConfig": {
          "HTTPSPort": 443,
          "OriginProtocolPolicy": "https-only"
        }
      }]
    },
    "DefaultCacheBehavior": {
      "ViewerProtocolPolicy": "redirect-to-https",
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
      "TargetOriginId": "alb-origin",
      "ForwardedValues": {
        "QueryString": false,
        "Cookies": {"Forward": "none"}
      },
      "TrustedSigners": {"Enabled": false, "Quantity": 0},
      "MinTTL": 0
    },
    "Comment": "my-app CDN",
    "Enabled": true,
    "CallerReference": "my-app-2026-01"
  }'
```

Then point your Route 53 Alias record at the CloudFront distribution domain name rather than directly at the ALB.

---

## Pitfalls

### 1. Forgetting to enable ELB health checks on the ASG

**Symptom:** An instance whose application has crashed keeps receiving traffic because its EC2 status checks are clean. Users get 502 errors from the ALB for the percentage of requests that land on the dead instance.

**Fix:** Always set `--health-check-type ELB` on your ASG. EC2 health checks alone are insufficient for any application-level failure.

---

### 2. Health check grace period too short

**Symptom:** The ASG terminates new instances almost immediately after launch. The ASG activity log shows instances failing ELB health checks before the application finishes booting. You get a termination loop.

**Fix:** Set `--health-check-grace-period` to at least the time it takes for your application to be ready to serve its first request — including OS boot, application startup, and any database connection pool warmup. Measure it once; add a 50% buffer. A common mistake is leaving it at the default (300 s for EC2 checks, 0 s for ELB checks when you switch types) without accounting for a slow JVM startup.

---

### 3. Stateful application behind a stateless load balancer

**Symptom:** Users are randomly logged out; shopping carts disappear; in-progress form submissions fail. No errors in the ALB metrics — it's routing correctly. Application logs on specific instances show sessions that abruptly vanish.

**Fix:** Externalise all session state to ElastiCache/Redis before deploying behind an ASG. This is the hardest refactor to do after the fact and the most common reason scaling efforts get abandoned.

---

### 4. Deregistration delay longer than the scale-in cooldown

**Symptom:** Instances appear to linger in a `Terminating:Wait` state and your costs don't drop as fast as expected after load subsides. Worse, if you have lifecycle hooks stacked on top of deregistration delay, instances can sit idle for many minutes consuming billing hours.

**Fix:** Set the deregistration delay to the minimum value that safely drains your longest-lived connections. For an API with sub-5-second responses, 30–60 seconds is plenty. For a WebSocket service with long-lived connections, you need to explicitly close connections on the application side before relying on draining.

---

### 5. Scale-in removing instances from one AZ, leaving the fleet AZ-imbalanced

**Symptom:** After a scale-in event you have 4 instances in us-east-1a and 0 in us-east-1b. The fleet is no longer multi-AZ resilient.

**Fix:** EC2 Auto Scaling's default termination policy attempts to rebalance across AZs before removing instances. Verify your subnets are correctly listed in the ASG (`VPCZoneIdentifier`). Also enable **capacity rebalancing** if you use Spot Instances, which proactively replaces instances at elevated interruption risk before they are reclaimed.

---

### 6. Not setting a scale-in cooldown

**Symptom:** The ASG oscillates — scales out to 6, then back to 2, then out to 6 again — every few minutes. The instance churn itself generates CPU spikes that trigger more scale-out.

**Fix:** Set `ScaleInCooldown` in your target tracking policy (300 seconds is a conservative start). The cooldown prevents the ASG from taking additional scale-in actions while the fleet is still stabilising after the previous one.

---

### 7. CloudFront caching dynamic API responses

**Symptom:** Users see stale data. Two users see different prices for the same product. An admin deletes a record and it reappears. API responses are correct on the origin but wrong at the edge.

**Fix:** Set `Cache-Control: no-store, no-cache` on all API responses from your origin. Create a dedicated CloudFront cache behaviour for `/api/*` that uses the **CachingDisabled** managed cache policy. Never rely on the default cache policy for application paths.

---

### 8. ALB security group allows direct instance access

**Symptom:** A security researcher bypasses your WAF/CloudFront by directly hitting instance IPs. Your rate limiting and TLS policies are irrelevant.

**Fix:** The instance security group should only allow inbound on port 80 from the **ALB security group ID** — not from `0.0.0.0/0`. This is a mandatory pattern: instances are unreachable except through the load balancer.

---

## Terms used

- **Application Load Balancer (ALB):** An AWS load balancer that operates at Layer 7 (HTTP/HTTPS), capable of routing requests based on host, path, headers, and query strings. Terminates TLS.

- **Network Load Balancer (NLB):** An AWS load balancer that operates at Layer 4 (TCP/UDP/TLS). Extremely high throughput, sub-millisecond latency, static Elastic IPs, source IP preservation.

- **Listener:** A process on a load balancer that checks for incoming connections on a specified protocol and port. Contains an ordered set of routing rules.

- **Target group:** A logical pool of registered targets (EC2 instances, ECS tasks, Lambda functions, or IP addresses) that a load balancer routes requests to. Has its own health check configuration.

- **Auto Scaling Group (ASG):** An EC2 Auto Scaling resource that maintains a desired number of instances, replaces unhealthy ones, and adjusts capacity according to scaling policies.

- **Launch template:** A versioned, immutable specification of how to configure each instance the ASG launches — AMI, instance type, security groups, IAM profile, user data.

- **Target tracking scaling:** A scaling policy where you specify a metric and target value; the ASG manages the alarms and adjustments automatically to maintain that target.

- **Step scaling:** A scaling policy where specific CloudWatch alarm states trigger specific capacity adjustments, with multiple steps for different alarm magnitudes.

- **Predictive scaling:** A scaling policy that uses ML-based forecasts of historical load to schedule proactive capacity additions before demand arrives.

- **Health check grace period:** The number of seconds after a new instance enters `InService` during which the ASG ignores ELB health check failures — giving the application time to start.

- **Deregistration delay:** The window (default 300 s, configurable 0–3600 s) during which an ALB allows in-flight requests on a deregistering target to complete before marking it `unused`. This is connection draining.

- **Lifecycle hook:** A pause inserted into the ASG launch or termination flow, during which you can run custom logic (drain a queue, take a snapshot) before the lifecycle event proceeds.

- **Instance refresh:** An ASG-managed rolling replacement of all instances to a new launch template version, with configurable batch size and automatic rollback on health check failure.

- **Cross-zone load balancing:** ALB feature (on by default) that distributes traffic evenly across all healthy targets in all configured AZs, regardless of the number of instances per AZ.

- **Stateless application:** An application instance that holds no user-specific state locally. All session and persistent state is externalised. Statelessness is the prerequisite for horizontal scaling.

- **CloudFront:** AWS's globally distributed CDN. Caches content at 400+ edge locations worldwide. Reduces latency and shields origins from direct request volume.

- **CloudFront distribution:** The CloudFront configuration entity representing one website or API endpoint. Has a `*.cloudfront.net` domain; typically aliased via Route 53.

- **Cache behaviour:** A rule within a CloudFront distribution that maps a URL path pattern to an origin and a set of cache settings.

- **Route 53:** AWS's authoritative DNS service, supporting advanced routing policies: weighted, latency-based, failover, geolocation, geoproximity, and multivalue.

- **Alias record:** A Route 53 record type that points a domain (including zone apex) to an AWS resource (ALB, CloudFront, S3) by internal resolution — no CNAME indirection, no per-query alias resolution charge.

- **Latency-based routing (Route 53):** Routes each DNS query to the AWS Region that provides the lowest latency from the requesting resolver's location.

- **Failover routing (Route 53):** Routes traffic to a primary record; switches automatically to a secondary record when the primary's health check fails.

---

## Going deeper

**Read next:**

- *AWS Well-Architected Framework — Reliability Pillar*: the official AWS guidance on failure management patterns. Pay particular attention to the sections on workload architecture and change management.
- *EC2 Auto Scaling User Guide — Instance lifecycle*: the full state machine for instance launch, termination, standby, and refresh — including lifecycle hooks.
- *Elastic Load Balancing — Access logs*: enable access logs to S3 and run Athena queries on them. This is where you verify your health check tuning and find slow upstream responses before users notice.
- *CloudFront Developer Guide — Cache key and origin request settings*: the Cache Policy and Origin Request Policy model replaced the older per-distribution forwarding settings; understand it before building production distributions.
- *Route 53 — Health checks and DNS failover*: practice configuring a failover pair end-to-end, and understand the TTL/propagation interaction that determines how quickly DNS-layer failover takes effect.

**Practice:**

1. Replace the target tracking policy with a step scaling policy. Compare how the two feel differently during a load spike: observe the delay in step scaling's response vs. target tracking's aggressiveness.
2. Deploy a second version of your application, create a new launch template version, and perform an instance refresh. Watch the rolling replacement happen with zero traffic disruption.
3. Put CloudFront in front of your ALB. Use CloudFront's real-time logs (Kinesis Data Streams) to see cache hit/miss ratios per path. Tune your `Cache-Control` headers until static assets achieve > 90% hit rate.
4. Create a Route 53 weighted record splitting 90% / 10% traffic between two target groups. This is the foundational pattern for canary deployments.

**Bridge to rung 7 — Infrastructure as Code and Observability:**

You have now built a real multi-AZ, self-healing system by hand. The problem is you cannot reproduce it reliably, and you cannot tell what it is doing at 3 a.m. Rung 7 solves both: CloudFormation (or Terraform) makes the entire architecture above a text file you can version-control and replay in any Region, and CloudWatch metrics, alarms, and dashboards give you the eyes to know whether the system is healthy before your users do.
