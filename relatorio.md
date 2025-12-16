Here is your report translated and slightly adapted to natural, professional English:

AWS SERVICES IMPLEMENTATION REPORT
Date: 12/16/2025
Company: Abstergo Industries
Owner: Fulano de Tal (Cloud Architect)

Introduction
This report presents the process of implementing AWS services at Abstergo Industries, led by Fulano de Tal. The goal of the project was to select and implement three AWS services focused on immediate cost reduction in the cloud infrastructure, while maintaining the availability and security of corporate services.

Project Description
The implementation project was divided into three phases, each with specific objectives. The phases are described below.

Phase 1
Tool name: AWS Cost Explorer and AWS Cost Anomaly Detection

Tool focus: Near real-time cost monitoring, analysis, and optimization

Use case description:
Abstergo Industries had low visibility into its cloud spending, with billing consolidated in a single account and no breakdown by cost center or application.

AWS Cost Explorer was configured to:

Create daily and monthly reports by tag (project, environment, department).

Identify underutilized resources (idle instances, unused volumes, old snapshots).

Generate cost dashboards for the IT team and executive management.

In parallel, AWS Cost Anomaly Detection was implemented to send automatic email alerts whenever daily costs exceed a configured deviation threshold per service or per account.

Expected outcome: a 10–15% cost reduction within up to 3 months, driven mainly by identifying waste and shutting down unused resources, along with improved budget predictability.

Phase 2
Tool name: Amazon S3 (including S3 Standard, S3 Standard-IA, and S3 Glacier Instant Retrieval)

Tool focus: Storage and backup cost reduction

Use case description:
The company stored backups and log files on EBS and on a high-cost on-premises storage system, with no defined data lifecycle policy.

The adopted solution was to:

Migrate long-term backups to Amazon S3 buckets.

Organize data by type and criticality (production, testing, logs, user files).

Apply Lifecycle policies:

Frequently accessed data: S3 Standard.

Data rarely accessed after 30 days: automatic migration to S3 Standard-IA.

Old logs and backups (90+ days): migration to S3 Glacier Instant Retrieval.

Cross-region replication was also configured, when required, for compliance and disaster recovery (DR) purposes.

Expected outcome: approximately 40–60% reduction in storage costs compared to EBS and local storage, as well as increased data durability and resilience.

Phase 3
Tool name: AWS Lambda (integrated with Amazon EventBridge and AWS CloudWatch)

Tool focus: Reduction of compute costs through on-demand, serverless computing

Use case description:
Some batch processes and automation scripts ran on EC2 instances that remained powered on 24/7, even though they were only used for a few hours per day.

The adopted strategy was to:

Migrate one-off processing tasks (file import routines, log cleanup, simple integrations) to AWS Lambda functions.

Trigger executions via EventBridge (scheduled events) and CloudWatch Events (system events).

Define optimized memory allocation and execution time per function, ensuring that costs are incurred only when the code actually runs.

Additional Lambda functions were created to:

Stop and start EC2 instances at predefined times (development and test environments).

Automate cleanup of snapshots and orphaned volumes, reducing storage costs.

Expected outcome: a 20–30% reduction in EC2 costs for non-critical workloads and development environments, along with automation of operational routines that previously required manual intervention.

Conclusion
The implementation of AWS services at Abstergo Industries is expected to deliver immediate and ongoing infrastructure cost savings, greater financial visibility of the cloud environment, and improved operational efficiency through automation. The combined use of AWS Cost Explorer/Cost Anomaly Detection, Amazon S3 with lifecycle policies, and AWS Lambda enables cost optimization without compromising service availability or security.

It is recommended to continue using the implemented services, perform quarterly reviews of cost and storage policies, and evaluate additional AWS services (such as AWS Compute Optimizer and Reserved/Savings Plans for EC2 and RDS) to further enhance the cost optimization strategy.

Attachments
Annex I: Cost reports generated in AWS Cost Explorer

Annex II: Logical storage architecture diagram using Amazon S3

Annex III: List of implemented Lambda functions and their triggers

Annex IV: Cost comparison before and after implementation

Project Owner Signature:

Fulano de Tal
Cloud Architect – Abstergo Industries

