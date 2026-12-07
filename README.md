# Soryouth CRM
### A Unified Workflow Management Platform for Solar EPC Companies

Soryouth CRM is a customized Customer Relationship Management platform designed specifically for Solar EPC (Engineering, Procurement, and Construction) businesses. It streamlines the complete business workflow, from lead acquisition and client management to proposal generation, deal tracking, and project handover.

The platform replaces fragmented spreadsheets, manual documentation, and disconnected communication workflows with a centralized, automated business management system.

---

## 🚀 Key Features

### 1. Dashboard & Analytics
- Real-time business performance KPIs.
- Active leads, total clients, deals won, and dropped leads.
- Sales performance analytics and interactive charts.
- Employee leaderboards and user activity tracking.
- Attendance tracking with punch-in and punch-out functionality.

### 2. Lead Management
- Centralized lead management system.
- Manual lead creation and bulk Excel import.
- Lead assignment and status tracking.
- Detailed lead profiles with activity history.
- Follow-up task scheduling.
- File attachments and electricity bill management.
- Dropped lead tracking and reactivation.
- Bulk lead operations.

### 3. Client Management
- Centralized client database.
- Lead-to-client conversion.
- Complete client activity and deal history.
- Client-specific document management.
- Client archiving and inactive client management.

### 4. Deal & Project Management
- Kanban-based deal pipelines.
- Dedicated pipelines for Solar PV Plant and Annual Maintenance Contracts (AMC).
- Drag-and-drop deal stage management.
- Project progress tracking.
- Automated AMC creation linked to solar installation deals.
- Deal-specific activity tracking.

### 5. Custom Proposal & Documentation Engine
One of the core components of Soryouth CRM is its automated document generation system.

Features include:
- Template-based DOCX proposal generation.
- Dynamic placeholder replacement using client and project data.
- Automated financial calculations, including GST and savings.
- Dynamic solar generation and financial charts.
- Batch proposal generation.
- PDF and DOCX output.
- Custom document types and reusable templates.
- Centralized document management.

### 6. Task & Ticket Management
- Customer-specific follow-up tasks.
- General task creation and assignment.
- Customer support ticket management.
- Task prioritization and status tracking.
- Notifications for upcoming and overdue tasks.

### 7. User Management & Security
- Secure JWT-based authentication.
- Role-Based Access Control (RBAC).
- Configurable role permissions.
- User-specific data visibility.
- Administrative user management.

### 8. System-wide Features
- Universal search across leads and clients.
- Responsive interface for desktop and mobile.
- AWS S3 cloud file storage.
- Centralized activity tracking.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Node.js, Next.js API Routes |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JSON Web Tokens (JWT) |
| Document Processing | Python |
| Document Generation | DOCX Templates |
| PDF Conversion | LibreOffice |
| Python API Server | Flask / Python Microservice |
| Python Application Server | Gunicorn |
| Cloud Storage | Amazon S3 |
| Deployment | Ubuntu VPS |
| Reverse Proxy | Nginx |
| Process Management | PM2 |

---

## 🏗️ System Architecture

The application follows a modular full-stack architecture.

```text
                 USERS
                   |
                   v
          Next.js Web Application
             (React + TypeScript)
                   |
                   v
             Backend API
              (Node.js)
                   |
          +--------+--------+
          |        |        |
          v        v        v
      PostgreSQL  Python   AWS S3
      Database    Service  Storage
                     |
                     v
              Document Engine
                     |
              DOCX Generation
                     |
                LibreOffice
                     |
                  PDF/DOCX
```

### Application Components

- **Frontend:** Provides the user interface and business workflow management.
- **Backend:** Handles application logic, authentication, API requests, and database operations.
- **PostgreSQL:** Stores structured application data.
- **Python Microservice:** Handles document generation and processing.
- **LibreOffice:** Converts generated DOCX documents into PDF format.
- **AWS S3:** Stores uploaded files and generated documents.

---

## ⚙️ Installation & Setup

### Prerequisites

Ensure the following are installed:

- Node.js and npm
- Python 3 and pip
- PostgreSQL
- Git
- LibreOffice (for document conversion)

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Soryouth-CRM
```

### 2. Install Node.js Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root.

Add the required configuration:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/database_name"

# Authentication
JWT_SECRET="your-secret-key"

# AWS S3 Configuration
AWS_ACCESS_KEY_ID="your-access-key"
AWS_SECRET_ACCESS_KEY="your-secret-key"
AWS_REGION="your-region"
AWS_BUCKET_NAME="your-bucket-name"

# Python Microservice
PYTHON_SERVICE_URL="http://127.0.0.1:8000"
```

**Note:** The variables above are illustrative. Check the application source code for the exact environment variable names and additional configuration required by your version.

Never commit production credentials or `.env` files to GitHub.

### 4. Configure PostgreSQL

Create a database:

```sql
CREATE DATABASE soryouth_crm;
```

Update the `DATABASE_URL` in your `.env` file accordingly.

### 5. Configure Prisma

Generate the Prisma Client:

```bash
npx prisma generate
```

Apply database migrations:

```bash
npx prisma migrate deploy
```

### 6. Set Up the Python Microservice

Navigate to the Python microservice directory:

```bash
cd python_microservice
```

Create a virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Python service:

```bash
gunicorn -w 2 -b 127.0.0.1:8000 app:app
```

Replace `app:app` with the appropriate module and application object if required.

### 7. Build and Run Next.js

Return to the project root:

```bash
npm run build
```

Start the production application:

```bash
npm start
```

The application will typically be accessible at:

```text
http://localhost:3000
```

---

## 🌐 Production Deployment

Soryouth CRM can be deployed on an Ubuntu VPS.

Recommended deployment components:

- **PM2:** Keeps the Next.js application running.
- **Gunicorn:** Runs the Python microservice.
- **Nginx:** Acts as a reverse proxy for incoming requests.
- **Certbot:** Configures SSL certificates when a valid domain is available.
- **PostgreSQL:** Production database server.
- **AWS S3:** Cloud-based document and file storage.

### Example PM2 Commands

```bash
npm run build

pm2 start npm --name soryouth-crm -- start

pm2 save
```

For subsequent deployments:

```bash
git pull origin main
npx prisma generate
npx prisma migrate deploy
npm run build
pm2 restart soryouth-crm
```

---

## 🔒 Security Considerations

- Store credentials in environment variables.
- Never expose AWS credentials in frontend code.
- Enforce role-based permissions on the server.
- Validate and sanitize user inputs.
- Use secure authentication and authorization mechanisms.
- Configure HTTPS for production deployments.
- Restrict direct public access to internal services such as PostgreSQL and the Python microservice.
- Maintain regular database backups.

---

## 🔮 Future Enhancements

- AI-based lead scoring and sales prediction.
- Integration with IndiaMART, Justdial, and other lead sources.
- Integration with solar design and simulation tools.
- Automated email and WhatsApp follow-ups.
- Mobile application for field engineers.
- Advanced business intelligence and analytics.
- AI-assisted proposal generation.

---

## 🎯 Project Objective

Soryouth CRM aims to simplify and automate operational workflows within the solar EPC industry by integrating customer relationship management, sales operations, proposal generation, and project tracking into one unified platform.

**From Lead Generation to Project Handover — Everything in One Place.**

---

## 👥 Team

**Team Name:** The Tech Savages

**Institution:** G. V. Acharya Institute of Engineering & Technology

**Project:** Soryouth CRM

---

## 📄 License & Usage

This project was developed as a customized CRM solution for solar EPC business operations.

Usage, redistribution, and modification rights are subject to the applicable project agreement and licensing terms.
