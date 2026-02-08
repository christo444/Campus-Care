# CampusCare – Lost and Found Management System

CampusCare is a simple, web-based **Lost and Found Management System** designed for college campuses. It provides a centralized platform where students and campus members can report found items and browse available items to reclaim their lost belongings.

---

## 📌 Project Overview

* **Project Name:** CampusCare – Lost and Found Management System
* **Type:** Web Application (Single Page Application)
* **Purpose:** To help students report found items and search for lost items within a campus environment
* **Backend-as-a-Service:** Supabase
* **Frontend Styling:** Tailwind CSS

---

## 🎯 Key Features

### 1. Report a Found Item

Users who find an item on campus can submit its details through a form.

* Item Name (required)
* Location Found (required)
* Description
* Image URL (optional)
* Contact Email (required)

Once submitted, the item is stored in the database with the status **Available**.

---

### 2. Browse Available Items

Users who have lost an item can browse a public list of all available found items.

* Items are displayed in a grid or list view
* Most recently reported items appear first
* Each item shows:

  * Name
  * Image or placeholder
  * Location found
  * Description
  * Finder’s contact email

---

### 5. Claim an Item

When an item has been returned to its owner:

* The original reporter can click **"Mark as Claimed"**
* Confirmation is required before updating
* Claimed items are moved to a reclaimed items archive

---

## 👥 User Roles

CampusCare includes user authentication for secure item reporting:

* **Anonymous Users:** Can browse available items on the listings page
* **Registered Users:** Can sign up, log in, report found items, report lost items, and manage their own listings
* **Item Reporters:** Can mark their own reported items as claimed when recovered

Users register with their name, email, and password. Authentication is required to submit items.

---

## 🛠 Tech Stack

### Frontend

* HTML (single-page structure)
* Vanilla JavaScript
* CSS for styling

### Backend

* Flask (Python web framework)
* SQLAlchemy (ORM)
* SQLite database
* Flask-Login for authentication

---

## 🚀 Setup Instructions

### Prerequisites

* Python 3.8 or higher
* pip (Python package manager)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CampusCare-main
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   # Copy the example environment file
   cp .env.example .env
   
   # Edit .env and set your SECRET_KEY
   # Generate a secure secret key using:
   # python -c "import secrets; print(secrets.token_hex(32))"
   ```

5. **Run the application**
   ```bash
   python app.py
   ```

6. **Access the application**
   
   Open your browser and navigate to `http://localhost:5000`

---

## 🗄 Database Schema

**Table:** `user`

| Field Name    | Type    | Description              |
| ------------- | ------- | ------------------------ |
| id            | Integer | Unique identifier        |
| first_name    | String  | User's first name        |
| last_name     | String  | User's last name         |
| email         | String  | User's email (unique)    |
| password_hash | String  | Hashed password          |

**Table:** `found_item`

| Field Name     | Type     | Description                   |
| -------------- | -------- | ----------------------------- |
| id             | Integer  | Unique identifier             |
| item_name      | String   | Name of the item              |
| description    | Text     | Item description              |
| category       | String   | Item category                 |
| image_filename | String   | Uploaded image filename       |
| contact        | String   | Finder's contact              |
| user_id        | Integer  | Foreign key to user           |
| timestamp      | DateTime | Date item was reported        |

**Table:** `lost_item`

| Field Name     | Type     | Description                   |
| -------------- | -------- | ----------------------------- |
| id             | Integer  | Unique identifier             |
| item_name      | String   | Name of the item              |
| description    | Text     | Item description              |
| category       | String   | Item category                 |
| image_filename | String   | Uploaded image filename       |
| contact        | String   | Owner's contact               |
| user_id        | Integer  | Foreign key to user           |
| timestamp      | DateTime | Date item was reported        |

---

## 🔒 Security & Privacy

* User authentication with Flask-Login
* Password hashing using Werkzeug security
* Login required for reporting items
* Users can only manage their own listings
* Sensitive configuration stored in environment variables
* All communication occurs over HTTPS in production
* User-provided text is sanitized to prevent XSS attacks
* Secure file upload with filename sanitization

⚠️ **Note:** Contact information is publicly visible on listings to enable item recovery.

---
Python 3.8 or higher
* Any modern web browser (Chrome, Firefox, Edge, Safari)
* JavaScript enabled
* Stable internet connection Edge, Safari)
* JavaScript enabled
* Stable internet connection
* No local server or installation required

---

## 🚫 Limitations

The system does **not**:

* Support user authentication or login
* Provide real-time chat or messaging
* Manage physical handover of items

---

## 📈 Non-Functional Requirements

* Page load time under 3 seconds
* Form submission under 2 seconds
* Responsive design for mobile and desktop
* Easy to maintain due to single-file frontend

---
Flask Documentation
* SQLAlchemy Documentation
* Flask-Logines

* Supabase Documentation
* Tailwind CSS Documentation

---

## ✨ Team Members

* Christo Berly
* Christo E Mathew
* Esha Byju Nair
* Fathima Mehrin V S

---

## 📄 License

This project is developed for academic purposes as part of a campus-based software project.
