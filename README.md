## README: AWS Config Custom Rule for EC2 Compliance Monitoring

This project implements an end-to-end automated compliance monitoring solution using **AWS Config**, **AWS Lambda (Python 3.14)**, and **Amazon CloudWatch**. It continuously evaluates configuration changes on Amazon EC2 instances against custom infrastructure compliance policies.

---

## 🛠️ Architecture Overview

1. **AWS Config:** Monitors the target environment and triggers an evaluation when an EC2 resource configuration changes.
2. **AWS Lambda (`ec2-monitoring-compliance-check`):** Receives the configuration payload from AWS Config, parses the resource attributes, executes custom evaluation logic, and sends the results back.
3. **Amazon CloudWatch:** Captures execution logs, execution metrics, and provides real-time logging for troubleshooting runtime and memory metrics.

---

## 📋 Prerequisites & IAM Permissions

Ensure the following IAM policies and trust relationships are configured for smooth operation:

### 1. AWS Lambda Execution Role

The Lambda function's IAM role requires permissions to log to CloudWatch and report evaluation statuses back to AWS Config.

**Required Policies:**

* `AWSConfigRole` (or a custom inline policy granting `config:PutEvaluations`)
* `AWSLambdaBasicExecutionRole` (for CloudWatch Logs creation)
* `AmazonEC2ReadOnlyAccess`

**Trust Relationship (`Trusted advisors`):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}

```

---

## ⚙️ Configuration Parameters

Optimizing these configurations ensures the Lambda function executes reliably without cutting off mid-process:

* **Runtime Environment:** Python 3.14
* **Memory Allocation:** `256 MB` (Prevents Out-Of-Memory/OOM termination during heavy JSON payload parsing)
* **Timeout:** `15 seconds` (Provides sufficient buffer over the baseline ~5-second API execution time)

---

## 🚀 Deployment Steps

### Step 1: Deploy the Lambda Function

1. Create a Lambda function named `ec2-monitoring-compliance-check` using the Python 3.14 runtime.
2. Deploy your custom compliance script in `lambda_function.py`.
3. Under **Configuration > General Configuration**, increase the timeout to `15 seconds` and memory to `256 MB`.

### Step 2: Configure AWS Config Custom Rule

1. Navigate to the **AWS Config Console** > **Rules**.
2. Click **Add rule** > **Add custom rule** (Triggered by AWS Lambda).
3. Name the rule (e.g., `test-demo-01`) and bind it to the ARN of your deployed Lambda function.
4. Set the trigger type to **Configuration changes** and target **AWS EC2 Instance**.
5. Verify that the global **Recorder is turned ON** in your AWS Config settings.

### Step 3: Trigger Evaluation & Monitoring

1. In the AWS Config rules list, select `test-demo-01`.
2. Click **Actions > Re-evaluate** to force a sync.
3. To monitor runtime logs, go to **CloudWatch Logs** and check the log group:
`/aws/lambda/ec2-monitoring-compliance-check`

---

## 🔍 Troubleshooting Note

* **Timeout Errors (`Status: timeout`):** If logs show a hard stop at exactly `3000.00 ms`, ensure the Lambda configuration timeout parameter is scaled past 3 seconds.
* **Log Streams Abruptly Stopping:** If logs terminate mid-line on the `REPORT` block, scale up the function's computing memory allocation to prevent resource throttling.# aws_config_custom_rule_ec2
