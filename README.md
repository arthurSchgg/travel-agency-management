# ✈️ AgênciaSys: Travel and Reservation Management System

> Web application built for efficient management of tour packages, customer reservations, and availability control, solving **overbooking** and operational bottlenecks in travel agencies.

---

## 💡 Context and Challenge

A local travel agency faced serious management issues due to completely **manual** control of packages and reservations. This led to frequent *overbooking*, poor traceability, and communication failures.

The **AgênciaTour** project was created to eliminate these bottlenecks by offering a **computerized** solution that ensures **data integrity**, operation traceability, and **error reduction** across a diverse portfolio of travel products.

---

## ✨ Key Features

The system is structured to support the full travel sales and management lifecycle:

| Module | Description | Key Actions |
| :--- | :--- | :--- |
| **Package Registration** | Register detailed package information (destination, price, dates, category, etc.) with **capacity control** (minimum and maximum). | CRUD |
| **Reservation Management** | Create new reservations and process **cancellations**, keeping package availability up to date. | Book, Cancel |
| **Availability Alerts** | Triggers **alerts** when **availability is insufficient** or reservations exceed capacity (*overbooking* prevention). | Validation |
| **History** | Records a complete log of all operations, ensuring full **traceability** (who did it, when, and for which customer). | Audit Log |
| **Security / Roles** | **User authentication** with role-based access for **Administrator** and **Attendant** profiles. | Login, Logout |

---

## 🛠️ Technologies Used

This project is a Full Stack web application built with the following stack:

* **Backend:** **Python** with the **Flask** framework
* **Frontend:** **HTML5, CSS3, JavaScript**
* **Database:** **SQLite** (lightweight relational database)

---

## 🚀 Running Locally

Follow these steps to set up and run **AgênciaTour** on your machine:

### 1. Prerequisites

* Python 3.x installed.

### 2. Environment Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/arthurSchgg/travel-agency-management.git
   cd travel-agency-management
   ```
2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```
3. Install Python dependencies (Flask):
   ```bash
   pip install Flask
   ```

### 3. Run the Application

Start the Flask app:

```bash
python app.py
```
