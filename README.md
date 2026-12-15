# Where Did My Money Go?

**Where Did My Money Go?** is a full-stack personal finance tracker built using **Python, Flask, MySQL, HTML, CSS, and JavaScript**.

The application allows users to manage income and expenses, organise transactions into categories, filter transaction history, and view financial summaries through a dashboard.

I developed this project as a practical way to understand the full-stack development process, from relational database design and REST API development to authentication, frontend integration, testing, and version control.

The project is currently a local development and portfolio application. It is not deployed publicly.

---

## Project Goal

The main objective was to gain hands-on experience designing, building, testing, and maintaining a complete web application.

Throughout development, I worked with:

- Relational database design
- REST API development using Flask
- Python and MySQL integration
- CRUD operations
- JWT-based authentication
- Password hashing
- User-specific data access
- Frontend development using HTML, CSS, and JavaScript
- API integration using the Fetch API
- Dynamic dashboards and financial analytics
- Loading, error, and empty states
- API testing using Postman
- Git and GitHub version control
- Modular frontend and backend organisation

Development was approached incrementally, allowing each component to be built and tested before moving on to the next.

---

## Current Version

### Full-Stack Application

The application consists of three main components:

- **Frontend:** HTML, CSS, and JavaScript interface.
- **Backend:** Flask REST API responsible for application logic and data operations.
- **Database:** MySQL relational database for storing users, categories, and transactions.

Users can register, log in, manage financial transactions, filter transaction history, and view financial information through the dashboard.

JWT authentication protects transaction and analytics endpoints, while user-specific database queries restrict access to each user's transactions.

---

## Screenshots

The following screenshots show the current application interface.

### Login Page

[![Login page](screenshots/login.png)](screenshots/login.png)

### Dashboard and Analytics

[![Dashboard and analytics](screenshots/dashboard.png)](screenshots/dashboard.png)

### Edit Transaction

[![Edit transaction modal](screenshots/edit-transaction.png)](screenshots/edit-transaction.png)

*Select any screenshot to open the image separately.*

---

## Features

### Authentication

- User registration
- User login
- Password hashing
- JWT authentication
- Protected API routes
- Client-side session handling
- Logout functionality
- Automatic handling of expired sessions

### Transaction Management

- Create income and expense transactions
- Edit existing transactions
- Delete transactions
- View transaction history
- Categorise transactions
- Add optional notes
- Select transaction dates
- Input validation
- User-specific transaction access

### Transaction Filtering

- Search transactions by title
- Filter by transaction type
- Filter by category
- Clear active filters
- Dynamic transaction counts based on filtered results

### Dashboard and Analytics

- Current balance
- Total income
- Total expenses
- Transaction count
- Spending by category
- Daily spending trends
- Dynamic summary calculations
- Analytics based on active filters
- Positive, negative, and neutral balance states

### User Experience

- Responsive dashboard layout
- Loading states
- Empty states
- Error states
- Success and error notifications
- Custom delete confirmation modal
- Edit and cancel-edit functionality
- Form validation
- Visual distinction between income and expenses
- Responsive layout for different screen sizes

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Flask | Web framework and REST API |
| MySQL | Relational database |
| mysql.connector | MySQL database connectivity |
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive design |
| JavaScript (ES6) | Frontend functionality |
| Flask-JWT-Extended | JWT authentication |
| Werkzeug | Password hashing |
| python-dotenv | Environment variable management |
| Postman | API testing |
| Git | Version control |
| GitHub | Repository hosting |

---

## Project Structure

```text
Where-did-my-money-go/
│
├── backend/
│   ├── routes/
│   │   ├── auth.py
│   │   ├── transactions.py
│   │   └── analytics.py
│   │
│   ├── app.py
│   └── database.py
│
├── frontend/
│   ├── index.html
│   ├── register.html
│   ├── dashboard.html
│   │
│   ├── css/
│   │   └── style.css
│   │
│   └── js/
│       ├── app.js
│       ├── auth.js
│       ├── login.js
│       ├── register.js
│       ├── analytics.js
│       ├── transactions.js
│       ├── filters.js
│       ├── modal.js
│       └── notifications.js
│
├── screenshots/
│   ├── login.png
│   ├── dashboard.png
│   └── edit-transaction.png
│
├── postman/
│   ├── collections/
│   └── globals/
│
├── .gitignore
├── .gitattributes
├── requirements.txt
└── README.md
```

### Backend

The backend handles authentication, database communication, transaction management, and analytics.

| File | Responsibility |
|---|---|
| `app.py` | Flask application entry point, JWT configuration, CORS, route registration, and frontend page routes |
| `database.py` | MySQL connection management |
| `auth.py` | User registration and login |
| `transactions.py` | Transaction CRUD endpoints |
| `analytics.py` | Financial analytics endpoints |

### Frontend

The frontend communicates with the Flask API using JavaScript's Fetch API.

| File | Responsibility |
|---|---|
| `index.html` | Login page |
| `register.html` | Registration page |
| `dashboard.html` | Main application dashboard |
| `style.css` | Application styling and responsive design |
| `app.js` | Application initialisation and event listeners |
| `auth.js` | Authentication, session handling, and logout |
| `login.js` | Login functionality |
| `register.js` | Registration functionality |
| `transactions.js` | Transaction loading, creation, editing, deletion, and display |
| `filters.js` | Transaction search and filtering |
| `analytics.js` | Dashboard calculations and financial analytics |
| `modal.js` | Delete confirmation modal |
| `notifications.js` | Frontend notification system |

### Postman

The repository includes Postman collection and environment files used during backend API development and testing.

---

## Database Design

The application uses a relational MySQL database named `track_money`.

The database contains three primary tables:

```text
user
 │
 │ 1
 │
 │ Many
 ▼
transaction
 ▲
 │ Many
 │
 │ 1
category
```

### Tables

**`user`**

Stores registered application users.

**`category`**

Stores transaction categories.

**`transaction`**

Stores income and expense transactions and connects them to users and categories.

### Relationships

- One user can have many transactions.
- One category can contain many transactions.
- Every transaction belongs to one user.
- Every transaction belongs to one category.

JWT authentication identifies the authenticated user, while database queries restrict transaction access to that user.

---

## REST API

The Flask backend exposes REST API endpoints for authentication, transaction management, and financial analytics.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Authenticate a user and receive a JWT |

### Transactions

| Method | Endpoint | Description |
|---|---|---|
| GET | `/transactions` | Retrieve the authenticated user's transactions |
| GET | `/transactions/<id>` | Retrieve a specific transaction |
| POST | `/transactions` | Create a transaction |
| PUT | `/transactions/<id>` | Update a transaction |
| DELETE | `/transactions/<id>` | Delete a transaction |

### Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/analytics/summary` | Retrieve financial summary data |
| GET | `/analytics/categories` | Retrieve spending grouped by category |
| GET | `/analytics/trend` | Retrieve daily spending totals |

Transaction and analytics endpoints require a valid JWT access token.

---

## API Testing

The backend was tested independently using Postman before and during frontend integration.

Testing covered:

- User registration
- Duplicate registration
- User login
- Invalid login attempts
- JWT authentication
- Protected routes
- Missing authentication tokens
- Transaction CRUD operations
- User transaction isolation
- Analytics endpoints
- Input validation
- Error handling
- Expired authentication tokens

Testing the backend independently helped verify API functionality before relying on the frontend.

---

## Security

The application includes several basic security measures:

- Passwords are stored as Werkzeug password hashes rather than plain text.
- JWT authentication protects transaction and analytics API routes.
- JWT secrets and database credentials are stored in environment variables.
- The `.env` file is excluded from Git using `.gitignore`.
- User-specific database queries prevent users from accessing another user's transactions.
- Input validation is performed for authentication and transaction data.
- Flask debug mode is disabled in the current application configuration.

This project is intended for learning and portfolio demonstration rather than production deployment.

---

## Getting Started

### Prerequisites

Before running the application, make sure you have:

- Python installed
- MySQL Server installed and running
- Git installed
- A MySQL database configured for the application

### 1. Clone the repository

```bash
git clone https://github.com/Rhema-M/Where-did-my-money-go.git
cd Where-did-my-money-go
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**Windows Command Prompt / PowerShell**

```bash
venv\Scripts\activate
```

**Git Bash**

```bash
source venv/Scripts/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure MySQL

Create the required MySQL database and tables.

The application currently uses the database:

```text
track_money
```

Make sure the MySQL server is running.

Configure the environment variables required by the backend:

```text
DB_HOST=
DB_USER=
DB_PASSWORD=
DB_NAME=track_money
JWT_SECRET_KEY=
```

Do not commit your `.env` file or expose database credentials and secret keys in the repository.

### 6. Start the Flask server

From the project root:

```bash
cd backend
python app.py
```

The application runs locally at:

```text
http://127.0.0.1:5000
```

The login page is available at:

```text
http://127.0.0.1:5000/
```

### 7. Use the application

Register an account, log in, and use the dashboard to create and manage transactions.

---

## What I'm Learning

This project has provided practical experience with several areas of full-stack software development:

- REST API architecture
- CRUD operations
- JWT authentication
- Password hashing
- Relational database design
- SQL and foreign keys
- Flask Blueprints
- API authentication and authorisation
- Frontend API integration
- Asynchronous JavaScript
- Client-side filtering
- Dynamic dashboard calculations
- Error and loading-state handling
- Git and GitHub workflows
- API testing with Postman
- Debugging and incremental development
- Frontend code organisation

Each feature was implemented incrementally to understand not only how it works independently, but also how it fits into the larger application architecture.

---

## Future Improvements

Possible future additions include:

- Budget tracking
- Savings goals
- Recurring transactions
- Advanced financial analytics
- CSV and PDF export
- Additional dashboard visualisations
- Password reset
- User settings
- Additional account features

These features are outside the scope of the current version.

---

## Author

**Rhema Miller**

Computer Systems Engineering Student  
Aspiring Full-Stack Developer

---

## Project Status

The core application is complete as a **full-stack local development and portfolio project**.

The backend, MySQL database integration, authentication, transaction management, frontend dashboard, filtering, analytics, API testing, and application testing have been completed.

The project is not currently deployed. Its purpose is to demonstrate the development process and the practical full-stack skills gained while building the application.
