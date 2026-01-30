Build a comprehensive, production-ready Computerized Maintenance Management System (CMMS) named "Ewan". The app must be a Progressive Web App (PWA) that works seamlessly on Desktop (for Admins) and Mobile (for Technicians).

### 1. Tech Stack & Design:
- Framework: React with Vite.
- Styling: Tailwind CSS (Clean, corporate blue and white theme, professional UI).
- Icons: Lucide React.
- Database: Supabase (Use local mock if needed initially, but structure it relationally).
- State Management: React Query or Context API.

### 2. User Roles & Authentication (RBAC):
Create a login system with 4 distinct roles:
1.  **Admin:** Full access to manage users, assets, and view all reports.
2.  **Department Head (Manager):** Can assign tasks to Engineers.
3.  **Engineer:** Supervises work, assigns tasks to Technicians.
4.  **Technician:** Mobile-first view. Receives tasks, updates status, uploads photos.

### 3. Database Structure (Relational):
- **Users Table:** ID, Name, Role, Department (e.g., HVAC, Electrical), Phone, Office_Number (Must be editable).
- **Locations Table:** Building, Floor, Room.
- **WorkOrders Table:** ID, Requester, Description, Category (HVAC, Electrical, Plumbing, Civil), Status (New, Assigned, In Progress, Completed), Priority, Assigned_Engineer_ID, Assigned_Technician_ID, Photos (Array of URLs), Timeline (Logs).

### 4. Key Workflows & Logic (Crucial):
- **The "Dynamic Filtering" Logic:** When creating a Work Order, if the user selects "Electrical" category, the "Assign to Engineer" dropdown must ONLY show Engineers belonging to the "Electrical" department.
- **The "Drill-down" Logic:** An Engineer receives a task, then assigns it to a Technician. The Technician sees a simplified "My Tasks" view on mobile.
- **The "Edit" Logic:** Create a "User Management" page for Admins. It must display a table of all staff. The Admin must be able to click "Edit" on any user to update their Office Number or Phone Number instantly (solving the static data issue).

### 5. UI Requirements:
- **Dashboard (Desktop):** KPI cards (Total Requests, Pending, Completed), and a recent activity feed.
- **Mobile View (Technician):** A clean list of assigned tasks. Clicking a task opens a details page with a big "Start Work" button, a "Complete" button, and a placeholder for "Upload Photo".
- **Tracking:** Visual status bar for each work order showing its progress.

### 6. Execution:
- Mock the data initially with realistic Saudi names and phone numbers.
- Ensure the app is responsive.
- Provide a clear navigation sidebar.

Build this systematically.
