# 📊 Inventory Management Dashboard


A comprehensive full-stack inventory management system built to demonstrate modern web development practices and cloud deployment expertise. This application provides real-time inventory tracking, analytics, and management capabilities with a focus on scalability and user experience.

**📧 Contact:** jaijain606@gmail.com

---

##  Project Overview

I developed this enterprise-grade inventory management system to showcase my full-stack development capabilities, from designing scalable database schemas to deploying production-ready applications on AWS cloud infrastructure. The project emphasizes clean code architecture, type safety, and modern development practices.

### Key Objectives
- Build a production-ready application handling complex business logic
- Implement scalable cloud architecture using AWS services
- Create an intuitive, responsive user interface
- Demonstrate proficiency in modern JavaScript/TypeScript ecosystem
- Apply industry best practices for security and performance

---

## Technology Stack

### Frontend
- **Next.js 14** - Leveraging the App Router for server-side rendering and optimal performance
- **TypeScript** - Ensuring type safety and reducing runtime errors
- **Redux Toolkit** - Managing complex application state with Redux Toolkit Query for efficient data fetching
- **Tailwind CSS** - Building a responsive, modern UI with utility-first CSS
- **Material-UI Data Grid** - Handling large datasets with advanced filtering and sorting
- **Recharts** - Creating interactive data visualizations

### Backend
- **Node.js & Express** - Building a robust RESTful API
- **Prisma ORM** - Type-safe database queries and migrations
- **PostgreSQL** - Relational database for data integrity and complex queries

### Cloud Infrastructure (AWS)
- **EC2** - Hosting the Node.js backend with scalable compute resources
- **RDS** - Managing PostgreSQL database with automated backups
- **S3** - Storing static assets and file uploads
- **Amplify** - Deploying frontend with CI/CD pipeline
- **API Gateway** - Managing and securing API endpoints

---

##  Features Implemented

### 📈 Real-Time Dashboard
- Designed and implemented interactive dashboards displaying key performance indicators
- Integrated multiple data sources to provide comprehensive business insights
- Created dynamic charts showing sales trends, popular products, and expense breakdowns

### 📦 Product Management
- Developed full CRUD operations for product inventory
- Implemented advanced search and filtering capabilities
- Built rating system and stock level monitoring

### 📋 Inventory Tracking
- Created real-time inventory monitoring system
- Implemented low-stock alerts and notifications
- Developed inventory valuation and historical tracking

### 👥 User Management
- Built user authentication and role-based access control
- Designed user profile management interface
- Implemented activity logging for audit trails

### 💰 Expense Management
- Developed comprehensive expense tracking system
- Created category-based expense analysis
- Built date-range filtering and reporting features

### ⚙️ Application Settings
- Implemented theme customization (light/dark mode)
- Created user preference management
- Built configurable dashboard layouts

---

## 🏗️ System Architecture

I designed the application with a three-tier architecture ensuring separation of concerns and scalability:

```
Frontend (Next.js + Redux)
    ↓
API Gateway (AWS)
    ↓
Backend (Node.js + Express + Prisma)
    ↓
Database (PostgreSQL on RDS) + Storage (S3)
```

### Architecture Decisions
- **Client-Side State Management**: Chose Redux Toolkit for predictable state updates and Redux Toolkit Query for optimized data fetching
- **Server-Side Rendering**: Implemented Next.js App Router for improved SEO and initial load performance
- **Database Design**: Normalized schema design with proper indexing for query optimization
- **Cloud Deployment**: Selected AWS services for reliability, scalability, and industry-standard practices

---

## 📊 Database Design

I designed a normalized database schema with the following entities:

- **Products** - Core inventory items with pricing and stock information
- **Sales** - Transaction records with customer and product relationships
- **Purchases** - Vendor purchase orders and inventory replenishment
- **Expenses** - Business expense tracking with categorization
- **Users** - User accounts with authentication details
- **Summary Tables** - Pre-aggregated data for dashboard performance

The schema ensures data integrity through foreign key relationships and implements proper indexing for query performance.

---

## 🚀 Local Development Setup

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- Git

### Backend Setup

```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# Set up environment variables
# Create .env file with:
# DATABASE_URL="postgresql://user:password@localhost:5432/inventory_db"
# PORT=8000

# Generate Prisma client
npx prisma generate

# Push schema to database
npx prisma db push

# Seed database with sample data
npm run seed

# Start server
npm run dev
```

### Frontend Setup

```bash
# Navigate to client directory
cd client

# Install dependencies
npm install

# Set up environment variables
# Create .env.local with:
# NEXT_PUBLIC_API_BASE_URL=http://localhost:8000

# Start development server
npm run dev
```

Visit `http://localhost:3000` to view the application.

---

## 🌐 AWS Deployment

I deployed this application using multiple AWS services:

### Deployment Process

1. **Database Setup (RDS)**
   - Provisioned PostgreSQL instance
   - Configured security groups and networking
   - Set up automated backups

2. **Backend Deployment (EC2)**
   - Launched Ubuntu server instance
   - Configured Node.js environment
   - Set up PM2 for process management
   - Configured Nginx as reverse proxy

3. **Frontend Deployment (Amplify)**
   - Connected GitHub repository
   - Configured build settings
   - Set up environment variables
   - Enabled continuous deployment

4. **Storage Setup (S3)**
   - Created S3 buckets for static assets
   - Configured CORS policies
   - Set up lifecycle rules

### Cost Optimization
- Implemented AWS Free Tier resources where possible
- Configured auto-scaling policies
- Set up billing alerts and cost monitoring

---

## 🎓 Technical Skills Demonstrated

### Full-Stack Development
- Modern React development with Next.js 14 App Router
- Advanced TypeScript usage for type safety
- State management with Redux Toolkit
- RESTful API design and implementation
- Database schema design and optimization with Prisma

### Cloud & DevOps
- AWS services configuration and management
- CI/CD pipeline implementation
- Server administration on Linux
- Database management with RDS
- Cost-effective cloud architecture design

### Software Engineering
- Component-based architecture
- Responsive design implementation
- Error handling and validation
- Git version control
- Code organization and modularity
- Performance optimization

---


---

## 🔄 API Endpoints

I designed a RESTful API with the following endpoints:

### Products
- `GET /products` - Retrieve all products with pagination
- `POST /products` - Create new product
- `GET /products/search` - Search products with filters

### Dashboard
- `GET /dashboard` - Fetch aggregated dashboard metrics

### Users
- `GET /users` - Retrieve user list

### Expenses
- `GET /expenses` - Get expenses with category filtering

---

## 🔒 Security Implementation

- Environment variable management for sensitive data
- Input validation and sanitization
- SQL injection prevention through Prisma ORM
- CORS configuration for API security
- Secure database connections

---

## 📈 Challenges & Solutions

### Challenge 1: Complex State Management
**Solution**: Implemented Redux Toolkit with RTK Query for efficient data fetching and caching, reducing unnecessary API calls.

### Challenge 2: AWS Cost Management
**Solution**: Configured AWS Free Tier resources strategically and implemented billing alerts to monitor spending.

### Challenge 3: Database Query Performance
**Solution**: Designed optimized database schema with proper indexing and created pre-aggregated summary tables for dashboard queries.

### Challenge 4: Responsive Design
**Solution**: Utilized Tailwind CSS utility classes and implemented mobile-first design approach.

---

## 🚀 Future Enhancements

- [ ] Implement JWT-based authentication system
- [ ] Add real-time notifications using WebSockets
- [ ] Integrate AI/ML for inventory forecasting
- [ ] Develop mobile application using React Native
- [ ] Add comprehensive unit and integration tests
- [ ] Implement multi-language support (i18n)
- [ ] Add advanced analytics and reporting features

---

## 📞 Contact

**Jai Jain**
- Email: jaijain606@gmail.com
- GitHub: [@jai-jain1](https://github.com/jai-jain1)
- LinkedIn: []

---

## 📄 License

This project is available for educational and portfolio purposes.

---

**Built with dedication to demonstrate modern full-stack development capabilities and cloud deployment expertise.**