# 💰 Expense Tracker (Spring Boot + Thymeleaf)

A full-stack Expense Tracker web application built using **Spring Boot**, **Thymeleaf**, and **Spring Security (BCrypt)**.  
This application allows users to manage daily expenses, categorize spending, and securely track financial data.

---

## 🚀 Features

- 🔐 User Authentication (Login & Register)
- 🔑 Password Encryption using BCrypt
- 👤 Role-based Access (USER / ADMIN)
- 💸 Add, View, and Manage Expenses
- 🏷️ Expense Categories
- 📊 Clean UI using Thymeleaf & Bootstrap
- 🚨 Global Exception Handling
- 🔒 Secure endpoints with Spring Security

---

## 🧱 Tech Stack

- **Backend:** Spring Boot, Spring Security, Spring Data JPA  
- **Frontend:** Thymeleaf, HTML, CSS, Bootstrap  
- **Database:** MySQL  
- **Build Tool:** Maven  

---

## 📂 Project Structure
src/main/java/com/vcube/expensetracker
├── controller
├── service
├── repository
├── model
├── config
└── exception

src/main/resources
├── templates
├── static
└── application.properties

## ⚙️ Setup Instructions

# 1️⃣ Clone Repository


git clone https://github.com/your-username/Expense-Tracker-SpringBoot-Thymeleaf-Security.git
cd Expense-Tracker-SpringBoot-Thymeleaf-Security

2️⃣ Configure Database

Update application.yaml:

spring:
  application:
    name: expensetracker
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/expensetracker
    username: root
    password: root
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
  thymeleaf:
    cache: false
  
server:
  port: 9999
 

3️⃣ Run Application
mvn spring-boot:run

4️⃣ Access Application

👉 Open browser:

http://localhost:9999
🔑 Default Credentials (Optional)
Role	Email	Password
USER	user@gmail.com
	123456
ADMIN	admin@gmail.com
	123456
📸 Screenshots
Login Page
Register Page
Dashboard
Expense List


🚀 Future Enhancements
📊 Expense analytics & charts (Chart.js)
📅 Monthly/Yearly reports
🔍 Search & filters
📱 Responsive mobile UI
🔐 JWT Authentication (API version)
👨‍💻 Author

Koteswar Vasa
