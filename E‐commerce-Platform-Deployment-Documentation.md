# Introduction

Based on the assigment, I designed the solution for a highly available, scalable, and secure e-commerce platform using AWS cloud services and Infrastructure as Code (IaC). The architecture is built to ensure automatic scaling, fault tolerance, and minimal infrastructure management, while also integrating essential backend functionalities such as order processing, customer notifications, and database secret rotation.

The entire deployment process follows DevOps best practices and my best know-how. All application and infrastructure code is version-controlled in GitHub and deployed automatically using GitHub Actions (workflows). This approach streamlines the continuous integration and deployment (CI/CD) pipeline, reducing manual intervention and ensuring faster, more reliable deployments.

As one of the requirements was to achieve high availability, I structured the backend services as containerized microservices deployed on Amazon ECS with AWS Fargate. This allows the application to scale automatically based on traffic load while minimizing infrastructure overhead. The frontend and API services are exposed via a custom domain, managed through Amazon Route 53, with traffic directed to an Application Load Balancer (ALB) for efficient request distribution.


# Architecture Diagram

The E-commerce Cloud Infrastructure is designed to be scalable, highly available, and secure using AWS managed services. This architecture ensures that users can browse products, manage accounts, and place orders seamlessly, while backend services handle order processing, notifications, and security.

![Architecture](https://github.com/patrik-18/ecommerce-backend-lambda/blob/a95e77c483e427e2aa6647502b2e5629b4e9cd1b/pics/ecomerce-arch.jpg)



## Example Scenario: A User Places an Order

- In given e-sho, user clicks `"Place Order"` → Frontend sends a POST request to https://shop.enspired.com/orders/process
- Route 53 routes the request to the ALB
- ALB forwards the request (via target groups) to the ECS Order Management Microservice
- ECS service processes the request and saves order details in the Database
- ECS service calls API Gateway, triggering the Order Processing Lambda
- Lambda function finalizes the order, updates the database, and triggers Notifications Lambda
- Notifications Lambda sends an order confirmation email
- Response is sent back to the frontend with `"Order Successfully Placed"`

---

# Documentation

As lot of information was provided already in Introduction and Architecture part, this on will be brief.


## Frontend and Backend Services

**For the frontend services I used following resources:**

- Amazon Route 53 – Manages the custom domain and routes traffic to ALB
- ALB – Handles traffic distribution to backend services and ensures high availability

 
**As a Backend services:**

- Amazon ECS (Fargate) – Runs containerized microservices for:
  * User management
  * Product listings
  * Order management

- Amazon RDS (Aurora MySQL or PostgreSQL) – Stores relational data such as user accounts, orders, and inventory
  * Amazon DynamoDB (Optional) – Can be used for high-speed access to non-relational data, such as session management or caching

- AWS Lambda – Serverless functions for automated backend tasks:
  * **Order Processing Lambda – Handles order submissions** -> This one I implemented
  * Notifications Lambda – Sends confirmation emails/SMS
  * Secret Rotation Lambda – Secures database credentials

- Amazon API Gateway – Exposes RESTful APIs to connect frontend and backend services


## Security

As the Security was a top priority in this design. I would pay attention to:

- The database and microservices are deployed in private subnets, restricting external access
- The ALB shold terminates SSL traffic using AWS Certificate Manager (ACM), ensuring encrypted communication
- IAM roles enforce the principle of least privilege, allowing each component only the access it requires
- Setup reasanable Backup strategy and policies, e.g.: daily DB snaphots
- Deploy AWS Inspector to scan ECR images for vulnerabilities
- Setup AWS Security Hub with a security standards (AWS Foundation security, CIS, ...)


## IaaC and Why I used Serverless framework over Terraform here?

Since this project primarily deploys AWS Lambda function(with API Gateway) the Serverless Framework is better if we compare with Terraform, because:
- Faster function deployment
- Easier API Gateway integration
- Less configuration overhead
- Better CI/CD workflow compatibility


# Improvments and Future work

- Use Amazon Cognito for user management
- Use AWS Secret Manager to rotate the secrets instead of Lambda function
- Adding CDN (Cloudfront) in case of e-commerce solution will expand
- Adding SSL certificate into ALB listener
- Adding AWS CloudWatch for better observability
- Amazon ECR – Stores Docker images for ECS deployments

