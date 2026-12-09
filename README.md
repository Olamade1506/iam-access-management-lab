# IAM Access Management Lab

## Project Overview

This project demonstrates the fundamentals of Identity and Access Management (IAM) through a fictional company environment.

The objective is to understand how organizations create user accounts, assign permissions, manage access approvals, and conduct periodic access reviews.

## Learning Objectives

- Understand Identity and Access Management (IAM).
- Learn Role-Based Access Control (RBAC).
- Apply the principle of least privilege.
- Understand user account lifecycle management.
- Practice access reviews and audit documentation.

## Fictional Company Scenario

A company has three departments:

- Finance
- Human Resources
- Information Technology

Employees require different levels of system access depending on their job responsibilities.

## Sample User Access Matrix

| User | Department | Role | Access |
|---|---|---|---|
| John Smith | Finance | Finance Analyst | Finance system |
| Mary Johnson | HR | HR Specialist | HR system |
| David Brown | IT | IT Support | IT support tools |
| Sarah Wilson | Finance | Finance Manager | Finance system and approvals |

All users and information in this project are fictional.

## Security Principles

### 1. Least Privilege
Users should receive only the permissions required to perform their jobs.

### 2. Role-Based Access Control
Permissions are assigned according to defined job roles.

### 3. Access Reviews
User permissions should be reviewed periodically to identify unnecessary or inappropriate access.

### 4. Account Lifecycle Management
Access should be created, modified, or removed when an employee joins, changes roles, or leaves the organization.

## Project Status

🚧 In Progress

Future exercises will include:

- User account creation
- Permission assignment
- Access modification
- Employee termination and access removal
- Access review
- Audit evidence documentation
  
- ## Role-Based Access Control (RBAC)

RBAC is a security approach that assigns system permissions according to an employee's job role.

### Practical Exercise

| Employee | Job Title | Assigned Role |
|---|---|---|
| James | AP Specialist | Accounts Payable Specialist |
| Sarah | AP Manager | Accounts Payable Manager |
| Michael | HR Specialist | HR Specialist |

### Key Learning

Access should be assigned based on job responsibilities.

Employees should not receive unnecessary permissions beyond what they need to perform their duties.

This exercise demonstrates how RBAC supports the principle of least privilege.

## User Account Lifecycle Management (JML)

The Joiner-Mover-Leaver (JML) process manages employee access throughout their employment.

### 1. Joiner
Create a new user account and assign approved permissions based on job responsibilities.

### 2. Mover
Review existing permissions, remove unnecessary access, and assign new permissions based on the employee's updated role.

### 3. Leaver
Disable or remove system access according to the approved offboarding process.

### Security Principles Learned

- Least Privilege
- Role-Based Access Control (RBAC)
- Access Provisioning
- Access Revocation
- User Access Reviews

### Practical Learning

This exercise demonstrated how employee job changes affect system permissions and why access must be reviewed throughout the employee lifecycle.

All scenarios use fictional company information.

## User Access Reviews and Audit Evidence

### User Access Reviews

User access reviews help organizations confirm that employees have appropriate permissions based on their current job responsibilities.

### Practical Scenario

A fictional Finance employee transferred from HR but retained access to HR employee records.

### Identified Risk

The employee may have excessive or outdated permissions.

### Recommended Action

1. Review the employee's current job responsibilities.
2. Confirm whether HR access is still required.
3. Obtain appropriate approval.
4. Request removal of unnecessary permissions.
5. Document the completed access change.

### Audit Evidence

Examples include:

- User access review reports.
- Manager approval records.
- Access change requests.
- Evidence of completed access removal.

### Key Concepts Learned

- User Access Reviews
- Access Recertification
- Excessive Permissions
- Audit Evidence
- Access Controls
- Segregation of Duties (SoD)

All scenarios use fictional information for educational purposes.


## Disclaimer

This is an educational project using fictional data. It does not contain confidential company information or actual production system configurations.
