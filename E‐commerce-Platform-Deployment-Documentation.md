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


## Lambda Function: `process_order`

As the Lambda function to implement, I choose the one for processing the orders. I found it more straightforward then the one for notifications and I think the lambda for password rotation can be replaced by AWS Secret Manager setup. 

Lambda function's flow:

- Firstly import needed python modules
- Then the connection to DynamoDB table `orders-table` is initialized
- After that, I defined function handler, it is called when Lambda is triggered
- Next, Lambda parse the JSON data from incomming HTTP request
- Then the `order_id` item is created
- Lambda writes order details `(orderId, userId, products, status, timestamp)` into the DynamoDB table
- If everything works, returns a 200 OK status and the order ID
- If something fails, catches the exception and returns with the error message

### Testing

I deployed the Lambda function into my test AWS account. Lambda function with the ALB Gateway was deployed by serverless framework. Before deploying it by serverless, I manually created Lambda and testing function manually as I develop the python code. For the testing purposes I also manually created the DynamoDB table named `orders-table`.

I created random test dataset as an input for Lambda, as shown below:
```
{
  "body": "{\"userId\":\"user123\", \"products\":[{\"productId\":\"prod1\",\"quantity\":2},{\"productId\":\"prod2\",\"quantity\":1}]}"
}
```
Below we can see the test result of Lambda with dataset as an input shown above.
![Lambda results](https://github.com/patrik-18/ecommerce-backend-lambda/blob/06094175f00879f484b4e8a25945f6c8e0554c31/pics/lambda_test_result.png)


The order details as were wrote into DynamoDB table by lambda we can see below:
![DynamoDB results](https://github.com/patrik-18/ecommerce-backend-lambda/blob/06094175f00879f484b4e8a25945f6c8e0554c31/pics/dynamo_db_results.png)


# Improvments and Future work

- Use Amazon Cognito for user management
- Use AWS Secret Manager to rotate the secrets instead of Lambda function
- Adding CDN (Cloudfront) in case of e-commerce solution will expand
- Adding SSL certificate into ALB listener
- Adding AWS CloudWatch for better observability
- Amazon ECR – Stores Docker images for ECS deployments

