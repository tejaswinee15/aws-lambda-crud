# Serverless CRUD API — AWS Lambda, API Gateway & DynamoDB

This project demonstrates a **serverless CRUD (Create, Read, Update, Delete) API** using:
- **Amazon API Gateway** (to expose REST endpoints)
- **AWS Lambda (Python 3.12)** (to handle business logic)
- **Amazon DynamoDB** (to store data)

The API manages employee records and can be used as a template for serverless microservices.

---

## 🧱 Architecture
1. **API Gateway** receives HTTP requests from clients (e.g., Postman, curl, web app).
2. **Lambda** function is triggered by API Gateway with proxy integration.
3. **DynamoDB** is used to persist employee records (`employeeid`, name, role, salary).
4. **CloudWatch Logs** capture logs from Lambda for debugging.

---

## 📌 Features
- **GET /status** → health check  
- **GET /employee?employeeid=ID** → fetch single employee  
- **GET /employees** → fetch all employees  
- **POST /employee** → create new employee  
- **PATCH /employee** → update employee attribute  
- **DELETE /employee** → delete employee  

---

## 🚀 Steps to Recreate the Project in AWS

### 1. Create a DynamoDB Table
- Table name: `employee_info`
- Partition key: `employeeid` (String)

### 2. Create an IAM Role
- Attach to Lambda
- Permissions:
  - `AmazonDynamoDBFullAccess`
  - `CloudWatchLogsFullAccess`

### 3. Create a Lambda Function
- Runtime: **Python 3.12**
- Handler: `lambda_function.lambda_handler`
- Code: implement CRUD operations using `boto3` (Python AWS SDK)
- Configure Lambda to use the IAM role from step 2

### 4. Create an API Gateway (REST API)
- Enable **Lambda Proxy Integration**
- Create resources and methods:
  - `/status` → GET
  - `/employee` → GET, POST, PATCH, DELETE
  - `/employees` → GET
- Link each method to the Lambda function
- Enable **CORS**

### 5. Deploy the API
- Deploy to a stage, e.g. `production`
- Copy the **Invoke URL** (e.g., `https://abc123.execute-YOURREGION-.amazonaws.com/production`)

### 6. Test Endpoints
- Use Postman, curl, or a browser:
  - `GET {InvokeURL}/status`
  - `GET {InvokeURL}/employee?employeeid=E001`
  - `POST {InvokeURL}/employee` with JSON body
  - etc.

---

## 📸 Suggested Screenshots
Add these in your repo:
- API Gateway console (resources & methods)
- Lambda function configuration
- DynamoDB table with items
- Postman calls showing 200 responses

---

## 🔒 Best Practices
- Do not hardcode AWS region or table name → use **environment variables**
- Use least-privilege IAM instead of `FullAccess`
- Add input validation and error handling in Lambda

---

## 🧭 Future Improvements
- Define infrastructure with AWS SAM or Serverless Framework
- Add automated tests with `pytest` + `moto`
- Export OpenAPI definition from API Gateway for documentation
- Add GitHub Actions for CI/CD

---
