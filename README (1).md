# Student Management System — Desktop Application (Java)

A Java-based desktop application built using **Eclipse IDE** and **MySQL**, designed to manage student information efficiently within an institution.

---

## 📌 About the Project

The Student Management System automates and simplifies the process of managing student records in an institution. It provides a clean and easy-to-use interface to store and manage essential student data including:

- First Name and Last Name of the student
- Unique Roll Number for every student
- CGPA and other academic details

---

## 🖼️ Screenshots

![](screenshots/sample2.png)
![](screenshots/sample1.png)

---

## 🛠️ Requirements

- Java (JDK 8 or above)
- Eclipse IDE
- MySQL 8 Database

---

## 🚀 How to Run the Application

**Step 1:** Import the project into Eclipse IDE. Don't worry about any errors at this stage.

---

### 🗄️ Database Configuration

A MySQL 8 database is required to run this application.

#### ✅ If you already have MySQL installed:

1. Create a database named **`smsdb`**
2. Import **`smsdb.sql`** into the **`smsdb`** database
3. Open **`db.java`** and update it with your database connection credentials

![](screenshots/db.png)

#### 🐳 If you don't have MySQL — Install via Docker:

1. Install **Docker** and **Docker Compose** for your OS
2. Navigate to the project root directory
3. Run the following command in your terminal or command prompt:

```bash
docker-compose up -d
```

4. That's it! You can now visit **http://localhost:8181** in your browser to view all databases.

---

### ▶️ Running the Application

Select the project in Eclipse, then choose **Run As → Java Application**

![](screenshots/run.png)

---

### ⚠️ Troubleshooting

If an error occurs while running the application, add the following JAR file to the **Build Path**:

```
/lib/mysql-connector-j-8.0.33.jar
```

Follow the steps shown below:

![](screenshots/build-path.png)

---

## 👩‍💻 Author

**Jayadharani S**  
GitHub: [Jayadharani-S](https://github.com/Jayadharani-S)

---

## 📄 License

This project is intended for educational purposes.
