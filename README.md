<h1 align="center">Study · Java SE + SQL</h1>

<p align="center">
  Study project: plain JDBC access to MySQL from Java 21 with the repository pattern and an Apache Commons DBCP2 connection pool.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21">
  <img src="https://img.shields.io/badge/MySQL-Connector%2FJ_8.3-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL Connector/J 8.3">
  <img src="https://img.shields.io/badge/Commons_DBCP2-2.9-D22128?style=flat-square&logo=apache&logoColor=white" alt="Apache Commons DBCP2 2.9">
  <img src="https://img.shields.io/badge/Maven-build-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/type-learning_project-lightgrey?style=flat-square" alt="Learning project">
</p>

## About

A small exercise in database access with only the Java standard library (`java.sql`) and a connection pool, without
an ORM or framework. It implements CRUD operations over an `employees` table in MySQL.

## Topics covered

- **JDBC basics**: `Connection`, `Statement`, `PreparedStatement` with bound parameters, `ResultSet` mapping.
- **try-with-resources** to close connections and statements.
- **Repository pattern**: a generic `EmployeeRepository<T, ID>` interface (`findAll`, `findById`, `save`, `update`, `delete`) and its JDBC implementation.
- **Connection pooling** with Apache Commons DBCP2 `BasicDataSource` (initial size 5, max 10, idle 2 to 5), created lazily as a singleton.
- **Maven** project on Java 21, with JUnit 5 and Mockito declared for tests (the test class is still a stub).

## How to run

**Prerequisites:** JDK 21, Maven and a MySQL server.

1. Create the database and a table that matches the columns read by the code:

   ```sql
   CREATE DATABASE project;
   USE project;
   CREATE TABLE employees (
     id         INT AUTO_INCREMENT PRIMARY KEY,
     first_name VARCHAR(100),
     pa_surname VARCHAR(100),
     ma_surname VARCHAR(100),
     email      VARCHAR(150),
     salary     FLOAT
   );
   ```

2. Set the JDBC URL, user and password in `src/main/java/luis122448/util/DataBaseConnection.java`
   (default URL `jdbc:mysql://localhost:3306/project`).

3. Compile and run `luis122448.Main`, which lists all employees and the one with ID 1 (the insert, update and delete
   examples are commented out in `Main.java`):

   ```bash
   mvn compile
   mvn dependency:build-classpath -Dmdep.outputFile=cp.txt
   java -cp "target/classes:$(cat cp.txt)" luis122448.Main
   ```

   Or open the project in IntelliJ IDEA and run `Main`.

## Author

**Luis Antonio Calvo Quispe** · BBG Software

- Portal: <https://bbg.pe>
- GitHub: [@luis122448](https://github.com/luis122448)
