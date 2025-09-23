This page explains how to set up the frontend of **DevX360** and how DORA metrics are visualized.  
Author: **Sipho Sehlapelo** (Frontend Engineer)

---

## Frontend Setup

The frontend is built with **React + Vite**, styled with **TailwindCSS**, and uses **Recharts** for DORA metric dashboards. It communicates with the backend via REST API endpoints.

### 1. Prerequisites
- Node.js (v18+)
- npm or yarn
- Backend server running 

---
### 2. Component Breakdown
- Authentication Components - Login, Register, Profile management components and their props
- Team Management Components - Team creation, joining, member management UI components
- DORA Dashboard Components - Specific chart components, metric cards, data visualization structure
- RBAC Implementation - How role-based access control is handled in the frontend (Creator vs Member views)