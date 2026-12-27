# CloudBridge Full-Stack Web App

**Live Demo:** [https://d3bzss5mlfw46i.cloudfront.net/] 

**Repository:** [https://github.com/gustayuskelley-hash/cloudbridge]

> **Note:** Sign in on the Live Demo using Amazon Cognito authentication to access the Dashboard and Skills-to-Career Hub workspace. Use any Student Name and Password combination to sign in.

---

## Overview

The **CloudBridge Full-Stack Web App** is a full-stack serverless web application built as part of a five-person team project for **CloudBridge**. It helps AWS re/Start students map skills gained from cloud training, hands-on labs, and prior work experience to relevant entry-level cloud career opportunities.

Many early-career learners struggle to translate lab practice and transferable work experience into clear role alignment. This hub provides a structured web interface backed by lightweight serverless AWS services to capture and present skill-to-role connections cleanly.

### Why CloudBridge Is a Full-Stack Web Application

CloudBridge implements every layer of a modern web application using a serverless AWS architecture:

- **Frontend (Presentation Layer):** Standalone HTML, CSS, and JavaScript pages (`index.html`, `dashboard.html`, and `hub.html`) hosted in a private Amazon S3 bucket and delivered globally over HTTPS via Amazon CloudFront.
- **Authentication & Authorization Layer:** Amazon Cognito manages user sign-in and session handling, while AWS IAM enforces least-privilege access across all connected services.
- **Backend / API (Application Logic Layer):** AWS Lambda (via a Function URL) serves as the serverless API endpoint, handling incoming frontend requests, running application logic, and logging execution details.
- **Database (Data Layer):** Amazon DynamoDB provides persistent NoSQL storage to write, store, and retrieve student skill profiles and career role-mapping records.
- **Monitoring & Troubleshooting (Observability Layer):** Amazon CloudWatch collects AWS Lambda logs to monitor execution, diagnose errors, and verify end-to-end backend operations.

---

## My Role & Contributions

Led a five-person team, I owned building and deploying the CloudBridge web application and connecting the frontend to serverless cloud components:

- Built a standalone login page (`index.html`), authenticated **Dashboard** page (`dashboard.html`), and **Skills-to-Career Hub** page (`hub.html`) using HTML, CSS, and JavaScript, transitioning the frontend from Hugo to standalone static web pages.
- Integrated **Amazon Cognito** user pool authentication to handle secure user sign-in on `index.html`, paired with session handling across the Dashboard and Skills-to-Career Hub workspace.
- Hosted the static web files (`index.html`, `dashboard.html`, and `hub.html`) in a private **Amazon S3** bucket with public access blocked and configured **Amazon CloudFront** with Origin Access Control (OAC) to serve the application over HTTPS.
- Integrated serverless backend logic using **AWS Lambda** (Function URL) to execute logging and downstream actions that write and update data in DynamoDB.
- Used **Amazon DynamoDB** to write, store, and retrieve structured student skills and role-mapping records.
- Used **Amazon CloudWatch** to review execution logs and troubleshoot AWS Lambda functions during integration and testing.
- Configured least-privilege **AWS IAM** roles and policies so Lambda functions, CloudFront OAC, CloudWatch logging, and connected AWS services can access required resources securely.
- Maintained source control, documentation, and deployment workflows on GitHub.

---

## Architecture & AWS Services Used

| Service / Technology | Role in CloudBridge |
| :--- | :--- |
| **HTML / CSS / JavaScript** | Standalone frontend pages (`index.html`, `dashboard.html`, `hub.html`) with responsive styling and session-based navigation. |
| **Amazon S3** | Private object storage hosting the static website files with **Block all public access** enabled. |
| **Amazon CloudFront** | Content delivery network (CDN) configured with Origin Access Control (OAC) and HTTP-to-HTTPS redirection to deliver the S3-hosted pages securely over HTTPS. |
| **Amazon Cognito** | User pool (authentication) handling user sign-in on `index.html` and protecting downstream application pages. |
| **AWS Lambda** | Serverless compute executing logging and downstream actions via a Function URL to process requests and update DynamoDB without managing dedicated servers. |
| **Amazon DynamoDB** | NoSQL key-value/document database to write and store student skill and career mapping records with low operational overhead. |
| **Amazon CloudWatch** | Log monitoring and observability service used to inspect AWS Lambda execution logs and troubleshoot backend requests, errors, and DynamoDB write operations. |
| **AWS IAM** | Identity and access management policies and execution roles granting least-privilege permissions across Lambda, DynamoDB, CloudWatch, S3, CloudFront, and Cognito. |
| **GitHub** | Version control and repository hosting for source code and project documentation. |

---

## Implementation Steps

1. **Build the Main Login Page (`index.html`):** Create a responsive sign-in webpage matching the CloudBridge dark-navy and sky-blue design system, integrated with an **Amazon Cognito** user pool for authentication.
2. **Build the Dashboard Page (`dashboard.html`):** Add a dedicated authenticated dashboard view that serves as the central home page and navigation hub after sign-in.
3. **Update the Skills-to-Career Hub (`hub.html`):** Migrate the Skills-to-Career Hub out of Hugo into a standalone `hub.html` page that connects to the backend API and reflects the active user's workspace.
4. **Design Data & Role Mappings:** Define how practiced AWS lessons, labs, technical foundations, and transferable work experience map to entry-level cloud roles (Cloud Support, IT Support, and Systems Admin).
5. **Configure IAM Permissions & Lambda Backend Logic:** Create least-privilege IAM execution roles granting permissions to AWS services (including CloudWatch Logs), and deploy the AWS Lambda handler (Function URL) to execute logging and downstream actions that write and update records in Amazon DynamoDB.
6. **Create a Private S3 Bucket for Static Webpages:** Create an Amazon S3 bucket with **Block all public access** enabled and upload `index.html`, `dashboard.html`, and `hub.html` directly to the bucket root.
7. **Configure CloudFront for HTTPS Delivery:** Create an Amazon CloudFront distribution pointing to the S3 bucket, enable Origin Access Control (OAC), attach the scoped S3 bucket policy for CloudFront read access, set `index.html` as the default root object, and enforce **Redirect HTTP to HTTPS**.
8. **Verify End-to-End Deployment & Monitor Logs:** Test the live site ([https://d3bzss5mlfw46i.cloudfront.net/]), confirm Cognito login → Dashboard → Hub navigation, review **Amazon CloudWatch** logs to verify and troubleshoot AWS Lambda execution and DynamoDB save/load operations, and commit the updated code and documentation to GitHub.
