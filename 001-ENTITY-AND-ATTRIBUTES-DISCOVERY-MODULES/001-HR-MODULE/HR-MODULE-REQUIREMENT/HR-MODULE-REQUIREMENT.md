# HR Module — Requirements Specification

**Project:** Employee Management System (EMS)  
**Module:** Human Resources (HR)  
**Document Type:** Business \& System Requirements  
**Status:** Draft — Under Analysis  
**Version:** 1.0  
**Last Updated:** 2026-11-16

\---

## 1\. Project Overview

The Employee Management System (EMS) is designed to manage employee-related information and operations across the company.

The system will support all company departments and branches, providing a centralized platform for employee management and access to relevant information.

The HR module is responsible for managing employee information and supporting HR-related operations.

### 1.1 Company Profile

* **Company Size:** Medium-sized company.
* **Number of Employees:** Approximately 500 employees.
* **Number of Branches:** Approximately 8 branches.
* **Number of Departments:** Approximately 12 departments.
* **System Scope:** Company-wide Employee Management System.
* **Current Development Focus:** HR Module.

## 2\. System Scope

The Employee Management System will be used across all company departments.

All company employees must be represented in the system, regardless of their department or branch.

The system will provide a common interface accessible to employees across the company. However, access to information and system functionalities will depend on the permissions assigned to each user.

The HR module will focus on employee management and HR-related operations.

### 2.1 Scope Boundaries

This document defines business and system requirements. It does not prescribe the database implementation.

The following are database engineering deliverables and will be completed during the relevant design stages:

* Entity identification.
* Attribute identification.
* Relationship identification.
* Cardinality and participation analysis.
* ER diagram and conceptual model.
* Functional dependency and candidate key analysis.
* Normalization.
* Logical database design.
* Physical database design.
* SQL implementation.
* Constraints and data integrity rules.
* Sample data and test cases.
* Query testing and optimization.
* Database performance evaluation.

\---

# 3\. Functional Requirements

## 3.1 Employee Management

* **FR-01:** The system shall allow authorized HR personnel to register new employees.
* **FR-02:** The system shall assign a unique Employee Number to each employee.
* **FR-03:** The system shall allow authorized personnel to view employee information.
* **FR-04:** The system shall allow authorized HR personnel to update employee information.
* **FR-05:** The system shall maintain employee records throughout their employment lifecycle.
* **FR-06:** The system shall allow authorized HR personnel to manage employee employment status.

## 3.2 System Users and Access Scope

* **FR-07:** The system shall provide access to all company employees across all departments.
* **FR-08:** All company employees shall be represented in the system, regardless of their department or branch.
* **FR-09:** The system shall provide a common user interface accessible to employees across all departments.
* **FR-10:** Access to employee information and system functionalities shall be controlled through assigned permissions.
* **FR-11:** Authorized users shall only be able to access information and functionalities permitted by their assigned permissions.
* **FR-12:** Employees shall not automatically receive permission to access all employee records simply because they can use the system.
* **FR-13:** The system shall provide HR personnel with role-appropriate permissions to perform HR-related operations and manage employee information according to their assigned responsibilities.

**Access clarification:** HR personnel are company employees and receive additional permissions according to their HR responsibilities. Not all HR personnel necessarily have the same access or authority. Authentication (signing in) and authorization (what a user may access or do) are separate concerns.

## 3.3 Employee Information

* **FR-14:** The system shall store employee personal information.
* **FR-15:** The system shall store employee contact information.
* **FR-16:** The system shall store employee job-related information.
* **FR-17:** The system shall maintain employee department and branch assignments.
* **FR-18:** The system shall maintain employee hiring information.
* **FR-19:** The system shall allow authorized HR personnel to review employee information.

## 3.4 Department and Branch Management

* **FR-20:** The system shall maintain information about company departments.
* **FR-21:** The system shall maintain information about company branches.
* **FR-22:** The system shall support assigning employees to departments.
* **FR-23:** The system shall support assigning employees to company branches.
* **FR-24:** The system shall allow authorized personnel to view department and branch information.

## 3.5 Employment Status Management

* **FR-25:** The system shall maintain the employment status of each employee.
* **FR-26:** The system shall support changes in employee employment status.
* **FR-27:** The system shall maintain a complete historical record of relevant employee employment status changes.

## 3.6 Employee Records and History

* **FR-28:** The system shall maintain historical records of relevant employee information changes.
* **FR-29:** The system shall allow authorized HR personnel to review employee history.
* **FR-30:** The system shall preserve relevant employee information after an employee leaves the company.

## 3.7 Assignment History

* **FR-31:** The system shall allow authorized personnel to view an employee's current and historical branch and department assignments.

## 3.8 Organizational Management and Reporting Structure

* **FR-32:** The system shall maintain the direct manager information for each employee.
* **FR-33:** The system shall support organizational reporting relationships between employees.
* **FR-34:** The system shall allow each employee to have a primary direct manager, except employees holding the highest organizational position.
* **FR-35:** The system shall support additional reporting relationships for employees with multiple active assignments.
* **FR-36:** The system shall allow authorized personnel to view employee reporting relationships.
* **FR-37:** The system shall maintain management responsibilities at the company, branch, and department levels.
* **FR-38:** The system shall support assigning responsible managers to additional employee assignments.

\---

# 4\. Employee Information Business Requirements

## 4.1 FR-14 — Employee Personal Information

**Requirement:** The system shall store employee personal information.

### Business Decisions

1. Every employee must have a full name.
2. Every employee must have a date of birth.
3. Every employee must have a gender.
4. Every employee must have a nationality.
5. Marital status is optional.
6. An employee may have one personal photo. The photo is optional.
7. Personal information can be updated by authorized HR personnel.
8. Changes to important personal information must be traceable.

### Official Identification Business Rules

1. Every employee must have at least one official identification document accepted by the company.
2. An employee may have multiple official identification documents.
3. An employee may have multiple documents of the same type, including multiple passports or national identity documents.
4. Each identification document must have a document type and identification number.
5. Each identification document must have an issuing country or issuing authority, depending on the document type.
6. Each employee must have exactly one Primary Identification Document at a time.
7. An employee may change their Primary Identification Document, while preserving information about previous documents.
8. Each identification document must have a status:

   * Valid
   * Expired
   * Cancelled
9. Expired or cancelled identification documents must not be permanently deleted from the employee's records.
10. Identification document numbers must be unique within the same document type and issuing authority, according to the company's identification validation policy.
11. Authorized HR personnel may add, update, or change an employee's identification documents.
12. Changes to identification documents must preserve relevant historical information.

## 4.2 FR-15 — Employee Contact Information

**Requirement:** The system shall store employee contact information.

### Business Decisions

1. Every employee must have at least one phone number.
2. An employee may have multiple phone numbers.
3. One phone number must be designated as the primary phone number.
4. Phone numbers do not have to be unique across employees because family members may share a phone number.
5. An employee may have one personal email address.
6. Personal email address is optional but must be unique when provided.
7. An employee may have one company email address.
8. Company email address is optional and must be unique when assigned.
9. An employee may have multiple residential addresses, but only one can be designated as the current primary address.
10. Every employee must provide at least one emergency contact.
11. An employee may have multiple emergency contacts.
12. Each emergency contact must have a name, phone number, and relationship to the employee.
13. Contact information can be updated by authorized HR personnel.

## 4.3 FR-16 — Employee Job-Related Information

**Requirement:** The system shall store employee job-related information.

### Business Decisions

1. Every employee must have a unique Employee Number.
2. Every employee must have a hire date.
3. Every employee must have an employment status.
4. Every employee must have one primary department.
5. Every employee must have one primary branch.
6. An employee may have additional assignments in other departments or branches.
7. An employee may hold multiple job roles simultaneously.
8. Every assignment must have a start date and may have an end date.
9. Every active employee must have a primary direct manager, except employees holding the highest organizational positions.
10. A manager must be an employee of the company.
11. An employee may have an employment type, such as Full-Time, Part-Time, or Temporary.
12. Every employee must have a contract type.
13. Contract start date is required when a contract exists.
14. Contract end date is optional, depending on the contract type.
15. Probation period is optional depending on the employment agreement.
16. Changes to an employee's department, branch, role, manager, or employment type must preserve the relevant employment history.
17. Management responsibilities do not automatically grant system permissions.

### Important Rules

* Each employee has exactly one primary branch and one primary department at a time.
* Additional assignments are allowed.
* An employee may have different roles across different assignments.
* Assignments must have a clear effective period.
* An employee's Employee Number must never be reassigned to another employee.
* Employment status changes must follow the approved employment status rules and be recorded in the status history.

\---

# 5\. Multiple Employee Assignments

## 5.1 BR-13 — Multiple Employee Assignments

An employee may have multiple active assignments across different branches and departments simultaneously.

* Each employee must have one primary department.
* Each employee must have one primary branch.
* Employees may have additional assignments in other departments and branches.
* Employees may hold multiple roles simultaneously, including roles within the same department or across different departments.
* Each assignment must have a start date and may have an end date.
* An employee's job role does not automatically determine their system access permissions.

## 5.2 BR-14 — Primary and Secondary Assignments

* Every employee must have one primary branch assignment.
* Every employee must have one primary department assignment.
* The system must record all secondary branch and department assignments.
* Each assignment must have a start date.
* Each assignment may have an end date.
* The system must maintain historical assignment records.
* The system must distinguish between active and ended assignments.

## 5.3 OQ-09 — Assignment Management

**Status: Resolved.**

The company allows employees to have multiple simultaneous assignments across branches, departments, and roles, subject to the business rules defined in BR-13 and BR-14.

The earlier clarification questions about multiple branches, multiple departments, multiple roles, role categories, and primary/secondary assignments are considered resolved by this decision.

\---

# 6\. Department and Branch Requirements

## 6.1 FR-20 — Department Information

**Requirement:** The system shall maintain information about company departments.

### Department Information

The system shall maintain:

* Department Code.
* Department Name.
* Department Description (optional).
* Department Status.
* Creation Date.
* Last Modification Date.

### Department Business Rules

* **BR-DEP-01:** Every department must have a unique Department Code.
* **BR-DEP-02:** Every department must have a name.
* **BR-DEP-03:** Department names must be unique within the company.
* **BR-DEP-04:** Department description is optional.
* **BR-DEP-05:** Every department must have a status: Active or Inactive.
* **BR-DEP-06:** Every department belongs to the company.
* **BR-DEP-07:** A department may operate across multiple branches.
* **BR-DEP-08:** A department may have multiple employees.
* **BR-DEP-09:** A department may exist without employees temporarily.
* **BR-DEP-10:** A department may have one designated Department Manager at a time.
* **BR-DEP-11:** The Department Manager must be an employee of the company.
* **BR-DEP-12:** An employee may manage multiple departments if officially assigned.
* **BR-DEP-13:** Department management responsibilities do not automatically grant system permissions.
* **BR-DEP-14:** Department information may be created and updated only by authorized users.
* **BR-DEP-15:** Department codes must not be reassigned to another department after deactivation.
* **BR-DEP-16:** Changing a department name does not create a new department.
* **BR-DEP-17:** Historical department information must remain identifiable after renaming or deactivation.

### Department Status Rules

|Status|Description|
|-|-|
|Active|The department is currently operating.|
|Inactive|The department is no longer operating or has been deactivated.|

Additional rules:

* A department with historical records must not be permanently deleted.
* Deactivating a department does not automatically terminate its employees.
* Active employee assignments to an inactive department must be reassigned or handled through an approved HR exception.
* Historical employee assignments must remain accessible according to access permissions.

## 6.2 FR-21 — Branch Information

**Requirement:** The system shall maintain information about company branches.

### Branch Information

The system shall maintain:

* Branch Code.
* Branch Name.
* Branch Address.
* Branch Contact Phone (optional).
* Branch Contact Email (optional).
* Branch Status.
* Creation Date.
* Last Modification Date.

### Branch Business Rules

* **BR-BRN-01:** Every branch must have a unique Branch Code.
* **BR-BRN-02:** Every branch must have a name.
* **BR-BRN-03:** Branch names must be unique within the company.
* **BR-BRN-04:** Every branch must have a physical address.
* **BR-BRN-05:** Branch contact phone is optional.
* **BR-BRN-06:** Branch contact email is optional.
* **BR-BRN-07:** Every branch must have a status: Active or Inactive.
* **BR-BRN-08:** Every branch belongs to the company.
* **BR-BRN-09:** A branch may contain multiple departments.
* **BR-BRN-10:** A branch may have multiple employees.
* **BR-BRN-11:** A branch may exist without employees temporarily.
* **BR-BRN-12:** A branch may have one designated Branch Manager at a time.
* **BR-BRN-13:** The Branch Manager must be an employee of the company.
* **BR-BRN-14:** An employee may manage multiple branches if officially assigned.
* **BR-BRN-15:** Branch management responsibilities do not automatically grant system permissions.
* **BR-BRN-16:** Branch information may be created and updated only by authorized users.
* **BR-BRN-17:** Branch codes must not be reassigned to another branch after deactivation.
* **BR-BRN-18:** Changing a branch name does not create a new branch.
* **BR-BRN-19:** Historical branch information must remain identifiable after renaming or deactivation.

### Branch Status Rules

|Status|Description|
|-|-|
|Active|The branch is currently operating.|
|Inactive|The branch is closed or has been deactivated.|

Additional rules:

* A branch with historical records must not be permanently deleted.
* Deactivating a branch does not automatically terminate its employees.
* Active employee assignments to an inactive branch must be transferred to another branch or handled through an approved HR exception.
* Historical employee assignments must remain accessible according to access permissions.

## 6.3 Shared Organizational Business Rules

* **BR-ORG-01:** All departments and branches belong to the same company.
* **BR-ORG-02:** Department Codes must be unique within departments.
* **BR-ORG-03:** Branch Codes must be unique within branches.
* **BR-ORG-04:** Department Names must be unique within departments.
* **BR-ORG-05:** Branch Names must be unique within branches.
* **BR-ORG-06:** A department may operate across multiple branches.
* **BR-ORG-07:** A branch may contain multiple departments.
* **BR-ORG-08:** An employee must have exactly one Primary Department at a time.
* **BR-ORG-09:** An employee must have exactly one Primary Branch at a time.
* **BR-ORG-10:** An employee may have additional assignments across other departments and branches.
* **BR-ORG-11:** Department and branch assignments must preserve their relevant historical information.
* **BR-ORG-12:** Changes to department or branch management responsibilities must not remove previous management history.
* **BR-ORG-13:** Department and branch management responsibilities are separate from system access permissions.
* **BR-ORG-14:** Only authorized users may create, update, or deactivate departments and branches.
* **BR-ORG-15:** Organizational units with historical records must not be permanently deleted.

## 6.4 Organizational Management Rules

### Department Manager

* A department may have one primary Department Manager at a time.
* The Department Manager must be a company employee.
* A manager may manage multiple departments.
* Department Manager assignments may change over time.
* Previous management assignments must remain historically identifiable.

### Branch Manager

* A branch may have one primary Branch Manager at a time.
* The Branch Manager must be a company employee.
* A manager may manage multiple branches.
* Branch Manager assignments may change over time.
* Previous Branch Manager assignments must remain historically identifiable.

### Management and Permissions

Holding a management responsibility does not automatically grant system permissions. System permissions must be assigned separately according to the company's access-control policies.

## 6.5 Organizational Change Management

|Change|Business Rule|
|-|-|
|Create Department|Authorized users may create a new department.|
|Create Branch|Authorized users may create a new branch.|
|Rename Department|Allowed while preserving department identity and historical references.|
|Rename Branch|Allowed while preserving branch identity and historical references.|
|Deactivate Department|Allowed after handling active employee assignments or approving an exception.|
|Deactivate Branch|Allowed after handling active employee assignments or approving an exception.|
|Change Department Manager|Allowed while preserving previous management history.|
|Change Branch Manager|Allowed while preserving previous management history.|
|Assign Department to Branch|A department may operate in multiple branches.|
|Remove Department from Branch|Allowed if active assignments and business dependencies are handled.|

\---

# 7\. Organizational Management and Reporting Structure

## 7.1 Management Responsibilities

The company organizational structure includes the following management responsibilities:

1. **Company Manager:** Responsible for managing the company as a whole.
2. **Branch Manager:** Responsible for managing a specific company branch.
3. **Department Manager:** Responsible for managing a specific department.
4. **Direct Manager:** Responsible for directly supervising an employee.
5. **Assignment Manager:** Responsible for supervising an employee's additional assignment.

One employee may hold multiple management responsibilities simultaneously.

## 7.2 Business Rules

* **BR-15:** Every active employee must have a primary direct manager, except employees holding the highest organizational position.
* **BR-16:** Additional employee assignments may have separate responsible managers.
* **BR-17:** A manager must be an employee of the company.
* **BR-18:** Reporting relationships must reflect current organizational responsibilities.
* **BR-19:** Management responsibilities may be assigned to the same employee or to different employees.
* **BR-20:** Management assignments must be associated with the relevant organizational scope.

Additional established rules:

* Every active employee must have a primary direct manager except employee(s) holding the highest organizational position.
* Additional assignments may have separate responsible managers.
* A manager must be a company employee.
* Management responsibilities and reporting relationships reflect current responsibilities.
* Management responsibilities do not automatically grant system permissions.

\---

# 8\. Employment Status Management

## 8.1 FR-27 — Employment Status History

The system shall maintain a complete historical record of all relevant employee employment status changes.

For every status change, the system shall record:

* Previous employment status.
* New employment status.
* Effective date and time of the change.
* Date and time when the change was recorded in the system.
* Reason for the change.
* User responsible for recording or executing the change.
* Related approval or supporting document reference, when applicable.
* Additional notes, when necessary.

The system shall preserve historical status records and shall not silently overwrite or delete previously recorded status changes.

The system shall distinguish between the effective date of a status change and the date on which the change was recorded.

Corrections to previously recorded status changes must preserve an auditable record of the correction.

## 8.2 Employment Status Definitions

|Status|Description|
|-|-|
|Draft|Employee record or hiring request is being prepared and has not been submitted for approval.|
|Pending Approval|Hiring request has been submitted and is awaiting approval.|
|Pre-boarding|Hiring has been approved, but the employee has not started work yet.|
|Active|Employee is currently employed and actively working.|
|On Leave|Employee is temporarily away from work under an approved leave arrangement that changes the primary employment status.|
|Suspended|Employee is temporarily suspended from work under an authorized decision.|
|Notice Period|Employee is serving a notice period before employment termination.|
|Terminated|Employment has ended through an employer-initiated termination decision.|
|Resigned|Employment has ended following the employee's resignation.|
|Retired|Employment has ended due to retirement.|
|Deceased|Employment has ended due to the employee's death.|

## 8.3 Permitted Status Transitions

|Previous Status|New Status|Condition|
|-|-|-|
|Draft|Pending Approval|Hiring request is submitted for approval.|
|Pending Approval|Draft|Hiring request is returned for modifications.|
|Pending Approval|Pre-boarding|Hiring request is approved.|
|Pending Approval|Draft|Hiring request is rejected or withdrawn, while preserving the rejection or withdrawal record.|
|Pre-boarding|Active|Employee officially starts work.|
|Active|On Leave|An approved leave arrangement requires a primary status change.|
|On Leave|Active|Employee returns to work.|
|Active|Suspended|An authorized suspension decision is issued.|
|Suspended|Active|Suspension ends or is revoked.|
|Active|Notice Period|Employee enters an approved notice period.|
|Notice Period|Resigned|Employment ends following resignation.|
|Notice Period|Terminated|Employment ends through an employer-initiated termination decision.|
|Active|Resigned|Resignation takes effect without a preceding notice period status, where permitted by company policy.|
|Active|Terminated|Immediate termination is authorized.|
|Active|Retired|Employment ends due to retirement.|
|Active|Deceased|Employee death is officially recorded.|
|Notice Period|Retired|Retirement takes effect during the notice process, subject to HR approval.|

Any transition not explicitly listed above shall be rejected unless an authorized HR decision and documented business rule permit it.

## 8.4 Employment Status Business Rules

* **BR-HR-STATUS-01:** Every employee status change must be recorded in the employee's status history.
* **BR-HR-STATUS-02:** The system must distinguish between the effective date and the system recording date of each status change.
* **BR-HR-STATUS-03:** Historical status records must not be silently overwritten or deleted.
* **BR-HR-STATUS-04:** Every status transition must follow an authorized transition rule.
* **BR-HR-STATUS-05:** Status changes requiring approval must not become effective before the required approval is granted, unless an explicitly authorized retroactive correction is recorded.
* **BR-HR-STATUS-06:** Ordinary short-term leave does not automatically change the employee's primary employment status from Active to On Leave. Such leave must be managed through the leave management process.
* **BR-HR-STATUS-07:** Employment termination must preserve the reason and effective date of employment termination.
* **BR-HR-STATUS-08:** All sensitive status changes must be auditable and attributable to an authorized user.
* **BR-HR-STATUS-09:** Corrections to historical status changes must preserve the original recorded information and the correction history.

## 8.5 Employment Status Notes and Scope

* Employment status represents the employee's overall employment relationship with the company.
* Employment status is distinct from attendance status, leave request status, payroll status, and system account status.
* A change in employment status does not automatically determine system account permissions or access termination. Those actions must follow the relevant security and access-control policies.
* Additional employment statuses may be introduced through documented HR business decisions and change management.

\---

# 9\. General Business Rules

* **BR-01:** Every employee must have a unique Employee Number.
* **BR-02:** An employee must belong to a company department. For employees with multiple assignments, one department is designated as the primary department.
* **BR-03:** An employee must be assigned to a company branch. For employees with multiple assignments, one branch is designated as the primary branch.
* **BR-04:** Employee information must be maintained accurately.
* **BR-05:** Only authorized personnel may perform restricted HR operations.
* **BR-06:** Employees must not have unrestricted access to other employees' information.
* **BR-07:** HR personnel have additional permissions according to their HR responsibilities.
* **BR-08:** Changes to important employee information must be traceable.
* **BR-09:** Employee records must be retained after employment termination.
* **BR-10:** Employment status must reflect the employee's current employment situation.
* **BR-11:** Access to employee information must follow the permissions assigned to the user.
* **BR-12:** Being a company employee does not automatically grant permission to access all system information.

\---

# 10\. Non-Functional Requirements

* **NFR-01 — Security:** The system shall protect employee information against unauthorized access.
* **NFR-02 — Access Control:** The system shall enforce permissions when users access information and functionalities.
* **NFR-03 — Performance:** The system shall support approximately 500 employees without significant performance degradation under normal usage.
* **NFR-04 — Availability:** The system shall be available to authorized employees during normal company working hours.
* **NFR-05 — Data Integrity:** The system shall maintain accurate and consistent employee information.
* **NFR-06 — Scalability:** The system shall support future growth in employees, departments, and branches.
* **NFR-07 — Maintainability:** The system shall support future modifications and extensions.
* **NFR-08 — Auditability:** Important changes to employee information shall be traceable.

\---

# 11\. Data Requirements

The HR module is expected to manage the following categories of information:

1. Employee Personal Information.
2. Employee Contact Information.
3. Employee Job Information.
4. Department Information.
5. Branch Information.
6. Employment Information.
7. Employment Status Information.
8. Employee History.
9. User Access and Permissions Information.
10. Employee Assignment Information.
11. Organizational Management and Reporting Information.

The detailed data attributes and their relationships will be identified during database analysis and design.

\---

# 12\. System Access Control Clarification

The system is intended for company-wide use.

All company employees are represented in the system, and the system provides a common interface for accessing permitted functionalities.

However, system access and data visibility are controlled through assigned permissions.

HR personnel are also company employees, but they have additional permissions based on their HR responsibilities.

The exact permissions and access levels for each department and job role will be defined in a separate access-control specification.

Management responsibilities, job roles, and system permissions are distinct concepts. Holding a job role or management responsibility does not automatically grant system permissions.

\---

# 13\. Assumptions

* The company currently has approximately 500 employees.
* The company operates through approximately 8 branches.
* The company consists of approximately 12 departments.
* The system will initially focus on HR operations.
* Other departments will be integrated into the system in future development phases.
* All company employees will be represented in the system.
* Access to system information and functionalities will depend on assigned permissions.
* Employees may have multiple active assignments across branches, departments, and roles.
* Departments and branches may change over time while historical references are retained.

\---

# 14\. Known Constraints

* The system is being developed as a centralized Employee Management System.
* The initial implementation focuses on the HR module.
* The system must support the current company structure.
* The system must allow future expansion to additional modules.
* The solution should remain maintainable and appropriate for a solo developer without unnecessary complexity.

\---

# 15\. Open Business Decisions

The following items have not yet been fully specified and must not be treated as approved rules until a business decision is recorded:

1. Whether every employee must have a system login account.
2. What personal and job-related information an ordinary employee may view about themselves.
3. Whether employees may view information about peers or team members.
4. The exact information and access scope available to department managers and branch managers.
5. The detailed permission tiers for HR personnel.
6. Which employee information changes require historical tracking beyond the explicitly stated status, assignment, management, and identification histories.
7. The retention period and access policy for employee records after termination.
8. The precise policy for validating identification numbers across document types and issuing authorities.
9. Whether the company's department and branch name uniqueness rules are case-sensitive or allow historical name reuse.
10. The exact approval process for creating, renaming, deactivating, or reactivating departments and branches.
11. Whether all departments are expected to operate in all branches or only selected branches.
12. The exact scope and rules for role categories across multiple assignments.

\---

# 16\. Database Engineer Deliverables

The database engineering phase is expected to produce:

1. Requirements Analysis.
2. Entity Identification.
3. Attribute Identification.
4. Relationship Identification.
5. Cardinality and Participation Analysis.
6. ER Diagram.
7. Functional Dependency Analysis.
8. Candidate Key Analysis.
9. Normalization.
10. Logical Database Design.
11. Physical Database Design.
12. Constraints and Data Integrity Rules.
13. Database Implementation using SQL.
14. Sample Data and Test Cases.
15. Query Testing and Optimization.
16. Database Performance Evaluation.
17. Documentation and Change Log.

\---

# 17\. Change Management

This document is the central requirements reference for the HR module.

Requirements and business rules may be changed as the project progresses. Any change must be documented with:

* Change ID.
* Date.
* Status.
* Related requirement or business rule.
* Reason for the change.
* Required change.
* Impact analysis.
* Decision.

Suggested change statuses:

* Proposed.
* Under Review.
* Approved.
* Superseded.

A previously approved requirement may be updated later, but its change history must be retained.

\---

# 18\. Document Status

|Field|Value|
|-|-|
|Project|Employee Management System (EMS)|
|Module|Human Resources (HR)|
|Document|HR Requirements Specification|
|Status|Draft — Under Analysis|
|Version|1.0|
|Scope|HR Module|
|Current Company Scale|Approximately 500 employees, 8 branches, 12 departments|



