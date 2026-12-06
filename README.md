# CampusLost – Campus Lost & Found Portal

**A PHP and MySQL-based web application that provides a centralized platform for reporting, discovering, and recovering lost belongings within a college campus.**

CampusLost is a web-based Lost & Found management system designed to simplify the process of reconnecting students with their misplaced belongings. It allows students to report lost or found items, upload photographs, browse available listings, and submit ownership claims.

The platform also provides administrative functionality for managing and moderating item listings, helping maintain an organized and accessible campus Lost & Found system.

---

## Project Overview

Losing personal belongings such as identity cards, electronic devices, books, keys, and accessories is a common problem in college environments.

Traditional approaches, such as physical notice boards and informal messaging groups, often make it difficult to organize reports and identify the rightful owners of found items.

**CampusLost** addresses this problem by providing a centralized digital platform where students can publish lost or found reports and submit claims for items they believe belong to them.

The application connects item owners and finders through structured listings and ownership claim requests.

## Key Features

### 1. User Authentication

- Student account registration.
- Secure login and logout functionality.
- Session-based authentication.
- Separate administrative access.
- Restricted access to authenticated features.

### 2. Lost and Found Item Reporting

- Publish lost-item reports.
- Publish found-item reports.
- Add item titles and descriptions.
- Select predefined item categories.
- Specify the location where an item was lost or found.
- Record the relevant date.
- Upload item photographs.

### 3. Item Browsing

- Browse available lost and found listings.
- View individual item details.
- Access item descriptions, categories, dates, and locations.
- View uploaded item photographs.

### 4. Ownership Claim Management

- Submit ownership claims for listed items.
- Provide identifying information to support a claim.
- Prevent users from claiming their own listings.
- Prevent duplicate claims by the same user.
- Allow listing owners to review submitted claims.

### 5. Personal Listing Management

- View items posted by the logged-in user.
- Access personal listing information.
- Track submitted ownership claims.

### 6. Administrative Management

- Dedicated administrator interface.
- Manage and moderate item listings.
- Maintain oversight of the platform's reported items.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| PHP | Server-side application logic |
| MySQL | Relational database management |
| HTML5 | Webpage structure |
| CSS3 | Styling and presentation |
| Bootstrap | Responsive interface components |
| JavaScript | Client-side interactions |
| XAMPP | Local development environment |
| phpMyAdmin | Database administration |

## System Architecture

CampusLost follows a server-rendered PHP architecture connected to a MySQL relational database.

The application uses PHP to process user requests, manage sessions, execute database operations, and handle item-related functionality.

**Application Flow:**

```text
              User
                |
                v
        Web Browser Interface
                |
                v
          PHP Application
                |
        +-------+-------+
        |               |
        v               v
  Authentication   Item Management
        |               |
        +-------+-------+
                |
                v
          MySQL Database
                |
        +-------+-------+
        |               |
        v               v
    Item Records   Claim Records
```

## Database Design

The application uses a MySQL relational database named `campuslost`.

### Database Tables

| Table | Description |
|---|---|
| `users` | Stores student and administrator account information |
| `items` | Stores lost, found, and returned item records |
| `claims` | Stores ownership claim requests submitted by users |

### Entity Relationships

The database follows a relational structure:

- One user can publish multiple item listings.
- Each item listing belongs to one user.
- One item can receive multiple ownership claims.
- Each claim is associated with an item and a claimant.

**Relationship Structure:**

```text
Users
  |
  | 1 : Many
  |
  v
Items
  |
  | 1 : Many
  |
  v
Claims
```

The database schema is provided in `database.sql`.

---

## Project Structure

```text
CampusLost-Prototype/
│
├── assets/
│   └── css/
│       └── style.css
│
├── uploads/
│
├── admin.php
├── browse.php
├── claim.php
├── claims.php
├── config.php
├── database.sql
├── footer.php
├── functions.php
├── header.php
├── index.php
├── item-card.php
├── item.php
├── login.php
├── logout.php
├── my-items.php
├── post-item.php
├── register.php
│
└── README.md
```

### Important Files

| File | Responsibility |
|---|---|
| `index.php` | Application homepage |
| `register.php` | User registration |
| `login.php` | User authentication |
| `logout.php` | Session termination |
| `browse.php` | Browse available listings |
| `post-item.php` | Create lost or found listings |
| `item.php` | Display individual item details |
| `item-card.php` | Reusable item listing component |
| `my-items.php` | Display the user's listings |
| `claim.php` | Submit an ownership claim |
| `claims.php` | Manage claim requests |
| `admin.php` | Administrative management |
| `config.php` | Database connection and configuration |
| `functions.php` | Shared application functions |
| `database.sql` | Database schema and setup instructions |
| `header.php` | Shared page header |
| `footer.php` | Shared page footer |

---

## Getting Started

Follow these instructions to set up and run CampusLost on your local machine.

### Prerequisites

Make sure the following software is installed:

- XAMPP.
- PHP (included with XAMPP).
- MySQL or MariaDB (included with XAMPP).
- phpMyAdmin.
- A modern web browser.

### 1. Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/darshanyadav-dev/CampusLost-Prototype.git
```

### 2. Move the Project into XAMPP

Copy or move the extracted project folder into:

```text
C:\xampp\htdocs\
```

Ensure the folder structure is:

```text
C:\xampp\htdocs\CampusLost-Prototype\
```

### 3. Start Apache and MySQL

1. Open the XAMPP Control Panel.
2. Start the Apache service.
3. Start the MySQL service.

### 4. Configure the Database

1. Open phpMyAdmin:

   `http://localhost/phpmyadmin`

2. Navigate to the Import section.
3. Select the `database.sql` file from the project directory.
4. Import the database.

The SQL file creates the required database structure.

### 5. Verify Database Configuration

Open `config.php` and verify the database connection settings:

```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'campuslost');
```

Update these values if your local MySQL configuration differs.

### 6. Launch the Application

Open your browser and navigate to:

```text
http://localhost/CampusLost-Prototype/
```

Register a new account to start using the application.

### 7. Administrator Access

To assign administrator privileges to a registered account, follow the SQL instructions provided at the end of `database.sql`.

Use the administrator account to access the administrative functionality.

---

## Application Workflow

The following workflow illustrates how students interact with CampusLost, from reporting lost or found belongings to submitting ownership claims and recovering items.

```mermaid
flowchart TD
    A([Start]) --> B[Student Registration]
    B --> C[User Login]
    C --> D[Access CampusLost Portal]

    D --> E{Choose Action}

    E -->|Report an Item| F[Create Lost / Found Listing]
    F --> G[Add Item Details and Photograph]
    G --> H[Publish Listing]

    E -->|Find an Item| I[Browse Available Listings]
    H --> I

    I --> J[View Item Details]
    J --> K[Identify Potentially Owned Item]
    K --> L[Submit Ownership Claim]

    L --> M[Listing Owner Reviews Claim]
    M --> N[Ownership Verification]
    N --> O[Item Returned to Rightful Owner]

    O --> P([Process Completed])
```

The workflow represents the complete journey of a lost or found item through the platform, highlighting the interaction between students, item listings, and ownership claim management.

## Core Concepts Demonstrated

This project demonstrates the practical implementation of:

- PHP server-side programming.
- MySQL database integration.
- Relational database design.
- CRUD operations.
- User authentication and session management.
- Form handling and validation.
- File uploading and management.
- SQL queries and prepared statements.
- Database relationships and foreign-key concepts.
- Reusable PHP components.
- Role-based application functionality.

## Security Considerations

The project includes session-based authentication, prepared SQL statements, and validation for item submissions and image uploads.

Before deploying the application for real-world campus use, additional security measures should be implemented, including:

- CSRF protection for form submissions.
- Email verification.
- Rate limiting for authentication and claim requests.
- Stronger access-control checks.
- Secure upload storage and file-serving policies.
- Production-grade database credentials.
- Improved administrative audit logging.

## Future Enhancements

Potential improvements for future versions include:

- Email notifications for new claim requests.
- Advanced item search and filtering.
- Automated matching between lost and found reports.
- Student profile management.
- Claim status tracking.
- Improved administrative analytics.
- Real-time notifications.
- Enhanced reporting and moderation tools.

## Project Objective

The objective of CampusLost is to demonstrate how web development and database management concepts can be applied to solve a practical problem within an educational institution.

By providing a centralized platform for item reporting, browsing, and ownership claims, the project establishes a foundation for a more organized and accessible campus Lost & Found system.

## Author

**Darshan Yadav**

Computer Science & Engineering Student | Software Developer

- GitHub: [@darshanyadav-dev](https://github.com/darshanyadav-dev)
- Project Repository: [CampusLost-Prototype](https://github.com/darshanyadav-dev/CampusLost-Prototype)

---

**Learn. Build. Experiment. Improve.**
