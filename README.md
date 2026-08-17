# # ⚙️ C | C++ | C# APPLICATION MASTER GUIDE
## 🚀 Run • Build • Database • Project Setup • Tools (Full Guide)

---

# 📖 What is This?

This guide shows how to:

- 🧱 Build Applications (C / C++ / C#)
- ▶️ Run Projects
- 🗄️ Connect Database
- ⚙️ Use Commands
- 🚀 Create Real Projects (Console + Desktop + System Apps)

---

# 🟢 C LANGUAGE APPLICATION

## ⚙️ Compile & Run

```bash
gcc main.c -o app
./app
```

---

## 📦 Simple App Example (Calculator)

```c
#include <stdio.h>

int main(){
    int a,b;
    printf("Enter numbers: ");
    scanf("%d %d",&a,&b);

    printf("Sum = %d", a+b);
    return 0;
}
```

---

## 🗄️ C Database (MySQL with C)

### Install Connector
```bash
sudo apt install libmysqlclient-dev
```

### Example Connection
```c
#include <mysql/mysql.h>
```

👉 Note: C database use advanced level (ODBC / MySQL C API)

---

# 🟡 C++ APPLICATION

## ⚙️ Build & Run

```bash
g++ main.cpp -o app
./app
```

---

## 🧱 Console App Example

```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "C++ App Running";
}
```

---

## 🗄️ C++ MySQL Database

### Install Library
```bash
sudo apt install libmysqlcppconn-dev
```

### Example

```cpp
#include <mysql_driver.h>
#include <mysql_connection.h>
```

---

## 📦 Mini Project (Login System)

```cpp
#include <iostream>
using namespace std;

int main(){
    string user, pass;

    cout << "Username: ";
    cin >> user;

    cout << "Password: ";
    cin >> pass;

    if(user=="admin" && pass=="123"){
        cout << "Login Success";
    } else {
        cout << "Failed";
    }
}
```

---

# 🔵 C# APPLICATION (.NET)

## ⚙️ Create Project

```bash
dotnet new console -n MyApp
cd MyApp
```

---

## ▶️ Run App

```bash
dotnet run
```

---

## 🏗️ Build App

```bash
dotnet build
```

---

## 🚀 Publish App

```bash
dotnet publish -c Release -r win-x64
```

---

# 🗄️ C# DATABASE (SQL SERVER / MYSQL)

## Install Package

```bash
dotnet add package MySql.Data
```

---

## Example Connection

```csharp
using MySql.Data.MySqlClient;

string connStr = "server=localhost;user=root;password=;database=test";

MySqlConnection conn = new MySqlConnection(connStr);

conn.Open();
Console.WriteLine("Connected");
```

---

## CRUD Example

```csharp
string query = "INSERT INTO users(name) VALUES('Rahat')";
MySqlCommand cmd = new MySqlCommand(query, conn);
cmd.ExecuteNonQuery();
```

---

# ⚙️ COMMON COMMANDS (ALL LANGUAGES)

## 🟢 C
```bash
gcc file.c -o app
./app
```

## 🟡 C++
```bash
g++ file.cpp -o app
./app
```

## 🔵 C#
```bash
dotnet run
dotnet build
dotnet new console
```

---

# 🗄️ DATABASE SETUP

## 🐬 MySQL Start

```bash
sudo service mysql start
```

## Create Database

```sql
CREATE DATABASE test;
USE test;

CREATE TABLE users(
 id INT AUTO_INCREMENT PRIMARY KEY,
 name VARCHAR(50)
);
```

---

# 🧠 PROJECT STRUCTURE

## C
```
project/
 ├── main.c
```

## C++
```
project/
 ├── main.cpp
 ├── utils.cpp
 ├── utils.h
```

## C#
```
MyApp/
 ├── Program.cs
 ├── Models/
 ├── Services/
 ├── Data/
```

---

# 🚀 REAL APPLICATION IDEAS

## C
- OS Simulation
- File Manager
- Memory Tool

## C++
- Banking System
- Game Engine
- Inventory System

## C#
- Desktop App (WinForms/WPF)
- API Backend (.NET Web API)
- ERP System

---

# 🧰 BEST TOOLS

## 💻 IDE

- VS Code (All Languages)
- Visual Studio (Best for C#)
- Code::Blocks (C/C++)
- CLion (C++ Advanced)
- Rider (.NET)

---

## 🔌 EXTENSIONS (VS CODE)

- C/C++ Extension Pack
- C# Dev Kit
- Code Runner
- Debugger
- IntelliSense

---

## ⚡ DEV TOOLS

- Git & GitHub
- MySQL / PostgreSQL
- XAMPP (optional)
- Docker (Advanced)
- Postman (API Testing)

---

# 🏆 LEARNING ROADMAP

## 🟢 Beginner
- Syntax
- Variables
- Loops
- Functions

## 🟡 Intermediate
- Arrays
- OOP (C++/C#)
- File Handling

## 🟠 Advanced
- Database
- Projects
- Memory Management (C/C++)

## 🔴 Expert
- System Design
- Desktop Apps
- Backend APIs
- Cloud Deployment

---

# 👨‍💻 DEVELOPER

**Md. Moklasur Rahman Rahat**

🚀 Full Stack Developer  
⚡ C | C++ | C# Engineer  
💻 System & Application Developer  
☁️ Backend & SaaS Builder  

GitHub: codexvisual

---

⭐ If you like this guide, give it a star on GitHub

---

## Installation

### Prerequisites
- [Git](https://git-scm.com/)
- The appropriate runtime/toolchain for this project

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/codexvisual/C-Programme-.git
   cd C-Programme-
   ```
2. Follow the project-specific setup (dependencies, environment variables, database, etc.).
3. Build and run the project using its standard commands.
