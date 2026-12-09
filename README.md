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

## 1. Principle of Least Privilege

This is one of the most important cybersecurity principles.

Principle of Least Privilege (PoLP): Give every user only the minimum access necessary to perform their job.

Here's why the other options are not appropriate:

A. View and process invoices: Correct. Access matches his responsibilities.

B. Full administrator access: Too much access. It creates unnecessary security risk.

C. Approve payments: Not authorized by his job responsibilities.
  
## 2. Role-Based Access Control (RBAC)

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

## 3. User Account Lifecycle Management (JML)

The Joiner-Mover-Leaver (JML) process manages employee access throughout their employment.

### i. Joiner
Create a new user account and assign approved permissions based on job responsibilities.

### ii. Mover
Review existing permissions, remove unnecessary access, and assign new permissions based on the employee's updated role.

### iii. Leaver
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

## 4. User Access Reviews and Audit Evidence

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

## 5. Segregation of Duties (SoD)

### What is Segregation of Duties?

Segregation of Duties (SoD) is a security control that separates important responsibilities among different employees to reduce the risk of fraud, errors, and unauthorized transactions.

### Why SoD Matters

When one employee has control over an entire business process, they may be able to perform unauthorized activities without independent review.

SoD helps organizations:
- Prevent fraud and unauthorized transactions.
- Reduce errors.
- Prevent employees from having conflicting permissions.
- Improve internal controls and accountability.

### Practical SAP / ERP Scenario

Consider an Accounts Payable process involving four activities:

1. Create vendors.
2. Enter invoices.
3. Approve invoices.
4. Release payments.

If one employee can perform all four activities, this creates a potential security risk.

A better approach is to separate these responsibilities among different employees.

| Employee | Responsibility |
|---|---|
| John | Create vendors |
| Mary | Enter invoices |
| Peter | Approve invoices |
| Sarah | Release payments |

### IAM Analyst Responsibilities

An IAM Analyst may:
- Review user permissions for conflicting responsibilities.
- Identify potential SoD violations.
- Compare user access against company security policies.
- Coordinate with business owners to resolve access conflicts.
- Maintain documentation and audit evidence.

### Compensating Controls

When duties cannot be fully separated, an organization may introduce additional safeguards, such as independent management reviews and documented approvals.

### Key Learning

Segregation of Duties reduces the risk of fraud, errors, and unauthorized activities by ensuring that critical business responsibilities are appropriately separated.

## 6. Authentication and Authorization

### What is Authentication?

Authentication is the process of verifying a user's identity before allowing them to access a system.

Examples include:
- Username and password.
- One-time verification codes.
- Fingerprint recognition.
- Multi-Factor Authentication (MFA).

### What is Authorization?

Authorization determines what an authenticated user is allowed to access or perform within a system.

Examples include:
- Viewing invoices.
- Entering invoices.
- Approving payments.
- Accessing employee records.

### Difference Between Authentication and Authorization

| Authentication | Authorization |
|---|---|
| Verifies user identity. | Determines user permissions. |
| Answers: Who are you? | Answers: What can you do? |
| Example: Password verification. | Example: Permission to process invoices. |

### Practical SAP / ERP Scenario

An Accounts Payable employee logs into SAP using their username and password.

1. SAP verifies the employee's identity. This is authentication.
2. SAP checks the employee's assigned roles and permissions.
3. SAP allows the employee to access authorized invoice functions.
4. SAP prevents access to functions the employee is not authorized to use.

### IAM Analyst Responsibilities

An IAM Analyst may:
- Support user authentication issues.
- Review assigned user permissions.
- Troubleshoot access problems.
- Verify that access matches approved job responsibilities.
- Coordinate access changes with appropriate system owners.

### Key Learning

Authentication verifies who a user is, while authorization determines what that user is allowed to do.

## 7. Multi-Factor Authentication (MFA)

### What is Multi-Factor Authentication?

Multi-Factor Authentication (MFA) is a security method that requires users to provide two or more different authentication factors to verify their identity before accessing a system.

MFA provides additional protection beyond usernames and passwords.

### Three Authentication Factors

1. Something You Know
- Password
- PIN
- Security code

2. Something You Have
- Registered smartphone
- Security key
- Authentication token

3. Something You Are
- Fingerprint
- Facial recognition
- Other biometric characteristics

### Why MFA Is Important

MFA helps organizations:
- Reduce unauthorized account access.
- Protect sensitive company information.
- Reduce the risk associated with stolen passwords.
- Strengthen user account security.
- Add another layer of identity verification.

### Practical SAP / ERP Scenario

An Accounts Payable employee needs to access a company system.

1. The employee enters their username and password.
2. The system requests additional verification through a registered device.
3. The employee approves the legitimate login.
4. The system completes the authentication process.

If an employee receives an unexpected MFA approval request, they should deny it and report it to the IT or security team.

### IAM Analyst Responsibilities

An IAM Analyst may:
- Support MFA enrollment and access issues.
- Assist users with authentication problems.
- Help coordinate account security procedures.
- Review authentication-related access concerns.
- Follow company procedures when suspicious login activity is reported.
- Document relevant security issues and resolutions.

### Key Learning

MFA strengthens account security by requiring multiple authentication factors. It helps protect company systems even when a user's password has been compromised.

MFA reduces security risks but does not eliminate all account compromise threats.


## Disclaimer

This is an educational project using fictional data. It does not contain confidential company information or actual production system configurations.
