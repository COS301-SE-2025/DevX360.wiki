This page explains how to set up the frontend of **DevX360** and how DORA metrics are visualized.  

---

## Frontend Setup

The frontend is built with **React + Vite**, styled with **TailwindCSS**, and uses **Recharts** for DORA metric dashboards. It communicates with the backend via REST API endpoints.

### 1. Prerequisites
- Node.js (v18+)
- npm or yarn
- Backend server running 

---
## Technical Architecture Sections
### 1. Component Breakdown
- Authentication Components - Login, Register, Profile management components and their props
- Team Management Components - Team creation, joining, member management UI components
- DORA Dashboard Components - Specific chart components, metric cards, data visualization structure
- RBAC Implementation - How role-based access control is handled in the frontend (Creator vs Member views)
---
### 2. Routing & Navigation
- Route Structure - All application routes and their corresponding components
- Protected Routes - How authentication and role-based routing works
- Sidebar Navigation - Dynamic menu rendering based on user permissions
---
### 3. State Management
- User Authentication State - How login/logout state is managed
- Team Data Management - How team information and switching between teams works
- Metrics Data Flow - How DORA metrics are fetched, cached, and updated
- Theme Management - Light/dark mode implementation

