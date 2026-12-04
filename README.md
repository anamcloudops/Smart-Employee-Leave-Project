# 🚀 Employee Leave Management Portal (ELMP)

<p align="center">
  <b>A Cloud-Powered Employee Leave Management System Built on AWS ☁️</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud%20Project-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Python-Lambda-blue?logo=python" />
  <img src="https://img.shields.io/badge/Database-DynamoDB-blue?logo=amazondynamodb" />
  <img src="https://img.shields.io/badge/Notifications-Amazon%20SES-red?logo=amazonaws" />
</p>

---

## 🌟 About the Project

The **Employee Leave Management Portal (ELMP)** is a cloud-based application designed to simplify and automate employee leave management.

The application provides separate interfaces for employees and administrators. Employees can register and submit leave applications, while administrators can view requests and approve or reject them.

Built using AWS services, this project demonstrates how serverless architecture can be used to develop scalable, reliable and cost-effective applications.

🎯 **Project Goal:** Reduce manual leave management, simplify approval workflows and provide automated email notifications.

## ✨ Key Features

### 👨‍💻 Employee Portal
- Employee registration.
- Submit leave applications.
- View leave application status.
- Track pending leave requests.

### 🛡️ Admin Dashboard
- Separate admin login interface.
- View employee records.
- View submitted leave applications.
- Approve leave requests.
- Reject leave requests.
- Manage the leave approval workflow.

### 📧 Automated Email Notifications
- Integrated Amazon Simple Email Service (SES).
- AWS Lambda-powered email notifications.
- Email delivery for configured application events.

## 🏗️ AWS Architecture

The project uses the following architecture:

```text
              👨‍💻 EMPLOYEE
                    |
                    v
              🌐 FRONTEND
                (S3)
                    |
                    v
             🚀 CLOUDFRONT
                    |
                    v
             🔗 API GATEWAY
                    |
                    v
              ⚡ AWS LAMBDA
                    |
          +---------+---------+
          |                   |
          v                   v
     🗄️ DYNAMODB          📧 AMAZON SES
          |                   |
          v                   v
   Employee & Leave      Email Notifications
       Records
          ^
          |
     🛡️ ADMIN DASHBOARD
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | User interface styling |
| JavaScript | Frontend functionality |
| Python | Backend Lambda functions |
| AWS Lambda | Serverless backend |
| Amazon API Gateway | REST API integration |
| Amazon DynamoDB | NoSQL database |
| Amazon SES | Email notifications |
| Amazon S3 | Frontend file storage |
| Amazon CloudFront | Content delivery |
| VS Code | Development environment |
| Postman | API testing |

## 🔄 Application Workflow

1. Employee registers through the Employee Portal.
2. Employee submits a leave application.
3. API Gateway receives the request.
4. AWS Lambda processes the application.
5. Leave information is stored in DynamoDB.
6. Admin accesses the Admin Dashboard.
7. Admin approves or rejects the leave request.
8. Lambda updates the leave status.
9. Amazon SES sends configured email notifications.

## 🚀 Deployment

The frontend is designed for deployment using:

- Amazon S3 – Static website file storage.
- Amazon CloudFront – Content delivery over HTTPS.

The backend uses AWS Lambda, API Gateway and DynamoDB.

**Live Demo:** https://dg5sl8qaz618u.cloudfront.net

**Admin Portal:** https://dg5sl8qaz618u.cloudfront.net/admin.html


