# Bagamoyo Sugar · Operations Control Center

**A comprehensive, single-page front-end system for shift management, staff scheduling, electric fence monitoring, and security operations at Bagamoyo Sugar Company.**

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![Status](https://img.shields.io/badge/status-production-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 🏭 Overview

The Bagamoyo Sugar Operations Control Center is a powerful, all-in-one dashboard designed for managing:

- **Shift Scheduling** – Register, assign, and track day/night shifts across multiple divisions.
- **Staff Roster** – Maintain personnel records, roles, and shift history.
- **Handover Notes** – Log shift changeover communications.
- **Shift Swap Requests** – Submit, approve, or deny staff shift swaps.
- **Electric Fence Monitoring** – Real-time zone status, electrical readings, and alarm management.
- **Alarm Center** – Centralized view of active alarms with severity filtering.
- **Security Logs** – Searchable, sortable fence monitoring logs with Excel import/export.
- **Reports & Analytics** – Generate printable reports and view performance metrics.

---

## ✨ Key Features

### 📊 Dashboard
- **Quick Stats** – Total shifts, unassigned shifts, staff count, pending swaps.
- **Current & Upcoming Shifts** – Real-time display of active shift with countdown timer.
- **Division Filter** – Filter all views by CCTV, Electric Fence, or GPS/Machine Tracking.
- **Week Preview** – Visual summary of shift coverage for the current week.
- **Latest Handover Note** – Quick access to the most recent handover communication.

### 📅 Shift Management
- **Register New Shifts** – Date, shift type, staff, division, zone, and optional notes.
- **Schedule View** – Weekly grid showing all shifts with unassigned/conflict indicators.
- **Edit Assignments** – Click any shift slot to assign or reassign staff.
- **PDF & CSV Export** – Export the full shift schedule.

### 👥 Staff Roster
- **Add/Edit Staff** – Name, role, contact, primary division.
- **Shift Counts** – Automatically tracks how many shifts each staff member has worked.
- **Delete with Confirmation** – Safely remove staff members.

### 🔄 Swap Requests
- **Request a Swap** – Swap a staff member out of a shift, optionally with a return shift.
- **Approve/Deny** – Manage pending requests with one-click actions.
- **History** – Track all swap requests with status.

### ⚡ Electric Fence Monitoring
- **KPI Cards** – Total zones, normal/warning/critical counts, active alarms, low battery, last check time.
- **Zone Grid** – Each fence zone displays:
  - Armed/Disarmed status
  - Feed, Ground, Return voltages
  - Feed Current, Battery Voltage
  - Overall Status (NORMAL / WARNING / CRITICAL)
  - Active fault alarms
- **Add/Edit Logs** – Record readings, alarm states, and action taken.
- **Excel Import** – Bulk import from `BSL Fence Shift Monitoring Log.xlsx`.
- **CSV Export** – Export all fence logs for external analysis.

### 🚨 Alarm Center
- **Active Alarms** – Live list of all active fault alarms grouped by severity.
- **History** – Recent alarm events for auditing.
- **Severity Filters** – Filter by CRITICAL, WARNING, or INFO.

### 📋 Security Logs
- **Advanced Filtering** – Search by zone, status, alarm type, date.
- **Sortable Table** – Click any column header to sort.
- **Pagination** – Browse through logs with page navigation.

### 📈 Reports & Analytics
- **One-Click Reports** – Generate PDF/print or CSV reports for:
  - Shift history
  - Staff roster
  - Handover notes
  - Fence monitoring logs
  - Alarm events
  - Swap requests
- **Analytics Dashboard** – Visual charts for:
  - Faults by fence zone
  - Alarm frequency
  - Fence health percentage
  - Battery condition
  - Management KPIs

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | Vanilla HTML5, CSS3, JavaScript |
| Icons | Font Awesome 6 |
| Fonts | Google Fonts (Inter, JetBrains Mono) |
| Data Persistence | Browser localStorage |
| Excel Import | SheetJS (xlsx) – loaded on-demand |
| Printing | window.print() with print styles |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/bagamoyo-sugar-occ.git
cd bagamoyo-sugar-occ
