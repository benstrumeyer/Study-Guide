# Infrastructure as Code and Seeing What's Happening

> **Reproducibility meets visibility**: codify every resource so the infrastructure can be re-created from scratch, then instrument it so you always know whether it's healthy.

**Tier:** Advanced  ·  **Lesson handle:** Define the rung-6 stack (VPC, ASG, ALB) entirely as code, deploy it from scratch in a clean account, intentionally drift it in the console, detect the drift, and wire a CloudWatch alarm plus dashboard that proves the system is healthy.

---

## Intuition

Imagine you are a city's chief engineer. You have been running the same bridge for ten years. Every year a contractor patches a cable here, adds a guardrail there, and no one writes it down. Now a flood destroys the bridge. Can you rebuild it? Not without a complete set of engineering drawings — and the drawings you have are from ten years ago and no longer match what's standing.

Infrastructure as Code (IaC) is the discipline of *being the drawings*. Every resource — the VPC, the subnets, the load balancer, the Auto Scaling Group — exists first as a file in version control, and the console is merely a window to verify what the file already describes. If the bridge (your stack) is ever destroyed, you run one command and rebuild it identically. If someone patches a cable directly in the console, your drawings are now out of date — that gap is called **drift**, and detecting it is the first act of operational discipline.

Observability is the complementary discipline: even when the bridge is standing perfectly, you need gauges and cameras to know whether traffic is flowing, whether a cable's tension is anomalous, and whether a failure is developing. CloudWatch metrics, logs, alarms, and dashboards are those gauges. AWS X-Ray is the camera that follows a single car's path across the entire bridge, span by span.

Together, IaC and observability are what convert "a pile of hand-clicked AWS resources" into "a system a team can operate safely."

---

## What's actually happening

### The declarative desired-state model

Every major IaC tool — CloudFormation, Terraform, CDK — shares the same core contract: you describe the **desired state** of your infrastructure declaratively, and the tool is responsible for computing the difference between that desired state and the current real state, then issuing the API calls to close the gap.

This is the opposite of imperative scripting. A bash script that calls `aws ec2 run-instances` will create a second instance every time you run it. A CloudFormation template that declares one EC2 instance will refuse to create a second one if one already exists — it will instead compare properties and update only what changed.

The desired-state engine has three phases every time you deploy:

1. **Plan / preview** — compute what would change (CloudFormation change sets, `terraform plan`, `cdk diff`).
2. **Apply** — issue the API calls to reach desired state.
3. **Record** — store a record of what was deployed so the next diff has a baseline (CloudFormation's stack state, Terraform's state file, CDK's cloud assembly).

### CloudFormation: stacks as atomic units of change

CloudFormation is the AWS-native declarative engine. A **stack** is a named collection of AWS resources that are created, updated, and deleted together. You submit a template (YAML or JSON), CloudFormation parses it, builds a dependency graph, and issues the API calls in topological order — subnets before route tables, security groups before instances.

**Change sets** are the plan step made explicit. Before executing an update, you create a change set — a preview of which resources will be added, modified, or replaced. Replacement is the dangerous word: CloudFormation distinguishes between an update that modifies a resource in-place (no interruption, or brief interruption) and one that requires destroying and recreating it (replacement). A change set tells you which one you are facing before you commit.

As of late 2025, AWS introduced **drift-aware change sets** that combine drift detection and change set execution in a single operation — they compare the template against the actual live state and can revert drift as part of an update deployment, rather than requiring a separate remediation step.

**Idempotency** is built into CloudFormation stacks. Running `aws cloudformation deploy` on a stack that is already in its desired state produces no changes and succeeds immediately. This is the property that makes IaC safe to run in CI/CD pipelines without guards.

### The three IaC tools: choosing your weapon

**CloudFormation** is the lowest-level AWS-native option. Every AWS service supports it on day one (or close). Its templates can be verbose — a moderately complex stack runs to hundreds of lines of YAML — but it has no external state management problem (state lives in AWS, not in a file you have to protect), and the drift detection and stack events model is mature.

**Terraform** uses its own declarative language (HCL) and maintains a separate state file. Its key advantages are provider-agnosticism (use the same tool for AWS, GCP, Azure, and dozens of SaaS providers) and a very large ecosystem of published modules. As of 2025, Terraform holds roughly 65% market share by job postings. Its main operational liability is that the state file is the source of truth and must be stored remotely (in S3 + DynamoDB for AWS teams) and protected carefully — a corrupted or stale state file is a serious incident.

**AWS CDK** (Cloud Development Kit) is a framework that lets you write infrastructure in a general-purpose programming language (TypeScript, Python, Java, C#, Go) and synthesizes CloudFormation templates from that code. CDK's L2 and L3 constructs are the killer feature: rather than writing 200 lines of CloudFormation YAML to configure a VPC with sensible defaults, you call `new ec2.Vpc(this, 'MyVpc', { maxAzs: 3 })` and the construct fills in best-practice subnets, route tables, NAT gateways, and internet gateways automatically. CDK inherits CloudFormation's state management and drift detection, which means no state file to manage. The tradeoff: it only works for AWS, and deploys are 2–3× slower than raw CloudFormation because the synthesis and CloudFormation execution are separate steps. In March 2026, CDK Mixins shipped, further widening CDK's abstraction advantage for AWS-native teams. CDKTF (CDK for Terraform) was deprecated by HashiCorp in 2025, eliminating what had been a theoretical "best of both worlds" path.

For this lesson, the workflow examples use CloudFormation directly (no CDK synthesis step, no external state file), because it is the lowest common denominator — understanding it makes CDK and Terraform easier to reason about, not harder.

### Drift: when reality diverges from the template

Drift occurs when someone modifies a resource outside of the IaC tool — editing a security group rule in the console, manually resizing an instance, or running a one-off CLI command. The resource now has a different state than the template describes. The next deployment may silently overwrite the manual change, or worse, it may leave the stack in a state where some resources match the template and others don't.

CloudFormation drift detection scans all resources in a stack, compares live property values to the template, and reports each resource as `IN_SYNC` or `DRIFTED`. For drifted resources, it shows the exact property-level difference: which property changed, expected value, and actual value. With drift-aware change sets (late 2025), you can choose to reconcile the drift as part of your next deployment rather than running a separate remediation step.

The correct operational response to detected drift is not always "revert to template." Sometimes the manual change was correct and the template needs updating. The important discipline is that drift is *visible* and *acknowledged* — not silently accumulating.

```mermaid
flowchart TD
    A[Template in version control] -->|deploy| B[Live AWS resources: IN_SYNC]
    B -->|someone edits in console| C[Live state diverges from template]
    C -->|detect-stack-drift| D{Compare live vs template}
    D -->|no differences| B
    D -->|DRIFTED| E[Choose a resolution]
    E -->|revert the manual change| B
    E -->|update the template to match| A
    E -->|drift-aware change set reconciles it| A
```

**Drift is a gap that must be closed one of two ways — revert the console change or update the template — never left to accumulate silently.**

### The observability triad: metrics, logs, traces

Observability is the property of a system that lets you answer questions about its internal state by examining its external outputs. The three canonical signal types each answer different questions:

**Metrics** answer "how much, how many, how fast — over time?" They are numeric time-series: CPU utilization, request count, p99 latency, queue depth. CloudWatch Metrics stores these as time-series data. Metrics are cheap to collect, cheap to store, and fast to alarm on.

**Logs** answer "what exactly happened at this moment?" They are textual records of discrete events. CloudWatch Logs ingests log streams from EC2 (via the CloudWatch agent), Lambda (automatic), ECS, and many managed services. The critical modern discipline is **structured logging** — emitting logs as JSON rather than free-text strings so that CloudWatch Logs Insights can query them with SQL-like syntax and metric filters can extract numeric fields automatically.

**Traces** answer "which path did this specific request take through my system, and where did it spend its time?" AWS X-Ray instruments requests at the entry point, propagates a trace ID through downstream service calls (Lambda invocations, HTTP calls, DynamoDB operations, SQS messages), and stitches the segments into a waterfall diagram. A trace shows you: this HTTP request arrived at the ALB, hit Lambda function A (12 ms), called DynamoDB (47 ms), called Lambda function B (8 ms), and returned in total 94 ms — with the DynamoDB call as the obvious bottleneck.

```mermaid
sequenceDiagram
    participant Client
    participant ALB
    participant LambdaA as Lambda Function A
    participant DynamoDB
    participant LambdaB as Lambda Function B

    Client->>ALB: HTTP request (trace ID injected)
    ALB->>LambdaA: invoke (12 ms)
    LambdaA->>DynamoDB: query (47 ms)
    DynamoDB-->>LambdaA: result
    LambdaA->>LambdaB: invoke (8 ms)
    LambdaB-->>LambdaA: result
    LambdaA-->>ALB: response
    ALB-->>Client: 94 ms total
```

**X-Ray stitches every hop into one waterfall, making the DynamoDB call the obvious bottleneck in an otherwise opaque 94 ms request.**

All three signals are necessary. Metrics tell you *that* p99 latency spiked. Logs tell you *which* requests errored. Traces tell you *where* in the call chain the time went.

### CloudWatch mechanics

**CloudWatch Metrics** — every AWS service emits a set of predefined metrics automatically (EC2 CPUUtilization, ALB RequestCount, RDS DatabaseConnections). You can also emit custom metrics via the `PutMetricData` API or via the Embedded Metric Format (EMF). EMF is the modern approach: you emit a specially structured JSON object to stdout (in Lambda) or to a log group, and CloudWatch Logs extracts the metric automatically without a separate API call or additional IAM permissions (only `logs:PutLogEvents` required).

**CloudWatch Alarms** — a state machine (OK / ALARM / INSUFFICIENT_DATA) that evaluates a metric against a threshold over a time window. When the alarm transitions to ALARM state, it can notify an SNS topic, trigger an Auto Scaling action, or stop/start an EC2 instance. Alarms evaluate on missing data in configurable ways: `breaching` (conservative, treats missing data as bad), `notBreaching` (optimistic), `ignore` (hold the last state), `missing` (set to INSUFFICIENT_DATA). Choosing `breaching` for availability metrics and `ignore` for latency metrics under low traffic is a common pattern.

**CloudWatch Logs Insights** — a query language for log data. Queries run against a log group (or multiple groups) and can extract fields from JSON logs, filter, aggregate, and sort. Useful for post-incident investigation and for building dashboards from log-derived data.

**Metric filters** — rules attached to a log group that scan each new log event with a pattern (text string or JSON field comparison) and increment a CloudWatch metric when the pattern matches. The canonical use case: count the occurrences of `"ERROR"` in your application logs and alarm when the count exceeds a threshold.

**CloudWatch Dashboards** — shareable, JSON-defined collections of widgets (time series, alarms, number, log query results). Dashboards defined in code (as CloudFormation resources or CDK constructs) are version-controlled alongside the infrastructure they describe.

### X-Ray and distributed tracing

X-Ray traces a request by injecting a trace ID header (`X-Amzn-Trace-Id`) at the entry point and propagating it through all downstream calls. The SDK — available for Node.js, Python, Java, Go, .NET, and Ruby — wraps HTTP clients, AWS SDK calls, and SQL drivers to automatically record timing for each hop. In Lambda, tracing can be enabled with a single configuration flag (`TracingConfig: Active`) without code changes to capture the Lambda invocation itself; adding the X-Ray SDK to function code captures the downstream calls within the function.

X-Ray groups requests into **service maps** — a visual graph where nodes are services (Lambda functions, DynamoDB tables, external HTTP endpoints) and edges show call volume and latency distributions. This is the fastest way to find a degraded downstream dependency during an incident.

A production-grade sampling strategy matters: tracing every request is expensive. X-Ray's default sampling rule (1 request per second plus 5% of additional requests) is a reasonable starting point, but custom sampling rules let you increase the sample rate for specific paths (your payment flow, for example) and reduce it for health checks.

### Tagging as the backbone of cost and operations

AWS resources support up to 50 user-defined tags (key-value pairs). Tags serve three distinct purposes that compound each other:

1. **Cost allocation** — tags activated in the Billing console appear as dimensions in Cost Explorer, enabling you to see spend by environment, team, application, and cost center.
2. **Operational queries** — the Resource Groups & Tag Editor console lets you query "show me all resources tagged `env=prod`" across all services and regions. During an incident, this is how you find every component of a system without maintaining a manual inventory.
3. **IAM policy conditions** — policies can require `aws:RequestTag` or `aws:ResourceTag` conditions, enabling attribute-based access control (ABAC): "developers can stop instances tagged with `team=their-team` but nothing else."

A minimal mandatory tag set for most organizations:
- `env` — `prod`, `staging`, `dev`
- `app` — the application or service name
- `team` — the owning team (for cost chargeback and paging)
- `managed-by` — `cloudformation`, `terraform`, or `cdk` (to surface manually created orphan resources)

Tags are most useful when they are **mandatory and enforced**, not aspirational. AWS Config's `required-tags` managed rule flags non-compliant resources. SCPs (covered in rung 8) can prevent resource creation that lacks required tags.

---

## The workflow (copy this)

This workflow assumes you already have the VPC, ASG, and ALB running (from rung 6). You will codify them as a CloudFormation template, deploy it to a clean stack, drift it, detect the drift, and add observability.

**Prerequisites:** AWS CLI configured with credentials that have `cloudformation:*`, `ec2:*`, `elasticloadbalancing:*`, `autoscaling:*`, `cloudwatch:*`, `logs:*`, and `xray:*` permissions. A terminal with the AWS CLI (v2) installed.

### Step 1 — Write the stack template

Create a file `stack.yaml`. At minimum it must declare:
- A VPC with two public and two private subnets across two AZs
- An Internet Gateway and route tables
- A security group for the ALB (inbound 80/443 from 0.0.0.0/0)
- A security group for the EC2 instances (inbound 80 from the ALB security group only)
- An Application Load Balancer with a listener and target group
- A launch template for your EC2 instances
- An Auto Scaling Group referencing the launch template and target group

Tag every resource with at least `env`, `app`, and `managed-by: cloudformation`.

```mermaid
graph TD
    Internet((Internet)) --> IGW[Internet Gateway]
    IGW --- VPC

    subgraph VPC["VPC 10.0.0.0/16"]
        PS1[Public Subnet 1]
        PS2[Public Subnet 2]
        ALB[Application Load Balancer]
        TG[Target Group]
        ASG[Auto Scaling Group]
    end

    PS1 --- ALB
    PS2 --- ALB
    ALBSG["ALB Security Group (80/443 from 0.0.0.0/0)"] -.protects.-> ALB
    InstSG["Instance Security Group (80 from ALB SG only)"] -.protects.-> ASG
    ALB -->|forwards to| TG
    TG -.registers.-> ASG
```

**Traffic enters through the Internet Gateway and is filtered by two layered security groups — instances are reachable only through the ALB, never directly from the internet.**

### Step 2 — Preview with a change set before first deploy

```bash
# Validate the template locally first
aws cloudformation validate-template --template-body file://stack.yaml

# Create a change set for a new stack (CREATE type)
aws cloudformation create-change-set \
  --stack-name rung6-stack \
  --template-body file://stack.yaml \
  --change-set-name initial-deploy \
  --change-set-type CREATE \
  --capabilities CAPABILITY_IAM

# Wait for the change set to finish computing
aws cloudformation wait change-set-create-complete \
  --stack-name rung6-stack \
  --change-set-name initial-deploy

# Review what will be created
aws cloudformation describe-change-set \
  --stack-name rung6-stack \
  --change-set-name initial-deploy \
  --query 'Changes[*].ResourceChange.{Action:Action,Resource:ResourceType,LogicalId:LogicalResourceId}'
```

Read the change set output. Every resource should show `Action: Add`. If you see `Action: Remove` on a first deploy, something is wrong.

### Step 3 — Execute the change set

```bash
aws cloudformation execute-change-set \
  --stack-name rung6-stack \
  --change-set-name initial-deploy

# Follow the stack events in real time
aws cloudformation describe-stack-events \
  --stack-name rung6-stack \
  --query 'StackEvents[*].{Time:Timestamp,Resource:LogicalResourceId,Status:ResourceStatus,Reason:ResourceStatusReason}' \
  --output table
```

Wait for the stack to reach `CREATE_COMPLETE`. This is the baseline — reality now matches the template.

### Step 4 — Intentionally introduce drift

In the AWS console, navigate to EC2 → Security Groups, find the ALB security group created by the stack, and manually add an inbound rule: port 8080 from 0.0.0.0/0. Do not touch the template. You have now made a change that the template does not know about.

### Step 5 — Detect the drift

```bash
# Initiate drift detection on the entire stack
aws cloudformation detect-stack-drift \
  --stack-name rung6-stack

# The detection runs asynchronously. Poll for completion:
aws cloudformation describe-stack-drift-detection-status \
  --stack-drift-detection-id <id-from-above-command>

# Once DETECTION_COMPLETE, see which resources drifted
aws cloudformation describe-stack-resource-drifts \
  --stack-name rung6-stack \
  --stack-resource-drift-status-filters DRIFTED
```

You should see the ALB security group listed as `DRIFTED` with a `PropertyDifferences` entry showing the added port-8080 rule. The `ExpectedValue` is your template's security group rules; the `ActualValue` includes the extra rule.

**Resolution options:**
- **Revert the manual change** in the console (remove the rule) — appropriate if the change was a mistake.
- **Update the template** to add the rule intentionally — appropriate if the change was correct and needs to be permanent.
- **Use a drift-aware change set** (if you want to reconcile automatically): create a change set with `--use-previous-template` and let CloudFormation revert the drift as part of the next deployment.

### Step 6 — Add a CloudWatch alarm

Add the following to `stack.yaml` (in the `Resources` section):

```yaml
ALBUnhealthyHostAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: !Sub "${AWS::StackName}-unhealthy-hosts"
    AlarmDescription: "At least one target is unhealthy in the ALB target group"
    Namespace: AWS/ApplicationELB
    MetricName: UnHealthyHostCount
    Dimensions:
      - Name: LoadBalancer
        Value: !GetAtt ApplicationLoadBalancer.LoadBalancerFullName
      - Name: TargetGroup
        Value: !GetAtt TargetGroup.TargetGroupFullName
    Statistic: Maximum
    Period: 60
    EvaluationPeriods: 2
    Threshold: 0
    ComparisonOperator: GreaterThanThreshold
    TreatMissingData: notBreaching
    AlarmActions:
      - !Ref OpsAlertTopic

OpsAlertTopic:
  Type: AWS::SNS::Topic
  Properties:
    TopicName: !Sub "${AWS::StackName}-ops-alerts"
    Tags:
      - Key: env
        Value: prod
      - Key: managed-by
        Value: cloudformation
```

The alarm fires if the `UnHealthyHostCount` metric is greater than 0 for two consecutive one-minute periods. `TreatMissingData: notBreaching` prevents false alarms when there is no ALB traffic yet.

### Step 7 — Add a CloudWatch dashboard

```yaml
OperationalDashboard:
  Type: AWS::CloudWatch::Dashboard
  Properties:
    DashboardName: !Sub "${AWS::StackName}-ops"
    DashboardBody: !Sub |
      {
        "widgets": [
          {
            "type": "metric",
            "properties": {
              "title": "ALB Request Count",
              "metrics": [
                ["AWS/ApplicationELB", "RequestCount",
                 "LoadBalancer", "${ApplicationLoadBalancer.LoadBalancerFullName}"]
              ],
              "period": 60,
              "stat": "Sum",
              "view": "timeSeries"
            }
          },
          {
            "type": "metric",
            "properties": {
              "title": "ALB Target Response Time (p99)",
              "metrics": [
                ["AWS/ApplicationELB", "TargetResponseTime",
                 "LoadBalancer", "${ApplicationLoadBalancer.LoadBalancerFullName}",
                 {"stat": "p99"}]
              ],
              "period": 60,
              "view": "timeSeries"
            }
          },
          {
            "type": "metric",
            "properties": {
              "title": "Unhealthy Host Count",
              "metrics": [
                ["AWS/ApplicationELB", "UnHealthyHostCount",
                 "LoadBalancer", "${ApplicationLoadBalancer.LoadBalancerFullName}",
                 "TargetGroup", "${TargetGroup.TargetGroupFullName}"]
              ],
              "period": 60,
              "stat": "Maximum",
              "view": "timeSeries"
            }
          },
          {
            "type": "alarm",
            "properties": {
              "title": "Active Alarms",
              "alarms": [
                "${ALBUnhealthyHostAlarm.Arn}"
              ]
            }
          }
        ]
      }
```

### Step 8 — Deploy the updated stack

```bash
aws cloudformation create-change-set \
  --stack-name rung6-stack \
  --template-body file://stack.yaml \
  --change-set-name add-observability \
  --change-set-type UPDATE

aws cloudformation wait change-set-create-complete \
  --stack-name rung6-stack \
  --change-set-name add-observability

aws cloudformation describe-change-set \
  --stack-name rung6-stack \
  --change-set-name add-observability \
  --query 'Changes[*].ResourceChange.{Action:Action,Resource:ResourceType}'

aws cloudformation execute-change-set \
  --stack-name rung6-stack \
  --change-set-name add-observability
```

Navigate to CloudWatch → Dashboards → `rung6-stack-ops` to see your dashboard live.

### Step 9 — Enable X-Ray on the application layer

If your instances run a web application, install the X-Ray daemon on each instance (it listens on UDP port 2000 and forwards segments to the X-Ray service). For Lambda functions, set `TracingConfig: Mode: Active` in the CloudFormation resource definition — no agent needed. Once traces are flowing, navigate to CloudWatch → X-Ray traces → Service map to see the request path.

### Step 10 — Verify the full loop

1. Send a few HTTP requests to the ALB DNS name.
2. Confirm that `RequestCount` is rising on the dashboard.
3. Manually stop one EC2 instance.
4. Confirm the `UnHealthyHostCount` alarm transitions to ALARM state within 2 minutes.
5. Restart the instance.
6. Confirm the alarm returns to OK state.

This is the proof: the system detects its own health failures through instrumentation, and the infrastructure that defines those alarms lives in version control alongside the infrastructure being monitored.

---

## Produce the artifact

Below is a skeleton CloudFormation template for the rung-6 stack with observability wired in. Fill in the AMI ID, your key pair name, and your certificate ARN. The structure is complete; the values marked `<FILL IN>` are account-specific.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Rung 6 stack — VPC, ASG, ALB with CloudWatch observability (Rung 7)"

Parameters:
  Env:
    Type: String
    Default: dev
    AllowedValues: [dev, staging, prod]
  AmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
  InstanceType:
    Type: String
    Default: t3.micro

Mappings:
  EnvConfig:
    dev:
      MinSize: "1"
      MaxSize: "2"
      DesiredCapacity: "1"
    prod:
      MinSize: "2"
      MaxSize: "6"
      DesiredCapacity: "2"

Resources:

  # ── Networking ────────────────────────────────────────────────────────────
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  IGWAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: !Select [0, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-1"
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.2.0/24
      AvailabilityZone: !Select [1, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-2"
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn: IGWAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  PublicSubnet1RouteAssoc:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet1
      RouteTableId: !Ref PublicRouteTable

  PublicSubnet2RouteAssoc:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet2
      RouteTableId: !Ref PublicRouteTable

  # ── Security Groups ───────────────────────────────────────────────────────
  ALBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow HTTP from internet to ALB
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow HTTP from ALB only
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          SourceSecurityGroupId: !Ref ALBSecurityGroup
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  # ── Load Balancer ─────────────────────────────────────────────────────────
  ApplicationLoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: !Sub "${AWS::StackName}-alb"
      Scheme: internet-facing
      Type: application
      Subnets:
        - !Ref PublicSubnet1
        - !Ref PublicSubnet2
      SecurityGroups:
        - !Ref ALBSecurityGroup
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  TargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: !Sub "${AWS::StackName}-tg"
      Port: 80
      Protocol: HTTP
      VpcId: !Ref VPC
      TargetType: instance
      HealthCheckPath: /health
      HealthCheckIntervalSeconds: 30
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 3
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  ALBListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref ApplicationLoadBalancer
      Port: 80
      Protocol: HTTP
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref TargetGroup

  # ── Auto Scaling ──────────────────────────────────────────────────────────
  InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
        - arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles:
        - !Ref InstanceRole

  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      LaunchTemplateName: !Sub "${AWS::StackName}-lt"
      LaunchTemplateData:
        ImageId: !Ref AmiId
        InstanceType: !Ref InstanceType
        IamInstanceProfile:
          Arn: !GetAtt InstanceProfile.Arn
        SecurityGroupIds:
          - !Ref InstanceSecurityGroup
        UserData:
          Fn::Base64: !Sub |
            #!/bin/bash
            yum update -y
            yum install -y amazon-cloudwatch-agent aws-xray-daemon
            # Start a minimal HTTP server for health checks
            yum install -y python3
            python3 -m http.server 80 &
            # Start X-Ray daemon
            /usr/bin/xray -o -n ${AWS::Region} &

  AutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      AutoScalingGroupName: !Sub "${AWS::StackName}-asg"
      LaunchTemplate:
        LaunchTemplateId: !Ref LaunchTemplate
        Version: !GetAtt LaunchTemplate.LatestVersionNumber
      MinSize: !FindInMap [EnvConfig, !Ref Env, MinSize]
      MaxSize: !FindInMap [EnvConfig, !Ref Env, MaxSize]
      DesiredCapacity: !FindInMap [EnvConfig, !Ref Env, DesiredCapacity]
      VPCZoneIdentifier:
        - !Ref PublicSubnet1
        - !Ref PublicSubnet2
      TargetGroupARNs:
        - !Ref TargetGroup
      HealthCheckType: ELB
      HealthCheckGracePeriod: 300
      Tags:
        - Key: env
          Value: !Ref Env
          PropagateAtLaunch: true
        - Key: managed-by
          Value: cloudformation
          PropagateAtLaunch: true

  # ── Observability ─────────────────────────────────────────────────────────
  OpsAlertTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: !Sub "${AWS::StackName}-ops-alerts"
      Tags:
        - Key: env
          Value: !Ref Env
        - Key: managed-by
          Value: cloudformation

  ALBUnhealthyHostAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-unhealthy-hosts"
      AlarmDescription: "One or more ALB targets are unhealthy"
      Namespace: AWS/ApplicationELB
      MetricName: UnHealthyHostCount
      Dimensions:
        - Name: LoadBalancer
          Value: !GetAtt ApplicationLoadBalancer.LoadBalancerFullName
        - Name: TargetGroup
          Value: !GetAtt TargetGroup.TargetGroupFullName
      Statistic: Maximum
      Period: 60
      EvaluationPeriods: 2
      Threshold: 0
      ComparisonOperator: GreaterThanThreshold
      TreatMissingData: notBreaching
      AlarmActions:
        - !Ref OpsAlertTopic
      OKActions:
        - !Ref OpsAlertTopic

  ALBHighLatencyAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-high-latency"
      AlarmDescription: "ALB p99 response time exceeds 2 seconds"
      Namespace: AWS/ApplicationELB
      MetricName: TargetResponseTime
      Dimensions:
        - Name: LoadBalancer
          Value: !GetAtt ApplicationLoadBalancer.LoadBalancerFullName
      ExtendedStatistic: p99
      Period: 300
      EvaluationPeriods: 3
      Threshold: 2
      ComparisonOperator: GreaterThanThreshold
      TreatMissingData: ignore
      AlarmActions:
        - !Ref OpsAlertTopic

  ApplicationLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/app/${AWS::StackName}"
      RetentionInDays: 30
      Tags:
        env: !Ref Env
        managed-by: cloudformation

  ErrorMetricFilter:
    Type: AWS::Logs::MetricFilter
    Properties:
      LogGroupName: !Ref ApplicationLogGroup
      FilterPattern: '{ $.level = "ERROR" }'
      MetricTransformations:
        - MetricName: !Sub "${AWS::StackName}-application-errors"
          MetricNamespace: !Sub "App/${AWS::StackName}"
          MetricValue: "1"
          DefaultValue: 0

  ApplicationErrorAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-application-errors"
      AlarmDescription: "Application error rate elevated"
      Namespace: !Sub "App/${AWS::StackName}"
      MetricName: !Sub "${AWS::StackName}-application-errors"
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 5
      Threshold: 10
      ComparisonOperator: GreaterThanOrEqualToThreshold
      TreatMissingData: notBreaching
      AlarmActions:
        - !Ref OpsAlertTopic

  OperationalDashboard:
    Type: AWS::CloudWatch::Dashboard
    Properties:
      DashboardName: !Sub "${AWS::StackName}-ops"
      DashboardBody: !Sub |
        {
          "widgets": [
            {
              "type": "metric", "x": 0, "y": 0, "width": 12, "height": 6,
              "properties": {
                "title": "ALB Request Count (1m sum)",
                "metrics": [["AWS/ApplicationELB","RequestCount",
                  "LoadBalancer","${ApplicationLoadBalancer.LoadBalancerFullName}"]],
                "period": 60, "stat": "Sum", "view": "timeSeries"
              }
            },
            {
              "type": "metric", "x": 12, "y": 0, "width": 12, "height": 6,
              "properties": {
                "title": "ALB Target Response Time — p50 / p99",
                "metrics": [
                  ["AWS/ApplicationELB","TargetResponseTime",
                    "LoadBalancer","${ApplicationLoadBalancer.LoadBalancerFullName}",
                    {"stat":"p50","label":"p50"}],
                  ["...","TargetResponseTime",
                    "LoadBalancer","${ApplicationLoadBalancer.LoadBalancerFullName}",
                    {"stat":"p99","label":"p99"}]
                ],
                "period": 60, "view": "timeSeries"
              }
            },
            {
              "type": "metric", "x": 0, "y": 6, "width": 8, "height": 6,
              "properties": {
                "title": "Unhealthy Host Count",
                "metrics": [["AWS/ApplicationELB","UnHealthyHostCount",
                  "LoadBalancer","${ApplicationLoadBalancer.LoadBalancerFullName}",
                  "TargetGroup","${TargetGroup.TargetGroupFullName}"]],
                "period": 60, "stat": "Maximum", "view": "timeSeries"
              }
            },
            {
              "type": "metric", "x": 8, "y": 6, "width": 8, "height": 6,
              "properties": {
                "title": "ASG Instance Count",
                "metrics": [["AWS/AutoScaling","GroupInServiceInstances",
                  "AutoScalingGroupName","${AutoScalingGroup}"]],
                "period": 60, "stat": "Average", "view": "timeSeries"
              }
            },
            {
              "type": "alarm", "x": 16, "y": 6, "width": 8, "height": 6,
              "properties": {
                "title": "Alarm Status",
                "alarms": [
                  "${ALBUnhealthyHostAlarm.Arn}",
                  "${ALBHighLatencyAlarm.Arn}",
                  "${ApplicationErrorAlarm.Arn}"
                ]
              }
            }
          ]
        }

Outputs:
  ALBDnsName:
    Description: "DNS name of the Application Load Balancer"
    Value: !GetAtt ApplicationLoadBalancer.DNSName
    Export:
      Name: !Sub "${AWS::StackName}-alb-dns"

  DashboardUrl:
    Description: "CloudWatch dashboard URL"
    Value: !Sub "https://${AWS::Region}.console.aws.amazon.com/cloudwatch/home#dashboards:name=${AWS::StackName}-ops"
```

To deploy:
```bash
aws cloudformation deploy \
  --template-file stack.yaml \
  --stack-name rung6-stack \
  --parameter-overrides Env=dev \
  --capabilities CAPABILITY_IAM \
  --tags env=dev app=rung6-demo managed-by=cloudformation
```

The `aws cloudformation deploy` command is a convenience wrapper: it creates a change set, waits for it to compute, executes it, and waits for completion — suitable for CI/CD pipelines.

---

## Pitfalls

**Pitfall 1 — Treating the console as the source of truth**

The most common anti-pattern: you deploy a CloudFormation stack, then "just quickly" fix something in the console. The template is now wrong. The next deployment silently reverts your fix. The fix: treat the console as read-only for stack-managed resources. All changes go through the template.

**Pitfall 2 — Drift accumulating silently for months**

Drift detection is not automatic by default. If no one runs `detect-stack-drift`, drift accumulates silently for months and is only discovered when a deployment behaves unexpectedly. The fix: schedule drift detection to run daily (AWS EventBridge + Lambda, or use AWS Config's `cloudformation-stack-drift-detection-check` managed rule).

**Pitfall 3 — Alarms with `TreatMissingData: breaching` on sparse metrics**

If your ALB has zero traffic (a dev environment at night), metrics like `TargetResponseTime` have no data points. An alarm with `TreatMissingData: breaching` will fire at night and page your on-call engineer. Use `notBreaching` for availability metrics where you expect data to always exist, and `ignore` or `missing` for latency and throughput metrics that naturally go to zero under no load.

**Pitfall 4 — CloudWatch Alarms firing on a single data point**

An alarm that evaluates over 1 period with EvaluationPeriods = 1 is very noisy — a single 1-minute spike in unhealthy hosts fires it. Use `EvaluationPeriods: 2` or `3` to require consecutive out-of-range observations before firing, and `DatapointsToAlarm: 2` for more nuanced "2 out of 3 periods" evaluation semantics.

**Pitfall 5 — Logging free-text strings instead of structured JSON**

A log line like `ERROR: database connection failed for user 12345` is impossible to query efficiently. CloudWatch Logs Insights cannot extract the user ID or count occurrences by error type from free text without complex regex. The fix: log JSON. `{"level":"ERROR","message":"database connection failed","userId":"12345","durationMs":342}` is immediately queryable with `filter level = "ERROR" | stats count(*) by userId`.

**Pitfall 6 — Stack updates that trigger resource replacement without a change set review**

Some CloudFormation updates require replacing the resource rather than modifying it in place. Changing an RDS instance's storage type, or a subnet's CIDR block, or an ASG's launch template immutable field will cause CloudFormation to delete and recreate the resource. Without reviewing the change set first, you can accidentally destroy a database. Always review the change set and look for `Replacement: true` before executing.

**Pitfall 7 — X-Ray trace IDs not propagated between services**

X-Ray only produces a connected service map if the trace ID header (`X-Amzn-Trace-Id`) is forwarded through every hop. ALB and Lambda do this automatically. EC2 applications using the X-Ray SDK do it automatically if you use the SDK-wrapped HTTP client. But if you make a raw HTTP call (curl, bare requests library, fetch) you will lose the trace at that hop. The fix: use the X-Ray SDK's wrapper for all outbound HTTP calls, or in Lambda, rely on the X-Ray SDK's automatic patching of the AWS SDK and common HTTP libraries.

**Pitfall 8 — Forgetting to activate cost allocation tags in Billing**

Tags exist on resources from day one, but they do not appear in Cost Explorer until you explicitly activate them as cost allocation tags in the Billing and Cost Management console. Activation can take up to 24 hours to propagate. The fix: activate your standard tag keys (env, app, team) on day one of account setup, not after you realize you can't break down costs by team.

**Pitfall 9 — One monolithic stack for an entire application**

A single CloudFormation stack with 200 resources creates two problems. First, CloudFormation has a limit of 500 resources per stack. Second, any update to any resource can potentially affect any other resource in the stack — a stack rollback on a failed deployment can take down unrelated resources. The fix: split stacks by lifecycle and blast radius. Networking (VPC, subnets) changes rarely and should be a separate stack from compute (ASG, ALB), which changes frequently. Use CloudFormation exports and `Fn::ImportValue` or SSM Parameter Store to share ARNs and IDs between stacks.

---

## Terms used

- **Infrastructure as Code (IaC)** — the practice of defining and managing cloud infrastructure through version-controlled code files rather than manual console actions.
- **Stack** (CloudFormation) — a named collection of AWS resources managed as a single unit; resources in a stack are created, updated, and deleted together.
- **Desired state** — the infrastructure configuration as declared in a template; the IaC tool's job is to reconcile real-world state with desired state.
- **Change set** — a preview of the API changes CloudFormation will make to reach the desired state; must be reviewed before execution to catch unintended replacements.
- **Drift** — the condition where a live AWS resource's actual configuration differs from the configuration declared in the managing IaC template, typically caused by manual console changes.
- **Drift-aware change set** — a CloudFormation feature (launched late 2025) that combines drift detection with change set execution, allowing drift to be reverted as part of a deployment rather than as a separate step.
- **Idempotency** (in IaC) — the property that running a deployment against an already-correct stack produces no changes; safe to run repeatedly.
- **CloudFormation stack events** — the ordered log of API calls and status transitions that CloudFormation emits while creating or updating a stack; the primary diagnostic tool for failed deployments.
- **AWS CDK** — Cloud Development Kit; a framework that generates CloudFormation templates from general-purpose programming languages using typed constructs (L1/L2/L3).
- **L2 construct** (CDK) — a high-level CDK abstraction that fills in AWS best-practice defaults for a resource category (e.g., `ec2.Vpc` creates subnets, route tables, and NAT gateways automatically).
- **Terraform state file** — a JSON file that records the current known state of all Terraform-managed resources; the source of truth for what Terraform believes is deployed.
- **CloudWatch Metrics** — time-series numeric data about AWS resources and applications; the foundation for alarms and dashboards.
- **CloudWatch Alarm** — a state machine (OK/ALARM/INSUFFICIENT_DATA) that monitors a metric and triggers actions when a threshold is crossed.
- **CloudWatch Logs** — the AWS managed log storage and query service; log groups contain log streams, which contain individual log events.
- **CloudWatch Logs Insights** — a SQL-like query language for log data stored in CloudWatch Logs.
- **Metric filter** — a rule on a CloudWatch log group that extracts a numeric metric from log event text patterns.
- **Embedded Metric Format (EMF)** — a JSON specification that allows applications to embed metric definitions inside log lines; CloudWatch Logs extracts the metrics automatically without a separate `PutMetricData` call.
- **CloudWatch Dashboard** — a configurable, shareable display of metrics, alarms, and log queries; definable as a CloudFormation resource for version-controlled observability.
- **AWS X-Ray** — the AWS distributed tracing service; records timing for each service-to-service call in a request path and stitches segments into a trace waterfall.
- **Trace** (X-Ray) — a complete record of a single request's path through a system, composed of segments (one per service) and subsegments (one per downstream call within a service).
- **Service map** (X-Ray) — a visual graph of services and their call relationships, with latency percentiles and error rates shown on each edge.
- **Observability triad** — the three canonical signal types: metrics (how much/how many), logs (what happened), and traces (where did this request go).
- **Structured logging** — the practice of emitting log lines as JSON objects with consistent field names, enabling machine-readable parsing, filtering, and metric extraction.
- **Cost allocation tag** — an AWS resource tag that has been activated in the Billing console so that it appears as a dimension in Cost Explorer and cost reports.
- **TreatMissingData** — a CloudWatch Alarm configuration option that controls how the alarm behaves when no data points exist in an evaluation period; options are `breaching`, `notBreaching`, `ignore`, and `missing`.
- **`CAPABILITY_IAM`** — a CloudFormation deployment flag that explicitly acknowledges that the template creates or modifies IAM resources; required to prevent accidental privilege escalation.

---

## Going deeper

**What to practice:**

1. **CDK version of this stack** — rewrite `stack.yaml` as a CDK TypeScript app using `ec2.Vpc`, `elbv2.ApplicationLoadBalancer`, and `autoscaling.AutoScalingGroup` L2 constructs. Notice how much less YAML-equivalent code you write, and notice what `cdk diff` shows versus `aws cloudformation describe-change-set`.
2. **Terraform equivalent** — rewrite the same stack in Terraform HCL using the `aws` provider. Set up an S3 backend for remote state and a DynamoDB table for state locking. Run `terraform plan` and compare the output to a CloudFormation change set.
3. **Cross-stack references** — split the stack into a `networking` stack (VPC, subnets) and a `compute` stack (ASG, ALB, observability) that imports VPC outputs via `Fn::ImportValue`. Experience how stack dependency works.
4. **CloudWatch Logs Insights queries** — with structured JSON logs flowing into your log group, write queries that count errors per minute, find the slowest 5% of requests, and identify which user IDs appear most in error logs.
5. **X-Ray full path** — add the X-Ray SDK to a Lambda function that the ALB invokes, have that function call DynamoDB, and observe the trace waterfall in the X-Ray console.
6. **Automated drift remediation** — set up an EventBridge scheduled rule to run drift detection daily and send the results to an SNS topic for review.

**What to read:**

- AWS CloudFormation User Guide — especially the "Best practices" section and the "Resource attribute reference" for `DeletionPolicy` and `UpdateReplacePolicy`
- *AWS Well-Architected Framework* — Operational Excellence pillar; maps directly to this rung's concepts
- AWS Observability Best Practices guide at `aws-observability.github.io/observability-best-practices/`
- Terraform documentation on remote state and the S3 backend
- CDK Workshop at `cdkworkshop.com` for hands-on L2 construct experience

**Bridge to rung 8:**

The stacks and dashboards you built in this lesson live inside a single AWS account. As soon as you operate multiple accounts — a production account, a staging account, a security account — you need a governance layer that prevents any individual account's IAM policies from overriding organizational rules. Rung 8 introduces AWS Organizations, Service Control Policies (SCPs), and the precise multi-layer policy evaluation engine that decides every request across all accounts. The IaC discipline you just learned maps directly onto that rung: StackSets let you deploy a single CloudFormation template across dozens of accounts simultaneously, and the tagging strategy you defined here becomes enforceable at the organizational boundary via SCPs and AWS Config aggregators.
