
# **Lesson: Working with Database and MySQL**  

## **1. Introduction to Database**  
### **What is a Database?**  
A **database** is an organized collection of data that can be easily accessed, managed, and updated. MySQL is a popular **relational database management system (RDBMS)** used for web applications.  

### **Types of Databases**  
- **Relational Databases (RDBMS)** → MySQL, PostgreSQL, SQLite  
- **Non-Relational Databases (NoSQL)** → MongoDB, Firebase  

---

## **2. Manipulating MySQL Database using PHP**  
### **Creating a Database**  
You can create a database using MySQL commands in `phpMyAdmin` or via SQL:  

```sql
CREATE DATABASE my_database;
```

### **Deleting a Database**  
```sql
DROP DATABASE my_database;
```

### **Viewing Available Databases**  
```sql
SHOW DATABASES;
```

---

## **3. Connecting to Database using PHP**  
We can connect to a MySQL database using PHP’s `mysqli` or `PDO`.  

### **Using MySQLi (Procedural Method)**  
```php
<?php
$servername = "localhost";
$username = "root";
$password = "";
$database = "my_database";

// Create connection
$conn = mysqli_connect($servername, $username, $password, $database);

// Check connection
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
echo "Connected successfully";
?>
```

### **Using PDO (Object-Oriented Method)**  
```php
<?php
$dsn = "mysql:host=localhost;dbname=my_database";
$username = "root";
$password = "";

try {
    $conn = new PDO($dsn, $username, $password);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    echo "Connected successfully";
} catch (PDOException $e) {
    echo "Connection failed: " . $e->getMessage();
}
?>
```

---

## **4. Working with MySQL Database**  
### **Selecting a Database**  
```sql
USE my_database;
```

### **Checking Current Database**  
```sql
SELECT DATABASE();
```

---

## **5. Working with Tables**  
### **Creating a Table**  
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **Modifying a Table**  
```sql
ALTER TABLE users ADD age INT;
```

### **Deleting a Table**  
```sql
DROP TABLE users;
```

---

## **6. Manipulating Records**  
### **Inserting Data**  
```sql
INSERT INTO users (name, email) VALUES ('John Doe', 'john@example.com');
```

### **Retrieving Data**  
```sql
SELECT * FROM users;
```

### **Filtering Data**  
```sql
SELECT * FROM users WHERE name = 'John Doe';
```

### **Updating Data**  
```sql
UPDATE users SET email = 'john.doe@example.com' WHERE name = 'John Doe';
```

### **Deleting Data**  
```sql
DELETE FROM users WHERE name = 'John Doe';
```

### **Using Joins (Combining Two Tables)**  
```sql
SELECT users.name, orders.product 
FROM users 
INNER JOIN orders ON users.id = orders.user_id;
```

---

## **Lab Activities**  
### **Activity 1: Database Setup**  
- Create a MySQL database named `school_db`.  
- Create a table called `students` with columns `id`, `name`, `email`, and `age`.  

### **Activity 2: PHP Database Connection**  
- Write a PHP script that connects to the `school_db` database and displays a success message.  

### **Activity 3: CRUD Operations**  
- Build a simple web application that allows users to:  
  - **Create** new student records  
  - **Read** and display student information  
  - **Update** student details  
  - **Delete** student records  

Would you like me to add a complete **CRUD application example in PHP**?
