# 💡 SkillHub — Java Swing + MySQL Desktop App

**SkillHub** is a simple desktop application built using **Java Swing** and **MySQL**, where students can register, log in, and upload their project details — including the project name, description, tech stack, and GitHub link.  
All uploaded projects are displayed in the user’s home dashboard.

---

## 🚀 Features
- 🔐 **User Authentication** — Register and Login system  
- 🧑‍💻 **Upload Projects** — Add project details with tech stack & GitHub link  
- 📋 **Project Dashboard** — View all your uploaded projects  
- 🧩 **Database Integration** — Data stored securely in MySQL using JDBC  
- 🧱 **Modular Code Structure** — Easy to extend and upgrade  

---

## 🧰 Tech Stack

| Layer | Technology |
|--------|-------------|
| UI | Java Swing |
| Backend | Java (JDBC) |
| Database | MySQL |
| Build Tool | Manual / Maven (optional) |
| IDE (Recommended) | IntelliJ IDEA / Eclipse / NetBeans |

---

## 🗂️ Project Structure
SkillHub/
├── src/
│ ├── db/
│ │ └── DBConnection.java
│ ├── model/
│ │ ├── User.java
│ │ └── Project.java
│ ├── ui/
│ │ ├── LoginPage.java
│ │ ├── RegisterPage.java
│ │ ├── HomePage.java
│ │ └── UploadProjectPage.java
│ └── Main.java
├── sql/
│ └── setup.sql
├── lib/
│ └── mysql-connector-java.jar (place your JDBC driver here)
├── assets/
│ ├── login.png
│ ├── register.png
│ ├── home.png
│ └── upload.png
├── docs/
│ └── NOTES.txt
└── README.md

pgsql
Copy code

---

## 🧾 Database Setup

1. Open MySQL and run the setup script located at `sql/setup.sql`
   ```sql
   CREATE DATABASE skillhub;
   USE skillhub;

   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(100),
       email VARCHAR(100) UNIQUE,
       password VARCHAR(100)
   );

   CREATE TABLE projects (
       id INT AUTO_INCREMENT PRIMARY KEY,
       user_id INT,
       name VARCHAR(100),
       description TEXT,
       tech_stack VARCHAR(200),
       github_link VARCHAR(200),
       FOREIGN KEY (user_id) REFERENCES users(id)
   );
Update database credentials in
src/db/DBConnection.java

java
Copy code
con = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/skillhub",
    "root",
    "your_password_here"
);
🧩 How to Run
▶️ Using an IDE
Open project in Eclipse, IntelliJ, or NetBeans

Add MySQL Connector JAR to the classpath (lib/ folder)

Run Main.java

💻 Using Command Line
bash
Copy code
# Compile
mkdir bin
javac -d bin -cp "lib/*" src/**/*.java src/*.java

# Run
java -cp "bin:lib/*" Main
(On Windows, replace : with ; in the classpath)

🧠 Future Improvements
🔄 Edit / Delete project options

🔐 Encrypt passwords using BCrypt

📁 Add file upload support (PDF or screenshots)

🌐 Convert into a web version (Spring Boot + React)

🧭 Search / filter projects by tech stack

📸 Screenshots
<img width="1466" height="616" alt="Screenshot 2025-10-21 at 9 54 27 AM" src="https://github.com/user-attachments/assets/f21ef3fc-97a2-4788-b524-8482ca04ddd5" />
<img width="1441" height="765" alt="Screenshot 2025-10-21 at 9 54 52 AM" src="https://github.com/user-attachments/assets/bf8d934c-621e-4439-b0f9-ad87af4b95ff" />


🏠 Home Dashboard
<img width="1460" height="744" alt="Screenshot 2025-10-21 at 9 55 30 AM" src="https://github.com/user-attachments/assets/805ad450-7419-42f8-be8c-c5ba99f2bb85" />

📤 Upload Project
<img width="1459" height="831" alt="Screenshot 2025-10-21 at 9 56 01 AM" src="https://github.com/user-attachments/assets/26bc2f74-3abe-466f-b625-03b17d9fe14b" />
