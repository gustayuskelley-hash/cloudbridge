# CloudBridge — Skills-to-Career Hub

**Live Demo:** [https://d3bzss5mlfw46i.cloudfront.net/]
**Repository:** [https://github.com/gustayuskelley-hash/cloudbridge](https://github.com/gustayuskelley-hash/cloudbridge)  

**Enter any Student Name and Password to log into the Live Demo.** 

## Overview
The Skills-to-Career Hub is a web application built as part of a five-person team project for CloudBridge. It helps AWS re/Start students map skills gained from cloud training, hands-on labs, and prior work experience to relevant entry-level cloud career opportunities.

Many early-career learners struggle to translate lab practice and transferable work experience into clear role alignment. This hub provides a structured web interface backed by lightweight serverless AWS services to capture and present skill-to-role connections cleanly.

## My Role & Contributions
Working within a five-person team, I owned building and deploying the CloudBridge web application and connecting the frontend to serverless cloud components:
* Built a standalone sign-in landing page (`index.html`) and updated the Skills-to-Career Hub dashboard (`hub.html`) using HTML, CSS, and JavaScript, transitioning the frontend from Hugo to standalone static web pages.
* Implemented client-side session handoff (`sessionStorage`) so a signed-in student's name automatically populates their Skills-to-Career Hub workspace.
* Hosted the static web files in a private **Amazon S3** bucket with public access blocked and configured **Amazon CloudFront** with Origin Access Control (OAC) to serve the application over **HTTPS**.
* Integrated serverless backend logic using **AWS Lambda** (Function URL) to process requests and data interactions.
* Used **Amazon DynamoDB** to store structured skills and role-mapping records.
* Configured least-privilege **AWS IAM** roles and policies so Lambda functions and CloudFront OAC could access required resources securely.
* Maintained source control, documentation, and deployment workflows on **GitHub**.

## Architecture & AWS Services Used
* **HTML / CSS / JavaScript:** Standalone frontend pages (`index.html` login page and `hub.html` dashboard) with responsive styling and session-based user handoff.
* **Amazon S3:** Private object storage hosting the static website files with **Block all public access** enabled.
* **Amazon CloudFront:** Content delivery network (CDN) configured with **Origin Access Control (OAC)** and HTTP-to-HTTPS redirection to deliver the S3-hosted pages securely over **HTTPS**.
* **AWS Lambda:** Serverless compute running backend handler logic via a Function URL without managing dedicated servers.
* **Amazon DynamoDB:** NoSQL key-value/document database storing student skill and career mapping records with low operational overhead.
* **AWS IAM:** Identity and access management policies and execution roles controlling least-privilege permissions across Lambda, DynamoDB, S3, and CloudFront.
* **GitHub:** Version control and repository hosting for source code and project documentation.

## Implementation Steps
1. **Build the Main Sign-In Page (`index.html`):** Create a responsive main sign-in webpage matching the CloudBridge dark-navy and sky-blue design system, capturing the student's name in `sessionStorage` and redirecting to the dashboard.
2. **Update the Skills-to-Career Hub (`hub.html`):** Migrate the Skills-to-Career Hub out of Hugo into a standalone `hub.html` page that auto-populates the active student's name from `sessionStorage` and connects to the backend API.
3. **Design Data & Role Mappings:** Define how practiced AWS lessons, labs, technical foundations, and transferable work experience map to entry-level cloud roles (Cloud Support, IT Support, and Systems Admin).
4. **Configure IAM Permissions & Lambda Backend Logic:** Create a least-privilege IAM execution role for AWS Lambda to read and write items in Amazon DynamoDB, and deploy the Lambda handler with a Function URL.
5. **Create a Private S3 Bucket for Static Webpages:** Create an Amazon S3 bucket with **Block all public access** enabled and upload `index.html` and `hub.html` directly to the bucket root.
6. **Configure CloudFront for HTTPS Delivery:** Create an Amazon CloudFront distribution pointing to the S3 bucket, enable **Origin Access Control (OAC)**, attach the scoped S3 bucket policy for CloudFront read access, set `index.html` as the default root object, and enforce **Redirect HTTP to HTTPS**.
7. **Verify End-to-End Deployment & Push to GitHub:** Test the live (https://d3bzss5mlfw46i.cloudfront.net/), confirm login-to-hub navigation and DynamoDB profile save/load operations, and commit the updated code and documentation to GitHub.
