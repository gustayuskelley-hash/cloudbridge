# CloudBridge — Skills-to-Career Hub

**Live Demo:** [https://gustayuskelley-hash.github.io/cloudbridge/]
**Repository:** [https://github.com/gustayuskelley-hash/cloudbridge]

## Overview

The **Skills-to-Career Hub** is a web application built as part of a five-person team project for **CloudBridge**. It helps AWS re/Start students map skills gained from cloud training,
hands-on labs, and prior work experience to relevant entry-level cloud career opportunities.

Many early-career learners struggle to translate lab practice and transferable work experience into clear role alignment. This hub provides a structured web interface backed by lightweight
serverless AWS services to capture and present skill-to-role connections cleanly.

## My Role & Contributions

Working within a five-person team, I owned building and deploying the **Skills-to-Career Hub** webpage and connecting the frontend to serverless cloud components:

* Designed and built the static web interface using **Hugo** and frontend scripts.
* Integrated serverless backend logic using **AWS Lambda** to process requests and data interactions.
* Used **Amazon DynamoDB** to store structured skills and role-mapping records.
* Configured least-privilege **AWS IAM** roles and policies so Lambda functions could access required resources securely.
* Published the site and iterated on deployment and repository workflows on GitHub.

## Architecture & AWS Services Used

* **Hugo:** Static site generator used to structure and build the webpage templates and content.
* **AWS Lambda:** Serverless compute running backend handler logic without managing dedicated servers.
* **Amazon DynamoDB:** NoSQL key-value/document database storing skill and career mapping data with low operational overhead.
* **AWS IAM:** Identity and access management policies and execution roles controlling permissions between services.
* **GitHub / GitHub Pages:** Source control and static web hosting for sharing code and live site access.

## Implementation Steps

1. **Scaffold the Hugo Site:** Set up the Hugo project directory, templates, and webpage layout for the Skills-to-Career Hub.
2. **Design Data & Role Mappings:** Define how practiced AWS lessons, labs, and prior work experience map to entry-level cloud roles.
3. **Configure IAM Permissions:** Create an IAM execution role and scoped permissions for AWS Lambda to interact with Amazon DynamoDB.
4. **Build Lambda Backend Logic:** Write and test AWS Lambda functions to handle reading or writing hub data cleanly.
5. **Connect Frontend & Verify Deployment:** Link the Hugo webpage to the backend workflow, test end-to-end behavior, and publish the repository and live site on GitHub.

## Running & Inspecting Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/gustayuskelley-hash/cloudbridge.git](https://github.com/gustayuskelley-hash/cloudbridge.git)
   cd cloudbridge
