#**Amazon SageMaker** 
is AWS’s fully managed service for building, training, and deploying machine learning (ML) models—without needing to manage servers or complex infrastructure.
What can you do with SageMaker?

**Build models**

Write ML code using Python, Jupyter notebooks

Supports TensorFlow, PyTorch, Scikit-learn, XGBoost, etc.

**Train models**

Automatically provides computing power (CPU/GPU)

Handles scaling, distributed training, and tuning

**Deploy models**

Turn models into APIs (endpoints) for real-time predictions

Or run batch predictions on large datasets

**Monitor models**

Track performance, drift, and data quality over time
**Secure and integrated with AWS (S3, IAM, Lambda, etc.)******
<img width="983" height="657" alt="image" src="https://github.com/user-attachments/assets/f6ee8ccc-01cf-4307-94ff-48ba255e8da7" />

1️⃣ **Amazon S3 (Simple Storage Service)**

What it is:
Think of S3 as AWS’s cloud hard drive.

What it stores:

Data files (CSV, Excel, images, logs)

ML training data

Trained ML models

Reports and outputs

2️⃣ **IAM (Identity and Access Management)**

What it is:
IAM is security and access control — who can do what.

What it controls:

Who can access S3 data

Who can train or deploy models

Who can call ML APIs

Example:

Analyst → can view dashboards

Data scientist → can train models

Application → can call prediction API

No unauthorized access 🔐

3️⃣ **AWS Lambda**

What it is:
Lambda is code that runs automatically when something happens (no servers needed).

What it does:

Runs small pieces of logic

Connects ML models to applications

Triggers actions based on events

Example:

New flight data arrives in S3

Lambda automatically triggers SageMaker

SageMaker makes predictions

Results are sent to a dashboard or system

How they work together (simple flow)
Data → S3  
Security → IAM  
Automation → Lambda  
ML Model → SageMaker

**Kubernetes is used in Model Hosting**

When ML models are deployed as services (APIs), Kubernetes:

Ensures high availability

Handles traffic spikes

Allows safe version upgrades

Improves security and isolation

**How Kubernetes enables Blue/Green deployment (your example)**
**Without Kubernetes **😰

Replace old model with new one

If it fails → system breaks
[text](url)
**With Kubernetes + Argo Rollouts ✅**

Blue (Old Model) → serving real users

Green (New Model) → running side-by-side

Test the new version safely

Gradually switch traffic

Roll back instantly if issues occur
**What is Amazon EKS?**

Amazon EKS (Elastic Kubernetes Service) is AWS’s managed Kubernetes service.
**Why EKS is used**

Running Kubernetes on your own is hard.
EKS removes that complexity by:

Managing the Kubernetes “brain” (control plane)

Handling upgrades and patches

Ensuring high availability

Integrating with AWS security and networking