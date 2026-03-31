# AWS cloud architecture

* AWS cloud architecture is built on 
	* foundation of managed services and design principles that 
	* enable high availability, scalability, and security. 

----

# Core Architectural Concepts

* AWS Well-Architected Framework is the standard guide for evaluating and improving cloud designs. 
* It is based on six pillars: 

	* Operational Excellence: 
		* Automating changes and responding to events to support development.
	* Security: 
		* Protecting data and systems through integrated controls at every layer.
	* Reliability: 
		* Designing for failure and ensuring the system can recover from disruptions.
	* Performance Efficiency: 
		* Using computing resources efficiently to meet requirements.
	* Cost Optimization: 
		* Avoiding unneeded costs and aligning expenses with business value.
	* Sustainability: 
		* Minimizing the environmental impact of running cloud workloads. 

----

# Essential AWS Services 

Most architectures rely on these primary service categories:

| Category | Key Services | Description |
|---|---|---|
| Compute | EC2[](https://aws.amazon.com/), Lambda[](https://aws.amazon.com/what-is/) | Virtual servers (EC2) and event-driven serverless functions (Lambda). |
| Storage | S3, EBS | Scalable object storage (S3) and block storage volumes for EC2 (EBS). |
| Networking | VPC, Route 53 | Private virtual networks (VPC) and highly available Domain Name System (DNS). |
| Databases | RDS, DynamoDB | Managed relational databases (RDS) and high-performance NoSQL (DynamoDB). |
| Management | IAM, CloudWatch | Identity/permission management (IAM) and monitoring/observability (CloudWatch). |

----

# Key Design Principles

* Scalability & Elasticity: 
	* Automatically adjusting resources up or down based on demand to handle traffic spikes.
* Loosely Coupled Architecture: 
	* Using services like SQS (queuing) to decouple components so they can fail or scale independently.
* Infrastructure as Code (IaC): 
	* Using tools like AWS CloudFormation to define and deploy entire environments through code for consistency. 

----

# Reference Architecture (Web Application)

---
graph TD
    User((User)) --> Route53[Route 53: DNS]
    Route53 --> CF[CloudFront: CDN / Cache]
    CF --> ALB[Application Load Balancer]

    subgraph VPC [VPC - Virtual Private Cloud]
        subgraph Public_Subnet [Public Subnet]
            ALB
        end

        subgraph Private_Subnet_App [Private Subnet: App Tier]
            ASG[Auto Scaling Group]
            ASG --> EC2_1[EC2 Instance]
            ASG --> EC2_2[EC2 Instance]
        end

        subgraph Private_Subnet_DB [Private Subnet: Data Tier]
            RDS[(RDS: Database)]
        end
    end

    EC2_1 --> RDS
    EC2_2 --> RDS
    EC2_1 -.-> S3[S3: Object Storage]
---

Key Components and Concepts:
--
* 1. VPC (Virtual Private Cloud): 
	* Your logically isolated section of the AWS Cloud. 
	* It provides full control over your networking environment.
* 2. Public vs. Private Subnets:
	* Public: Hosts the Load Balancer (exposed to the internet).
	* Private: Hosts your App Servers (EC2) and Databases (RDS). 
		* They have no public IP addresses, making them unreachable from the direct internet—a critical security layer.
* 3. ALB (Application Load Balancer): 
	* Acts as the single point of contact for clients. 
	* It distributes incoming application traffic across multiple targets, such as EC2 instances.
* 4. Auto Scaling Group (ASG): 
	* Automatically adds or removes EC2 instances based on traffic demand (Elasticity), ensuring you only pay for what you use.
* 5. Multi-AZ (High Availability): 
	* By deploying resources across multiple Availability Zones (separate physical data centers), 
	* your application remains online even if one data center suffers a complete power or network failure.
* 6. S3 (Simple Storage Service): 
	* Used for durable, low-cost storage of static assets like images, videos, or backups, offloading the burden from your app servers.

Why this matters:
--
* Decoupling: If the database goes down, the web tier can still serve cached content.
* Security: Databases are "hidden" in the deepest layer.
* Cost: You scale horizontally (adding small servers) instead of vertically (buying one massive, expensive server).

----

# ECS, ECR and EKS


These three services form the core of the AWS Container Ecosystem. 
While they all deal with containers, they serve different architectural needs.

1. ECR: Elastic Container Registry
--
* The "Storage" for your Containers.
* Before you can run a container, you need a place to store its image (the blueprint).

* What it is: 
	* A fully managed Docker container registry 
		* (like Docker Hub, but private and hosted on AWS).
* Key Concept: 
	* It is the repository where you 
		* push your images from your CI/CD pipeline and 
		* pull them when deploying to ECS or EKS.
* Integration: 
	* It integrates natively with IAM, 
		* allowing you to control exactly which users or services can access specific container images.

2. ECS: Elastic Container Service
--
* The "AWS-Native" Orchestrator.
* If you want to run containers on AWS with the least amount of "heavy lifting," this is the choice.

* What it is: 
	* A highly scalable, high-performance container management service designed specifically for the AWS ecosystem.
* Key Concepts:
	* Task Definition: 
		* A JSON file that describes your container (CPU, memory, ports).
	* Service: 
		* Keeps a specified number of "Tasks" running simultaneously.
	* Fargate vs. EC2: 
		* You can run ECS on 
			* EC2 instances (you manage the servers) or 
			* Fargate (Serverless—AWS manages the servers for you).
* Best for: 
	* Teams who want a simple, powerful way to run containers that "just works" with other AWS services (like IAM, CloudWatch, and ALB) without learning complex third-party tools.


3. EKS: Elastic Kubernetes Service
--
* The "Open-Standard" Orchestrator.
* uses Kubernetes (K8s), this is the managed version provided by AWS.

* What it is: 
	* A managed service that makes it easy to run Kubernetes on AWS without needing to install, operate, and maintain your own Kubernetes control plane.
* Key Concepts:
	* Control Plane: 
			* AWS manages the "brains" of Kubernetes (***API server***, ***etcd***) across multiple Availability Zones for high availability.
		* Nodes: 
			* The "worker" machines that run your containers. 
			* Like ECS, these can be EC2 or Fargate.
		* Portability: 
			* Since it uses standard Kubernetes, you can move your application from an on-premise K8s cluster or Google Cloud (GKE) to EKS with minimal changes.
* Best for: 
	* Organizations that need the massive flexibility of the Kubernetes ecosystem 
	* or want to avoid "cloud lock-in" by using open-source standards.

Summary Comparison Table
--
| Feature | ECR | ECS | EKS |
|---|---|---|---|
| Primary Role | Storage (Registry) | Orchestration (AWS-native) | Orchestration (Kubernetes) |
| Complexity | Low | Medium | High |
| Learning Curve | Minimal | Faster to learn | Steep (K8s knowledge req.) |
| Integration | High (with all AWS) | Deep (native AWS feel) | High (but via K8s drivers) |
| Portability | Universal | Low (AWS specific) | High (Any K8s environment) |

The Typical Workflow:
--
   1. Build your container image on your laptop or CI server.
   2. Push the image to ECR.
   3. Deploy that image to either ECS (for simplicity) or EKS (for K8s power) to run your application.

----

# AWS Fargate 

Fargate is often described as the "Serverless" engine for containers. 
It allows you to run containers without having to manage the underlying EC2 instances.

1. The Core Concept: "Container as a Service"
--
* In a traditional setup (EC2 launch type), you are responsible for the "cluster": 
	* picking instance sizes, 
	* updating the OS (patching), and 
	* scaling the number of servers.
* With Fargate, the unit of compute is the Container (Task/Pod) itself, not the server.
	* No EC2s to manage: 
		* You don't see or SSH into any servers.
	* Isolation by Design: 
		* Each Fargate task runs in its own dedicated kernel-isolated compute environment. 
		* It does not share CPU, memory, or ENI (Elastic Network Interface) with other tasks.

2. How it Works (The Workflow)
--
* 1. Package your application: 
	* Create a Docker image and push it to ECR.
* 2. Define your Resource Requirements: 
	* Instead of picking a "t3.medium" instance, 
		* you specify exactly how much vCPU and Memory your container needs 
		* (e.g., 0.5 vCPU and 2GB RAM).
* 3. Launch: 
	* AWS finds the capacity in its massive fleet, 
		* spins up the container, and 
		* manages the underlying infrastructure.
4. Pay-as-you-go: 
--
* You are billed per second for the vCPU and Memory resources consumed by your running task.

3. Key Technical Features
--
* Fargate Profiles (for EKS): 
	* Allows EKS to use Fargate to run Kubernetes pods. 
	* You define which pods should run on Fargate based on namespaces or labels.
* Networking (***awsvpc*** mode): 
	* Every Fargate task gets its own private IP address directly from your VPC subnet. 
	* This makes security groups and routing identical to how you handle EC2s.
* Storage:
	* Ephemeral: 
		* Each task gets a default amount of temporary storage (usually 20GB, expandable).
		* Persistent: 
			* You can mount Amazon EFS (Elastic File System) if your containers need to share or persist data.
	* Fargate Spot: 
		* Just like EC2 Spot, you can run fault-tolerant tasks at up to a 70% discount, with the caveat that AWS can reclaim the capacity with a 2-minute warning.

4. ECS vs. EKS on Fargate
--
| Feature | ECS on Fargate | EKS on Fargate |
|---|---|---|
| Simplicity | Extremely high. Define a Task and run it. | Moderate. Requires K8s manifests/charts. |
| Startup Time | Very fast (seconds). | Slightly slower due to K8s overhead. |
| Overhead | None. | Requires a "Fargate Profile" to map Pods. |
| Use Case | Microservices, Cron jobs, APIs. | K8s native apps, cross-cloud strategy. |

5. When to use Fargate (and when NOT to)
--
✅ Use Fargate if:

* You want to focus on building apps, not managing Linux servers/patching.
* Your workload is variable or unpredictable 
	* (Fargate scales instantly without waiting for EC2s to boot).
* You have low-to-medium scale where the operational cost of managing a cluster exceeds the slight premium of Fargate pricing.

❌ Stick to EC2 Launch Type if:

* You need extreme cost optimization at massive scale 
	* (reserved EC2 instances are generally cheaper than Fargate for 24/7 steady-state loads).
* You need specific hardware (GPUs for AI/ML or high-performance NVMe storage).
* You need deep customization of the underlying Docker daemon or OS kernel.


----

# Define a Fargate service

* To deploy a Fargate service, both Terraform and CloudFormation (CFN) require similar components: 
	* a Task Definition (what to run) and 
	* a Service (how many to run).
	
* Here is a simplified comparison for a basic Nginx container.

1. Terraform (HCL)
--
* Terraform is often preferred for 
	* its readability and 
	* ability to manage dependencies (like the IAM role) automatically.

* Define the Task (The "Blueprint")
---
resource "aws_ecs_task_definition" "app" {
  family                   = "my-fargate-app"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "256" # 0.25 vCPU
  memory                   = "512" # 0.5 GB

  container_definitions = jsonencode([{
    name  = "web-app"
    image = "nginx:latest" # You would replace this with your ECR URL
    portMappings = [{
      containerPort = 80
      hostPort      = 80
    }]
  }])
}
---

* Define the Service (The "Runner")
---
resource "aws_ecs_service" "main" {
  name            = "fargate-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = ["subnet-xxxxxx"]
    assign_public_ip = true
    security_groups  = ["sg-xxxxxx"]
  }
}
---

2. CloudFormation (YAML)
--
* CFN is the native AWS "Infrastructure as Code" service. 
	* It is more verbose but requires no external state management.
---
Resources:
  # Define the Task
  MyFargateTask:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: my-fargate-app
      NetworkMode: awsvpc
      RequiresCompatibilities:
        - FARGATE
      Cpu: "256"
      Memory: "512"
      ContainerDefinitions:
        - Name: web-app
          Image: nginx:latest
          PortMappings:
            - ContainerPort: 80

  # Define the Service
  MyFargateService:
    Type: AWS::ECS::Service
    Properties:
      ServiceName: fargate-service
      Cluster: !Ref MyECSCluster
      TaskDefinition: !Ref MyFargateTask
      DesiredCount: 2
      LaunchType: FARGATE
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: ENABLED
          Subnets:
            - subnet-xxxxxx
          SecurityGroups:
            - sg-xxxxxx
---

Key Differences in Implementation:
---
* Networking: 
	* In Fargate, you must use ***awsvpc*** network mode. 
	* This means your aws_ecs_service definition must explicitly include network_configuration (subnets and security groups).
* Execution Role: 
	* In a real-world scenario (not shown above for brevity), you would need an IAM Execution Role. 
		* This role allows Fargate to "pull" the image from ECR and send logs to CloudWatch.
* Dependencies: 
	* Terraform handles the creation of the Cluster, IAM Roles, and VPC in the same file easily. 
	* In CFN, you often use !Ref or !GetAtt to link these resources together.

The AWS CDK
--
	* If you find both of these too verbose, AWS has the CDK (Cloud Development Kit). 
		* It allows you to define Fargate services using Java, Python, or TypeScript. 
		* It generates the CloudFormation for you and can reduce 200 lines of YAML to just 15 lines of code.

----

# Add an ALB (Application Load Balancer)

* To add an ALB (Application Load Balancer) to your Fargate service, you need to link the Load Balancer's Target Group to the ECS Service. 
* The ALB handles the public traffic and forwards it to the private IP addresses of your Fargate tasks.

* Here is how you implement it in both formats.

1. Terraform (HCL)
--
* In Terraform, you define the ALB, a Listener (port 80), and a Target Group. 
* Then, you "attach" that Target Group inside the aws_ecs_service resource.

	* 1. Create the Load Balancer
	---
	resource "aws_lb" "main" {
	  name               = "fargate-alb"
	  load_balancer_type = "application"
	  subnets            = ["subnet-abc", "subnet-def"] # Must be Public Subnets
	  security_groups    = ["sg-alb-id"]
	}
	---

	* 2. Create the Target Group (where traffic goes)
	---
	resource "aws_lb_target_group" "app" {
	  name        = "fargate-tg"
	  port        = 80
	  protocol    = "HTTP"
	  vpc_id      = "vpc-123"
	  target_type = "ip" # MANDATORY for Fargate
	}
	---
	
	* 3. Create the Listener
	---
	resource "aws_lb_listener" "front_end" {
	  load_balancer_arn = aws_lb.main.arn
	  port              = "80"
	  protocol          = "HTTP"

	  default_action {
		type             = "forward"
		target_group_arn = aws_lb_target_group.app.arn
	  }
	}
	---

	* 4. Update the ECS Service to use the ALB
	---
	resource "aws_ecs_service" "main" {
	  # ... (other config)
	  load_balancer {
		target_group_arn = aws_lb_target_group.app.arn
		container_name   = "web-app"
		container_port   = 80
	  }
	}
	---


2. CloudFormation (YAML)
--
* In CloudFormation, the logic is identical but more explicit in its resource definitions.
---
Resources:
  # 1. The Load Balancer
  PublicALB:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Subnets: [subnet-abc, subnet-def]
      SecurityGroups: [sg-alb-id]

  # 2. The Target Group
  ALBTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      VpcId: vpc-123
      Port: 80
      Protocol: HTTP
      TargetType: ip # MANDATORY for Fargate
      HealthCheckPath: /

  # 3. The Listener
  ALBListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref PublicALB
      Port: 80
      Protocol: HTTP
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref ALBTargetGroup

  # 4. Link the Service to the Target Group
  MyFargateService:
    Type: AWS::ECS::Service
    Properties:
      # ... (other config)
      LoadBalancers:
        - ContainerName: web-app
          ContainerPort: 80
          TargetGroupArn: !Ref ALBTargetGroup
---

Critical "Gotchas" for ALB + Fargate:
--
* 1. target_type = "ip": 
	* Unlike EC2 where you can route to an Instance ID, Fargate requires routing via IP address because tasks are ephemeral and get their own ENIs.
* 2. Health Checks: Ensure your container application actually responds on the path defined (e.g., /). If the health check fails, the ALB will terminate and restart your Fargate tasks indefinitely.
* 3. Security Groups:
	* The ALB Security Group must allow Inbound 80/443 from 0.0.0.0/0.
		* The Fargate Security Group must allow Inbound 80 only from the ALB Security Group. This ensures no one can bypass the balancer.
* 4. Public vs Private: Usually, you put the ALB in Public Subnets and the Fargate Tasks in Private Subnets. This is the most secure architectural pattern.


----

# Amazon SQS (Simple Queue Service) 

* SQS is a fully managed message queuing service that 
	* allows you to decouple and scale microservices, distributed systems, and serverless applications.
	* Instead of Service A calling Service B directly (and failing if Service B is down), 
		* Service A sends a message to SQS. 
		* Service B then "polls" the queue and processes the message at its own pace.
		
1. Key Concepts
--
* Decoupling: 
	* If the receiver (consumer) is slow or offline, the sender (producer) can still send messages. 
		* They don't need to know about each other.
* Visibility Timeout: 
	* When a consumer picks up a message, SQS "hides" it from other consumers for a period (e.g., 30 seconds). 
		* If the consumer fails to delete the message (indicating success), it becomes visible again for another attempt.
* Dead Letter Queue (DLQ): 
	* If a message fails to be processed after several attempts (e.g., 5 times), 
		* SQS moves it to a DLQ for manual debugging.

2. Standard vs. FIFO Queues
--
| Feature | Standard Queue | FIFO Queue (First-In-First-Out) |
|---|---|---|
| Ordering | Best-effort (may arrive out of order) | Strict order (exactly as sent) |
| Delivery | At-least-once (may get duplicates) | Exactly-once (no duplicates) |
| Throughput | Nearly unlimited | Up to 3,000 messages/sec |
| Use Case | Scaling web traffic, batch uploads | Financial transactions, inventory updates |

3. Real-World Usage Examples
--
* A. Image/Video Processing (Asynchronous Work)
	* 1. User uploads a high-res video to an S3 bucket.
	* 2. Lambda A (Producer) puts a message in SQS saying "New video at [S3 Link]".
	* 3. EC2 Fleet (Consumers) pulls messages from SQS and starts transcoding the video.
	* 4. Benefit: If 1,000 users upload at once, the SQS queue grows, but the servers don't crash. 
		* They just process the queue one by one.

* B. Order Fulfillment (Reliability)
* 1. Checkout Service receives a payment.
* 2. It sends a message to a FIFO SQS Queue with the order details.
* 3. Shipping Service picks up the message to print the label.
* 4. Benefit: 
	* If the Shipping Service is under maintenance, the orders are safely stored in SQS and 
	* processed the moment the service comes back online.


4. Terraform Example (Standard Queue)
--
# 1. Create the SQS Queue
---
resource "aws_sqs_queue" "order_queue" {
  name                      = "customer-orders"
  delay_seconds             = 0
  max_message_size          = 262144 # 256 KB
  message_retention_seconds = 86400  # 1 day
  receive_wait_time_seconds = 10     # Long Polling
}
---

# 2. (Optional) Create a Dead Letter Queue
---
resource "aws_sqs_queue" "order_queue_dlq" {
  name = "customer-orders-dlq"
}
---

5. CloudFormation Example (FIFO Queue)
---
Resources:
  MyFifoQueue:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: "critical-transactions.fifo" # Must end in .fifo
      FifoQueue: true
      ContentBasedDeduplication: true
      VisibilityTimeout: 60
---

Long Polling
--
* Always set **ReceiveWaitTimeSeconds** to something greater than 0 (usually 20). 
	* This is called ***Long Polling***. 
	* It reduces costs by having SQS wait for a message to arrive before sending an empty response to your consumer.


----

# Trigger Lambda from SQS 

* To trigger a Lambda function from an SQS queue, you use an ***Event Source Mapping***. 
	* This is a managed poller that AWS runs for you: 
	* it reads messages from the queue and 
	* invokes your function synchronously with a batch of messages.
	
1. Terraform (HCL)
--
* In Terraform, you need three pieces: 
	* the Lambda function, 
	* the IAM Role (to allow Lambda to read from SQS), and 
	* the event_source_mapping.

# 1. The Lambda Function
---
resource "aws_lambda_function" "processor" {
  filename      = "function.zip"
  function_name = "sqs_processor"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
}
---

# 2. IAM Policy to allow Lambda to "talk" to SQS
---
resource "aws_iam_role_policy_attachment" "lambda_sqs_role" {
  role       = aws_iam_role.lambda_role.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaSQSQueueExecutionRole"
}
---

# 3. The Trigger (Event Source Mapping)
---
resource "aws_lambda_event_source_mapping" "sqs_trigger" {
  event_source_arn = aws_sqs_queue.my_queue.arn
  function_name    = aws_lambda_function.processor.arn
  batch_size       = 10 # Process up to 10 messages at once
}
---


2. CloudFormation (YAML)
--
* CloudFormation uses the AWS::Lambda::EventSourceMapping resource to link the two.

---
Resources:
  # 1. The Trigger
  SQSEventSourceMapping:
    Type: AWS::Lambda::EventSourceMapping
    Properties:
      BatchSize: 10
      EventSourceArn: !GetAtt MyQueue.Arn
      FunctionName: !Ref MyProcessorFunction
      Enabled: true

  # 2. The Processor Function
  MyProcessorFunction:
    Type: AWS::Lambda::Function
    Properties:
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Code:
        S3Bucket: my-code-bucket
        S3Key: function.zip
      Runtime: nodejs18.x
---


3. How the Integration Works (Pro Tips)
--
* Automatic Deletion: 
	* If your Lambda function finishes without errors, 
	* the SQS service automatically deletes the messages from the queue. 
	* You don't need to write code to delete them manually.
* Batch Failures: 
	* If your function throws an error, 
	* the entire batch returns to the queue.
* Modern Trick: 
	* You can enable ***ReportBatchItemFailures***. 
	* This allows your Lambda to tell SQS exactly which message failed 
	* so it only retries the bad one, not the whole batch.
* Visibility Timeout: 
	* Your SQS ***VisibilityTimeout*** should be at least 6 times the Timeout of your Lambda function. 
	* This prevents other instances of the Lambda from picking up the same message while the first one is still processing.
* Scaling: 
	* Lambda scales up automatically to handle high volumes in SQS. 
	* AWS will spin up more concurrent Lambda instances (up to your account limit) to drain the queue faster.

The Code Inside (Node.js Example)
--
* The event object will contain an array of Records.
---
exports.handler = async (event) => {
    for (const record of event.Records) {
        const body = JSON.parse(record.body);
        console.log("Processing message:", body);
        // Your logic here
    }
};
---

# SQS & SNS: the Fan-out pattern

* The ***Fan-out pattern*** is one of the most powerful architectural designs in AWS. 
* It allows you to send a single message to an SNS Topic 
* and have it automatically replicated to multiple SQS Queues (or Lambda functions, or Email).

1. Why use Fan-out?
--
* Imagine an E-commerce site:
* When an order is placed, you need to:
	* 1. Update Inventory.
	* 2. Send a Shipping request.
	* 3. Generate an Invoice.
* The Old Way: 
	* The web app calls three different services. 
	* If one fails, the app hangs.
* The Fan-out Way: 
	* The web app sends one message to SNS. 
	* SNS pushes that message to three different SQS queues. 
	* Each service processes its own queue independently.

2. Architecture Diagram
---
graph LR
    App[Producer App] --> SNS((SNS Topic))
    SNS --> SQS1[(SQS: Inventory)]
    SNS --> SQS2[(SQS: Shipping)]
    SNS --> SQS3[(SQS: Analytics)]
    
    SQS1 --> L1[Lambda 1]
    SQS2 --> L2[Lambda 2]
    SQS3 --> L3[Lambda 3]
---

3. Terraform Implementation (HCL)
--
* To make this work, you need the 
	* SNS Topic, 
	* the SQS Queues, and 
	* an SNS Subscription. 
* Crucially, you must give SNS permission to write to SQS.
---
# 1. Create the SNS Topic
resource "aws_sns_topic" "order_updates" {
  name = "order-updates-topic"
}

# 2. Create the SQS Queue
resource "aws_sqs_queue" "shipping_queue" {
  name = "shipping-service-queue"
}

# 3. Subscribe the SQS Queue to the SNS Topic (The Fan-out)
resource "aws_sns_topic_subscription" "shipping_subscription" {
  topic_arn = aws_sns_topic.order_updates.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.shipping_queue.arn
}

# 4. REQUIRED: Allow SNS to send messages to this SQS Queue
resource "aws_sqs_queue_policy" "sns_to_sqs" {
  queue_url = aws_sqs_queue.shipping_queue.id
  policy = jsonencode({
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "sns.amazonaws.com" }
      Action    = "sqs:SendMessage"
      Resource  = aws_sqs_queue.shipping_queue.arn
      Condition = {
        ArnEquals = { "aws:SourceArn" = aws_sns_topic.order_updates.arn }
      }
    }]
  })
}
---

4. CloudFormation Implementation (YAML)
---
Resources:
  # 1. The Topic
  OrderTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: "order-updates-topic"

  # 2. The Subscription
  ShippingSubscription:
    Type: AWS::SNS::Subscription
    Properties:
      TopicArn: !Ref OrderTopic
      Protocol: sqs
      Endpoint: !GetAtt ShippingQueue.Arn

  # 3. The Queue Policy (Crucial for SNS access)
  SQSQueuePolicy:
    Type: AWS::SQS::QueuePolicy
    Properties:
      Queues: [!Ref ShippingQueue]
      PolicyDocument:
        Statement:
          - Effect: Allow
            Principal:
              Service: "sns.amazonaws.com"
            Action: "sqs:SendMessage"
            Resource: !GetAtt ShippingQueue.Arn
            Condition:
              ArnEquals:
                aws:SourceArn: !Ref OrderTopic
---

5. Key Concepts to Master
--
* Message Filtering: 
	* You can tell SNS to only send certain messages to a specific queue 
	* (e.g., "Only send messages where order_type == 'international' to the International Shipping Queue").
* Raw Message Delivery: 
	* By default, SNS wraps the message in a JSON metadata object. 
	* If your consumer expects just the original message, enable Raw Message Delivery in the subscription.
* Reliability: 
	* SNS will retry sending to SQS for up to 23 days if the SQS service is unreachable (which is extremely rare).

----

# Service implementation on Fargate, EC2 and EKS

* To implement a containerized service (like a Node.js API) across these three different launch types, 
* the primary difference lies in who manages the infrastructure and how the networking is defined.
* In all examples below, we assume the Docker image is already stored in Amazon ECR.

1. ECS with Fargate (Serverless)
--
* This is the simplest configuration. 
	* You don't define servers; 
	* you define the CPU/Memory for the container and let AWS handle the rest.
* Terraform Snippet:
---
resource "aws_ecs_service" "fargate_app" {
  name            = "my-fargate-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 2
  launch_type     = "FARGATE" # Key distinction

  network_configuration {
    subnets          = ["subnet-12345"]
    assign_public_ip = true
    security_groups  = ["sg-app-id"]
  }
}
---

2. ECS with EC2 (Managed Infrastructure)
--
* Here, you must first create an Auto Scaling Group of EC2 instances 
* that "register" themselves to your ECS cluster. 
* You are responsible for patching these servers.

* Terraform Snippet:
---
resource "aws_ecs_service" "ec2_app" {
  name            = "my-ec2-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 2
  launch_type     = "EC2" # Uses your existing EC2 cluster capacity

  # Note: Network configuration is optional here if using 'bridge' mode, 
  # but 'awsvpc' mode is still recommended.
}
---

* Key Difference: You pay for the EC2 instance regardless of whether it's 10% or 90% full. 
* In Fargate, you pay exactly for the container's size.


3. EKS (Managed Kubernetes)
--
* EKS uses standard Kubernetes manifests. 
* Instead of "Task Definitions," you use Deployments and Services.

* Kubernetes Manifest (YAML):
---
apiVersion: apps/v1kind: Deploymentmetadata:
  name: my-eks-appspec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: node-api
        image: ://1234567890.dkr.ecr.us-east-1.amazonaws.com
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "256m"
            memory: "512Mi"
    apiVersion: v1kind: Servicemetadata:
  name: my-eks-servicespec:
  type: LoadBalancer # Automatically creates an AWS NLB/ALB
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: web
---


Summary of Differences
--
| Feature | ECS + Fargate | ECS + EC2 | EKS (K8s) |
|---|---|---|---|
| Abstraction | Task (Container) | Instance (Server) | Pod (K8s Group) |
| Scaling | Fast (per Task) | Slower (must boot EC2) | Fast (via HPA) |
| Responsibility | App only | App + OS Patching | App + K8s Config |
| Pricing | Per vCPU/RAM per sec | Per EC2 Instance | Per Cluster ($0.10/hr) + Compute |

Which one to choose?
---
* Choose Fargate if you want zero server management and have standard web workloads.
* Choose ECS + EC2 if you have very large, steady-state workloads where **Reserved Instances** save you significant money.
* Choose EKS if your company is committed to Kubernetes or you need to run the same setup on-premises or in other clouds.


