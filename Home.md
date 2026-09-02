<div align="center">

# MFC Youth Area Management System

### Official Wiki & Project Documentation

**Offline Area Management • C# • Windows Forms • SQLite**

<br>

![Status](https://img.shields.io/badge/Status-Public%20Beta-blue)
![Version](https://img.shields.io/badge/Version-v2.0.3-green)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)
![Database](https://img.shields.io/badge/Database-SQLite-blue)

</div>

---

# Welcome

Welcome to the official documentation for the **MFC Youth Area Management System**.

The MFC Youth Area Management System is an offline Windows desktop application designed to help manage MFC Youth area information through a centralized local database.

The system provides tools for managing:

- Members
- Chapters
- Services
- Member Service Assignments
- Events
- Participant Registrations
- Attendance
- Payment Information
- Dashboard Statistics
- Reports

> [!NOTE]
> The project is currently in **Public Beta** and remains under active development. Features, interfaces, and internal systems may continue to change as development progresses toward the official stable release.

---

# Project Status

| Information | Details |
| --- | --- |
| **Current Development Version** | `v2.0.3` |
| **Release Stage** | Public Beta |
| **Development Status** | Active |
| **Platform** | Windows |
| **Programming Language** | C# |
| **Framework** | .NET / Windows Forms |
| **Database** | SQLite |
| **Installer** | Inno Setup |
| **Version Control** | Git |
| **Repository Hosting** | GitHub |

---

# Quick Navigation

<table>
<tr>
<td width="50%" valign="top">

### User Documentation

- [[Getting Started]]
- [[Installation Guide]]
- [[User Guide]]
- [[Dashboard]]
- [[Members]]
- [[Chapters]]
- [[Services]]
- [[Events]]
- [[Participant Registration]]
- [[Reports]]
- [[Troubleshooting]]

</td>

<td width="50%" valign="top">

### Project & Development

- [[Development Roadmap]]
- [[Release History]]
- [[Versioning]]
- [[Technology Stack]]
- [[Project Structure]]
- [[Database]]
- [[Development Guide]]
- [[Building and Publishing]]
- [[Security and Privacy]]
- [[FAQ]]

</td>
</tr>
</table>

---

# About the System

The **MFC Youth Area Management System** was created to provide a centralized way of managing records that would otherwise need to be maintained through separate spreadsheets, documents, forms, and other files.

The application is primarily designed for **offline use**, allowing area information to remain accessible without requiring a constant internet connection.

### Core Objectives

The system aims to:

- Centralize important area records
- Simplify member management
- Organize chapters and services
- Track member service assignments
- Manage events and participants
- Record attendance and payment information
- Provide useful statistics and summaries
- Improve accessibility of area information
- Maintain records through a local SQLite database
- Provide a simple and consistent Windows desktop experience

---

# Main Features

## Member Management

Manage MFC Youth member records through a centralized database.

Member information can be created, viewed, updated, searched, and maintained directly inside the application.

---

## Chapter Management

Create and maintain chapters that are used throughout the system.

Chapter records can also be referenced when managing members and event participants.

---

## Service Management

Create and manage available MFC Youth services.

Members can be assigned to their respective services through the application's service assignment system.

---

## Member Service Assignments

Track which members are currently assigned to particular services.

This provides a clearer view of service participation without needing to maintain separate records.

---

## Events Management

Create and manage MFC Youth events directly inside the system.

Event information may include:

- Event Name
- Description
- Registration Information
- Venue
- Date and Time
- Attendance
- Participant Records
- Registration Summary
- Event Summary

---

## Participant Registration

Register participants directly under an event.

Participant information may include:

| Information | Description |
| --- | --- |
| **First Name** | Participant's first name |
| **Last Name** | Participant's last name |
| **Middle Initial** | Optional middle initial |
| **Age** | Participant age |
| **Contact Number** | Contact information |
| **Address** | Participant address |
| **Chapter** | Registered chapter |
| **Service** | Registered service |
| **Mode of Payment** | Payment method |
| **Payment Status** | Paid or Not Paid |

---

## Dashboard

The Dashboard provides a quick overview of important information stored in the system.

It includes summary information for areas such as:

- Members
- Chapters
- Services
- Events
- Other system statistics

The Dashboard is currently receiving additional improvements as part of **v2.0.3**.

---

## Reports

The Reports module provides organized views of information stored inside the system.

Future versions may continue expanding reporting and analytics capabilities.

---

## Search

Search functionality makes it easier to locate records throughout the system without manually browsing large amounts of data.

---

## Local Database

The system uses **SQLite** as its local database.

This allows the application to operate without requiring a dedicated database server or permanent internet connection.

> [!TIP]
> Because the application is designed around a local database, users should always take care when moving, deleting, or manually modifying application data.

---

# Current Development

## v2.0.3 — Dashboard Summary & UI Polish

The current development cycle is focused on improving the main Dashboard and continuing general UI refinement.

### Development Progress

- [ ] Add month-over-month Dashboard Summary statistics
- [ ] Add green indicators for increases
- [ ] Add red indicators for decreases
- [ ] Improve Dashboard Summary presentation
- [ ] Add additional useful Dashboard information
- [ ] Continue UI polish
- [ ] Continue stability testing
- [ ] Fix discovered bugs and inconsistencies

### Dashboard Statistics

The Dashboard will display changes compared with the previous month.

Example:

| Statistic | Current | Change |
| --- | ---: | ---: |
| Members | 125 | `+8` |
| Events | 6 | `+2` |
| Participants | 98 | `-4` |

An **increase** will be represented using a green indicator.

A **decrease** will be represented using a red indicator.

> [!IMPORTANT]
> **Backup & Restore is currently deferred.**
>
> It is no longer part of the immediate pre-release development sequence and will be revisited at a later stage, most likely around or after the official stable release.

For the complete development sequence, see the [[Development Roadmap]].

---

# Versioning

The MFC Youth Area Management System uses a structured versioning system.

| Example | Release Type | Purpose |
| --- | --- | --- |
| `v1 → v2 → v3` | Major Release | Large system changes and major milestones |
| `v2.1 → v2.2 → v2.3` | Feature Release | New features and larger updates |
| `v2.0.1 → v2.0.2 → v2.0.3` | Minor Release | Fixes, optimization, stability, and polish |

### Version Example

```text
v2.0.3
│ │ │
│ │ └──── Minor update / fixes / polish
│ └────── Feature release
└──────── Major version