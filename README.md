# Staff Leave Manager - Leave Management System

**Staff Leave Manager** is a web-based Leave Management System developed using **ASP.NET Core MVC**, **Entity Framework Core**, and **MySQL**. It digitizes and streamlines organizational leave workflows by allowing employees to submit and track leave requests while enabling administrators to review, approve, or reject applications from a centralized dashboard.

---

## ✨ Key Features

### 👨‍💼 Employee Portal
* **Role-Based Authentication:** Secure session-based login and access control.
* **Leave Application:** Submit leave requests by specifying start date, end date, and reason.
* **Leave Balance Tracking:** Real-time visibility into total allocated leaves, used leaves, and remaining leave balance.
* **Application History & Status:** Track submitted requests along with live approval statuses (`Pending`, `Approved`, `Rejected`).

### 🛡️ Admin Portal
* **Request Overview:** Centralized dashboard displaying metrics for total, pending, and approved leave requests.
* **Approval Workflow:** Inspect detailed leave applications (dates, employee details, reason) and take one-click `Approve` or `Reject` actions.
* **Record Monitoring:** Maintain transparent, real-time leave histories across all employees.

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | ASP.NET Core MVC, C# |
| **Frontend** | Razor Views, HTML5, CSS3, Bootstrap |
| **ORM & Data Access** | Entity Framework Core |
| **Database** | MySQL |
| **Security** | Session-Based Authentication, Role-Based Authorization |

---

## 🏗 System Architecture & Database Design

The application is structured around a layered **ASP.NET Core MVC** architecture (`Presentation` → `Controllers` → `Business Logic` → `Entity Framework Core` → `MySQL`) to ensure clean separation of concerns.

### Core Database Schema
* **`Users`**: Stores employee and admin credentials, roles, and total leave allocations (`Id`, `Name`, `Email`, `Password`, `Role`, `TotalLeaves`).
* **`Leaves`**: Tracks individual leave applications linked via a one-to-many relationship (`Id`, `FromDate`, `ToDate`, `Reason`, `Status`, `UserId`).

---

## 🚀 Getting Started

### Prerequisites
* [.NET SDK](https://dotnet.microsoft.com/download)
* [MySQL Server](https://dev.mysql.com/downloads/)
* Visual Studio 2022 or VS Code

### Local Setup
1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/Staff-Leave-Manager.git
   cd Staff-Leave-Manager
