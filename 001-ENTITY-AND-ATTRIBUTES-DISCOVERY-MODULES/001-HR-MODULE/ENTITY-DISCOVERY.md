# FR-01 — Employee Registration and System Roles & Permissions Discovery

## 1. Requirement Reference

**FR-01:** The system shall allow authorized HR personnel to register new employees.

## 2. Analysis

Based on FR-01, the employee registration operation must be restricted to authorized HR personnel.

This indicates that not all HR personnel necessarily have the same system capabilities. Some HR personnel may be authorized to register employees, while others may only be allowed to view or update employee information.

Therefore, system permissions must be explicitly managed rather than automatically granted based on an employee's job role.

### 2.1 System Permissions

A dedicated entity named `SysPermissions` has been identified to store the permissions available within the system.

Examples of system permissions include:

- Employee.Create
- Employee.Update
- Employee.View

**Business Decisions:**

1. System permissions represent the operations that users may be authorized to perform.
2. Permissions must be explicitly granted rather than automatically inherited based on a job role.
3. HR personnel may have different permissions even if they hold the same job role.
4. Permission assignments must reflect the responsibilities and authorization granted to each user.

### 2.2 System Roles

A dedicated entity named `SysRoles` has been identified to store the roles defined within the company.

Examples include:

- HR Manager
- HR Employee
- Finance Manager

**Business Decisions:**

1. System roles represent predefined roles within the company.
2. Roles are defined at the company level, not individually for each employee.
3. Multiple employees may hold the same role.
4. An employee may hold multiple job roles simultaneously.
5. A job role references a predefined role stored in `SysRoles`.

**Example:**

| Employee | SysRoleId | Role |
|---|---:|---|
| Ahmed | 1 | HR Manager |
| Beshoy | 1 | HR Manager |
| Mohamed | 2 | HR Employee |

In this example, Ahmed and Beshoy hold the same role, while Mohamed holds a different role.

## 3. Important Design Decisions

### 3.1 Separation of Roles and Permissions

`SysRoles` and `SysPermissions` are separate entities because they represent different concepts:

- `SysRoles` stores the roles defined within the company.
- `SysPermissions` stores the available system permissions.

A job role does not automatically determine the permissions granted to an employee.

For example, two employees holding the HR Manager role may have different permissions depending on their assigned responsibilities.

### 3.2 Manual Permission Assignment

The system must not automatically grant permissions based on job roles.

Being an HR Manager does not necessarily authorize an employee to register new employees or perform every HR operation.

Permissions must be explicitly granted according to the employee's assigned responsibilities.

### 3.3 Multiple Job Roles

An employee may hold multiple job roles simultaneously.

For example, an employee may hold both an HR role and a Finance role, with different responsibilities across the company.

This decision is supported by the multiple-role and multiple-assignment business requirements.

## 4. Identified Entities

The following entities have been identified during this analysis:

| Entity | Purpose |
|---|---|
| `SysRoles` | Stores predefined roles within the company. |
| `SysPermissions` | Stores the permissions available within the system. |

## 5. Deferred Design Decisions

The following aspects will be analyzed and determined during the relevant database design stages:

- Relationships between the identified entities.
- Relationship cardinalities and participation constraints.
- How job roles are associated with employees.
- How permissions are assigned and managed.
- The detailed structure of permission assignments.

No relationship structure is being finalized at this stage.

## 6. Analysis Conclusion

FR-01 has led to the identification of two important entities:

- `SysRoles`
- `SysPermissions`

The analysis establishes that company roles and system permissions are separate concepts, and that permissions must be explicitly granted rather than automatically determined by job roles.

This analysis is accepted for FR-01 and will remain subject to validation against the remaining functional requirements during the overall database design process.

----

# FR-02 — Employee Number Assignment

## 1. Requirement Reference

**FR-02:** The system shall assign a unique Employee Number to each employee.

**Related Business Rules:**
- **BR-01:** Every employee must have a unique Employee Number.
- **FR-16 — Employee Job-Related Information:** Every employee must have a unique Employee Number.
- **FR-30:** The system shall preserve relevant employee information after an employee leaves the company.

## 2. Entity Identification

### Employee

The `Employee` entity represents a company employee and serves as the central entity for storing and organizing employee-related information.

Employee-related data will be associated with this entity, including personal information, contact information, job-related information, and employment information.

**Decision:** The `Employee` entity is accepted as a core entity in the database model.

## 3. Attribute Identification

### EmployeeNumber

`EmployeeNumber` is an attribute of the `Employee` entity.

It represents the unique identification number assigned to each employee by the system.

**Business Rules:**
1. Every employee must have an Employee Number.
2. Each Employee Number must be unique.
3. An Employee Number must never be reassigned to another employee.

**Decision:** `EmployeeNumber` is accepted as an attribute of the `Employee` entity, with a uniqueness constraint.

## 4. Design Decisions

| Item | Decision |
|---|---|
| Employee Entity | Accepted |
| EmployeeNumber Attribute | Accepted |
| EmployeeNumber Uniqueness | Required |
| EmployeeNumber Reassignment | Not allowed |
| Employee as a Central Entity | Accepted |

## 5. Deferred Business Decision

### Employee Rehiring Policy

The requirements specify that an Employee Number must never be reassigned to another employee. However, they do not define what should happen when a former employee returns to the company.

The following business decision remains open:

- Should a returning employee retain their previous Employee Number?
- Or should they receive a new Employee Number while their previous employment record remains preserved?

This decision must be clarified before finalizing the employee rehiring and employment history design.

**Status:** Open — Pending Business Decision.

## 6. Deferred Database Design Decisions

The following details are not determined by FR-02 alone and will be addressed during later design stages:

- Employee Number generation mechanism.
- Employee Number format and structure.
- Primary key selection.
- Rehiring and employment history handling.
- Database relationships involving the Employee entity.

## 7. Conclusion

FR-02 establishes the need for a unique Employee Number for every employee.

The `Employee` entity is accepted as the central entity for employee-related data, and `EmployeeNumber` is identified as one of its attributes.

The Employee Number must be unique and must never be reassigned to another employee.

The rehiring policy remains an open business decision and must not be assumed during database design.

----

# FR-03 — Authorized Employee Information Access

## 1. Requirement Reference

**FR-03:** The system shall allow authorized personnel to view employee information.

## 2. Requirement Analysis

The system must allow authorized personnel to view employee information based on their assigned permissions and the departments they are authorized to access.

Having the `Employee.View` permission does not automatically grant access to all employees in the company.

Access must be restricted to employees who belong to departments within the user's authorized access scope.

## 3. Permission-Based Access

The system must verify that the user has the required permission before allowing them to view employee information.

**Permission:**
- `Employee.View`

**Business Rules:**
1. A user must have the `Employee.View` permission to view employee information.
2. Having this permission does not automatically grant access to every employee in the company.
3. Two users may have the same permission but different employee access scopes.

## 4. Department-Based Data Access

Employee visibility is restricted based on the departments associated with the user's management responsibilities.

A manager can view employees who have job roles within the department or departments they are authorized to access.

**Business Rules:**
1. A manager can view employees belonging to their authorized department(s).
2. A manager cannot view employees who have no job roles or assignments within their authorized departments.
3. Department-based access applies in addition to the required permission.
4. A manager's access to one department does not automatically grant access to other departments.

## 5. Multiple Job Roles and Department Access

An employee may have multiple job roles across different departments.

Consequently, the same employee may be visible to multiple managers belonging to different departments.

### Example Scenario

Assume the following:

- **Beshoy:** Has a job role in HR and another job role in Finance.
- **Lamar:** HR Manager.
- **Ahmed:** Finance Manager.
- **Sales Manager:** Responsible for the Sales department.

| User | Target Employee | Access | Reason |
|---|---|---|---|
| Lamar (HR Manager) | Beshoy | Allowed | Beshoy has a job role in HR |
| Ahmed (Finance Manager) | Beshoy | Allowed | Beshoy has a job role in Finance |
| Sales Manager | Beshoy | Denied | Beshoy has no job role in Sales |

This means that an employee can be visible to multiple managers when the employee has job roles in their respective departments.

## 6. Access Control Rule

Employee information access requires both permission validation and department-based access validation.

**Conceptual Rule:**

`CanViewEmployee = HasEmployeeViewPermission AND HasAuthorizedDepartmentAccess`

Both conditions must be satisfied before the system allows the user to view the target employee's information.

## 7. Design Decisions

| Item | Decision |
|---|---|
| Employee.View Permission | Required |
| Access to All Employees by Default | Not Allowed |
| Department-Based Access | Required |
| Different Access Scopes for Users with the Same Permission | Supported |
| Multiple Job Roles Across Departments | Supported |
| Visibility to Multiple Managers | Supported when department access matches |

## 8. Deferred Design Decisions

The following decisions remain open and will be addressed during later design stages:

- How department access will be assigned and managed.
- How access will be handled when an employee's department or job role changes.
- Whether managers can view all employee information or only specific information relevant to their departments (Field-Level Access).
- How access should behave when an employee has multiple simultaneous department assignments.
- Database entities, attributes, and relationships required to implement this access-control mechanism.

## 9. Conclusion

FR-03 establishes that viewing employee information must be restricted to authorized personnel.

The system must validate both the user's `Employee.View` permission and their authorized department access.

An employee may have multiple job roles across different departments. Therefore, multiple managers may be allowed to view the same employee, provided that the employee has a job role within each manager's authorized department.

Possessing the permission alone is not sufficient to access all employee records.

----

# FR-04 — Authorized Employee Information Updates

## 1. Requirement Reference

**FR-04:** The system shall allow authorized HR personnel to update employee information.

## 2. Requirement Analysis

The system must allow authorized personnel to update employee information based on their assigned permissions and authorized department access scope.

Having permission to update employee information does not automatically grant access to update all employees in the company.

Access must be restricted to employees who belong to departments within the user's authorized access scope.

## 3. Permission-Based Access

The system must verify that the user has the required permission before allowing them to update employee information.

**Illustrative Permission:**
- `Employee.Update`

**Business Rules:**

1. A user must have the required permission to update employee information.
2. Having the update permission does not automatically grant access to every employee in the company.
3. Having one permission does not automatically grant any other permission.
4. Users with the same job role may have different permission sets.
5. Having permission to view employee information does not automatically grant permission to update it.
6. Permissions must be assigned independently to each user.

**Permission Naming Note:**

All permission names mentioned in this document are illustrative placeholders only. The final permission names and definitions will be determined by the official Permissions Specification document.

## 4. Department-Based Data Access

Employee update access is restricted based on the departments associated with the user's authorized management responsibilities.

A manager can update employees who have job roles within the department or departments they are authorized to access, provided they have the required update permission.

**Business Rules:**

1. A manager can update employees belonging to their authorized department(s).
2. A manager cannot update employees who have no job roles or assignments within their authorized departments.
3. Department-based access applies in addition to the required update permission.
4. Access to one department does not automatically grant access to other departments.

## 5. Multiple Job Roles and Department Access

An employee may have multiple job roles across different departments.

Consequently, multiple managers may be authorized to update the same employee if the employee has job roles within their respective departments and each manager has the required update permission.

### Example Scenario

Assume the following:

- **Beshoy:** Has a job role in HR and another job role in Finance.
- **Lamar:** HR Manager.
- **Ahmed:** Finance Manager.
- **Sales Manager:** Responsible for the Sales department.

| User | Target Employee | Update Access | Reason |
|---|---|---|---|
| Lamar (HR Manager) | Beshoy | Allowed | Beshoy has a job role in HR |
| Ahmed (Finance Manager) | Beshoy | Allowed | Beshoy has a job role in Finance |
| Sales Manager | Beshoy | Denied | Beshoy has no job role in Sales |

These results assume that each manager has the required update permission.

## 6. Independent Permission Assignment

Permissions must be assigned independently to each user.

Having one permission does not automatically grant any other permission, even when two users share the same job role or management position.

For example, two HR Managers may have different permission sets:

| Permission | HR Manager A | HR Manager B |
|---|---|---|
| Employee.View | Yes | Yes |
| Employee.Update | Yes | No |
| Employee.Create | No | Yes |
| Employee.Delete | No | No |

Therefore, sharing the same job role does not mean sharing the same system permissions.

## 7. Access Control Rule

Updating employee information requires both permission validation and department-based access validation.

**Conceptual Rule:**

`CanUpdateEmployee = HasUpdatePermission AND HasAuthorizedDepartmentAccess`

Both conditions must be satisfied before the system allows the user to update the target employee's information.

## 8. Design Decisions

| Item | Decision |
|---|---|
| Employee.Update Permission | Required |
| Access to All Employees by Default | Not Allowed |
| Department-Based Access | Required |
| Independent Permission Assignment | Required |
| Different Permissions for Users with the Same Job Role | Supported |
| Multiple Job Roles Across Departments | Supported |
| Update Access for Multiple Managers | Supported when department access and permissions match |
| Employee.View Automatically Grants Employee.Update | Not Allowed |

## 9. Deferred Design Decisions

The following decisions remain open and will be addressed during later design stages:

- How department access will be assigned and managed.
- How update access will be handled when an employee's department or job role changes.
- Whether managers can update all employee information or only specific information relevant to their departments (Field-Level Access).
- How update access should behave when an employee has multiple simultaneous department assignments.
- Whether certain employee information requires additional permissions or approval before being updated.
- Database entities, attributes, and relationships required to implement this access-control mechanism.

## 10. Conclusion

FR-04 establishes that authorized personnel must be able to update employee information.

The system must validate both the user's update permission and their authorized department access before allowing an update.

Permissions are assigned independently to each user. Possessing one permission does not automatically grant another permission, and users sharing the same job role may have different permission sets.

An employee may have multiple job roles across different departments. Therefore, multiple managers may be authorized to update the same employee, provided that the employee has a job role within each manager's authorized department and each manager possesses the required update permission.

----

# FR-05 — Employee Records Throughout the Employment Lifecycle

## 1. Requirement Reference

**FR-05:** The system shall maintain employee records throughout their employment lifecycle.

## 2. Requirement Analysis

The system must maintain employee records throughout the employee's entire employment lifecycle, ensuring that both current and historical information remain available and understandable.

Employee records must not be limited to the employee's current employment status or current information. The system must preserve relevant information and changes that occur throughout the employee's relationship with the company.

## 3. Employee Employment Lifecycle

The system must support the different stages and changes throughout an employee's employment lifecycle.

Examples include:

- **Hiring:** Registering a new employee.
- **Active Employment:** Maintaining the employee's current employment information.
- **Department Changes:** Tracking transfers between departments.
- **Branch Changes:** Tracking transfers between branches.
- **Job Role Changes:** Tracking changes in the employee's job roles.
- **Manager Changes:** Tracking changes in the employee's direct manager.
- **Employment Status Changes:** Tracking changes in the employee's employment status.
- **Leaving the Company:** Maintaining the employee's records after the employment relationship ends.

## 4. Current and Historical Employee Records

The system must distinguish between current employee information and historical employee information.

### Current Employee Data

Represents the employee's latest valid information.

### Historical Employee Data

Represents previous information and changes that occurred throughout the employee's employment lifecycle.

### Example Scenario

Assume Beshoy initially works in the HR department and is later transferred to the Finance department.

The system must:

1. Reflect Finance as Beshoy's current department.
2. Preserve his previous HR department assignment.
3. Maintain the relevant history of this change.
4. Allow authorized personnel to understand the employee's previous and current employment information.

Historical information must not be lost simply because an employee's current information changes.

## 5. Employee Record Change Audit Table

The requirements introduce the concept of an **Employee Record Change Audit Table**, which will be addressed in a later requirement.

This concept is acknowledged as relevant to tracking changes made to employee records.

However, its database structure, attributes, relationships, and implementation details are intentionally deferred until the dedicated requirement is analyzed.

**Status:** Deferred — To Be Addressed in a Later Requirement.

## 6. Design Decisions

| Item | Decision |
|---|---|
| Maintaining Employee Records | Required |
| Supporting the Full Employment Lifecycle | Required |
| Preserving Historical Employee Information | Required |
| Maintaining Current Employee Information | Required |
| Tracking Employment-Related Changes | Required |
| Employee Record Change Audit Table | Deferred to a Later Requirement |

## 7. Deferred Design Decisions

The following decisions remain open and will be addressed during later design stages:

- How historical employee information will be stored and maintained.
- How current and historical employee information will be distinguished.
- Which employee data changes require historical tracking.
- How historical records will be accessed and presented.
- How the Employee Record Change Audit Table will be structured and implemented.
- Database entities, attributes, and relationships required to support the employee lifecycle.

## 8. Conclusion

FR-05 establishes that the system must maintain employee records throughout the employee's entire employment lifecycle.

The system must preserve relevant historical information while keeping current employee information accurate and up to date.

Changes such as department transfers, branch transfers, job role changes, manager changes, and employment status changes must not result in the loss of relevant historical information.

The Employee Record Change Audit Table is acknowledged but will be analyzed separately when its dedicated requirement is addressed.

----

# FR-06 — Employee Employment Status Management

## 1. Requirement Reference

**FR-06:** The system shall allow authorized HR personnel to manage employee employment status.

## 2. Requirement Analysis

This requirement introduces a new attribute to the `Employee` entity: `EmploymentStatus`.

The attribute represents the employee's current employment status within the company.

Managing employment status must be treated as an independent operation with its own permission requirements and access restrictions.

## 3. Entity and Attribute Identification

**Entity:** `Employee`

**New Attribute:** `EmploymentStatus`

`EmploymentStatus` represents the current employment status of an employee.

Examples of possible employment statuses include:

- Active
- On Leave
- Suspended
- Terminated

These examples are illustrative only. The final list of employment statuses will be determined by the dedicated employment status requirements.

**Decision:** `EmploymentStatus` is accepted as an attribute of the `Employee` entity.

## 4. Independent Permission Assignment

Changing an employee's employment status requires a dedicated permission.

**Illustrative Permission:**
- `Employee.Status.Update`

**Business Rules:**

1. A user must have the required permission to change an employee's employment status.
2. Having general employee update permission does not automatically grant permission to change employment status.
3. Having permission to change employment status does not automatically grant permission to update other employee information.
4. Permissions must be assigned independently to each user.
5. Users sharing the same job role may have different permission sets.

**Permission Naming Note:**

All permission names mentioned in this document are illustrative placeholders only. The final permission names and definitions will be determined by the official Permissions Specification document.

## 5. Department-Based Access

Changing employment status is subject to the same department-based access restrictions established in the previous requirements.

A user must have access to the target employee through their authorized department scope, in addition to possessing the required status update permission.

**Business Rules:**

1. A manager can change the employment status of employees belonging to their authorized department(s).
2. A manager cannot change the employment status of employees outside their authorized department scope.
3. Department-based access is required in addition to the dedicated status update permission.
4. An employee with multiple job roles across different departments may be accessible to multiple managers, provided each manager has the required permission and department access.

### Example Scenario

Assume the following:

- **Beshoy:** Has a job role in HR and another job role in Finance.
- **Lamar:** HR Manager.
- **Ahmed:** Finance Manager.
- **Sales Manager:** Responsible for the Sales department.

| User | Target Employee | Status Update Access | Reason |
|---|---|---|---|
| Lamar (HR Manager) | Beshoy | Allowed | Beshoy has a job role in HR |
| Ahmed (Finance Manager) | Beshoy | Allowed | Beshoy has a job role in Finance |
| Sales Manager | Beshoy | Denied | Beshoy has no job role in Sales |

These results assume that each manager possesses the dedicated employment status update permission.

## 6. Restricted Update Scope

The permission to change employment status must only allow updates to the `EmploymentStatus` attribute.

Possessing this permission must not grant the ability to modify any other employee information.

For example, a user with the status update permission alone must not be allowed to modify:

- Employee Name
- Phone Number
- Email Address
- Department
- Branch
- Job Roles
- Direct Manager
- Any other employee attributes

### Permission Scope Examples

| Permission | Allowed Operation |
|---|---|
| Employee.View | View permitted employee information |
| Employee.Update | Update permitted employee information |
| Employee.Status.Update | Update EmploymentStatus only |

The permission names above are illustrative placeholders and are not finalized.

## 7. Access Control Rule

Changing an employee's employment status requires both permission validation and department-based access validation.

**Conceptual Rule:**

`CanUpdateEmploymentStatus = HasStatusUpdatePermission AND HasAuthorizedDepartmentAccess`

Both conditions must be satisfied before the system allows the user to change the target employee's `EmploymentStatus`.

Additionally, the operation must be restricted to the `EmploymentStatus` attribute only.

## 8. Design Decisions

| Item | Decision |
|---|---|
| EmploymentStatus Attribute | Accepted in Employee |
| Dedicated Status Update Permission | Required |
| Independent Permission Assignment | Required |
| Department-Based Access | Required |
| Access to All Employees by Default | Not Allowed |
| Status Update Scope | EmploymentStatus Only |
| General Employee Update Permission Automatically Grants Status Update | Not Allowed |
| Status Update Permission Automatically Grants General Employee Update | Not Allowed |

## 9. Deferred Design Decisions

The following decisions remain open and will be addressed during later design stages:

- The final list of employment statuses.
- The permitted transitions between employment statuses.
- Whether certain status changes require approval.
- How department access will be assigned and managed.
- How status update access will be handled when an employee's department or job role changes.
- How employment status changes will be historically maintained.
- Database entities, attributes, and relationships required to implement employment status management.

## 10. Conclusion

FR-06 establishes `EmploymentStatus` as a new attribute of the `Employee` entity.

Changing an employee's employment status must be treated as an independent operation requiring a dedicated permission.

The user must also have authorized department access to the target employee.

Most importantly, permission to change employment status must only allow modification of the `EmploymentStatus` attribute and must not grant access to modify any other employee information.

The final employment status values and permitted status transitions will be addressed through the dedicated employment status requirements.

----

## FR-07 — Company-Wide Employee Access and Department Organization

### 1. Requirement Understanding

FR-07 states that the system shall provide access to all company employees across all departments.

This requirement establishes the need for a centralized employee structure that includes all employees across the company, regardless of their department or branch.

However, this does **not** mean that every system user can access all employee records. Access remains restricted to explicitly authorized users and is governed by permissions and organizational access scope.

### 2. Centralized Employee Entity

The system must maintain one centralized `Employee` entity containing all company employees.

- All employees must be stored in the same entity, regardless of their department or branch.
- Employee records must not be separated into department-specific or branch-specific employee entities.
- An employee's department or branch assignment does not change the employee's identity or require a separate employee record.
- The centralized structure allows the system to manage and access employee information consistently across the entire company.

### 3. New Entity: Department

A new conceptual entity, `Department`, is identified to represent the company's organizational departments.

The `Department` entity serves a different purpose from the `Employee` entity:

- `Employee` represents the people working for the company.
- `Department` represents the organizational units within the company.

The `Department` entity is necessary because the system must maintain and organize department information independently of individual employee records.

Its expected information includes:

- Department Name.
- Department Code.
- Department Status.
- Department Manager.
- Other relevant department information.

The department manager must be identifiable as the person responsible for managing the department.

### 4. Department Organization and Lifecycle Tracking

The system must support the organization and ongoing management of company departments.

This includes:

- Identifying which employees belong to each department.
- Identifying who manages each department.
- Maintaining department information and its current status.
- Adding new departments.
- Updating existing department information.
- Splitting an existing department into multiple departments.
- Tracking department changes over time.
- Preserving relevant historical information about department changes rather than losing the previous organizational structure.

Department changes must be traceable so authorized personnel can understand what changed and maintain visibility into the company's organizational history.

The exact history-tracking mechanism and its supporting entities and attributes remain deferred to the relevant requirements and design stages.

### 5. Access Control and Organizational Scope

Access to employee records must remain permission-based and explicitly authorized.

Having a general employee permission does not automatically grant access to every employee across the company.

Employee access is restricted by three independent conditions:

1. **Permission Authorization:** The user must explicitly have the permission required for the requested operation.
2. **Department Authorization:** The user must be explicitly authorized to access the target employee's department.
3. **Branch Authorization:** The user must be explicitly authorized to access the target employee's branch.

All three conditions must be satisfied before access is granted.

Conceptually:

`CanAccessEmployee = HasRequiredPermission AND HasDepartmentAuthorization AND HasBranchAuthorization`

This rule applies to both viewing and updating employee information, using the appropriate permission for each operation.

#### Example

Assume the company has three branches, each containing multiple departments. The HR department exists in all three branches.

An HR Manager authorized to access HR employees in Branch 1 can access only the employees within that authorized branch and department scope.

The same manager cannot automatically access:

- Employees in Finance or Sales within Branch 1.
- HR employees in Branch 2.
- HR employees in Branch 3.

Having the same department name across multiple branches does not grant cross-branch access.

Likewise, being assigned to a particular branch or department does not automatically grant access to its employees. Explicit authorization is required.

### 6. Important Design Principles

- All company employees must remain in one centralized `Employee` entity.
- `Department` must be maintained as an independent entity representing the company's organizational structure.
- Department organization and employee records serve different purposes and must not be combined into one entity.
- Department and branch scopes must both be considered when determining employee access.
- Permissions, department authorization, and branch authorization are independent requirements.
- Access must never be granted automatically based only on a user's job role, department membership, or branch membership.
- Department changes and organizational restructuring must preserve relevant historical information.

### 7. Deferred Design Decisions

The following details are not finalized at this stage:

- The complete set of `Department` attributes.
- How department managers are assigned and changed.
- How employee membership in departments is represented.
- How department authorization is assigned to users.
- How branch authorization is assigned to users.
- How department splitting and restructuring are represented in the database.
- The exact mechanism for tracking department history.
- The detailed relationship structure between employees, departments, branches, roles, and permissions.

These decisions will be addressed during the relevant entity, attribute, relationship, and database design stages.

----

## FR-08 — Centralized Employee Representation Across All Departments and Branches

### 1. Requirement Understanding

FR-08 states that all company employees shall be represented in the system, regardless of their department or branch.

This requirement ensures that the system maintains a complete representation of the company's workforce without excluding employees based on their organizational or geographical assignment.

All employees must be maintained within one centralized `Employee` entity, regardless of their department or branch.

However, centralizing employee records does not mean treating all employees as indistinguishable records. The system must preserve the ability to identify and distinguish each employee based on their organizational assignments.

### 2. Centralized Employee Entity

The system must maintain one centralized `Employee` entity containing all company employees.

- All employees must be represented in the same entity.
- Employee records must not be separated into department-specific or branch-specific entities.
- Each employee must remain identifiable independently of their department or branch.
- Employee records must remain centralized even when employees change departments or branches.

The `Employee` entity represents the people working for the company, while their organizational assignments determine where they belong within the company's structure.

### 3. Organizational Identification

Although all employees are maintained centrally, the system must distinguish them based on their organizational assignments.

This includes identifying:

- Which department an employee belongs to.
- Which branch an employee belongs to.
- The employee's relevant organizational assignments.
- Whether the employee has multiple assignments, if supported by the business rules.
- The employee's primary assignment, if applicable.

The system must be able to distinguish employees working in different departments and branches without creating separate employee records for each organizational unit.

The exact mechanism for representing these assignments and their history remains deferred to the database design stage.

### 4. New Entity: Branch

A new conceptual entity, `Branch`, is identified to represent the company's branches.

The `Branch` entity serves a different purpose from both `Employee` and `Department`:

- `Employee` represents the people working for the company.
- `Department` represents the company's organizational departments.
- `Branch` represents the company's physical or operational locations.

The `Branch` entity must maintain information about each company branch independently.

Its expected information includes:

- Branch Name.
- Branch Code.
- Branch Location / Address.
- Branch Status.
- Branch Manager.
- Other relevant branch information.

### 5. Branch Organization and Management

The `Branch` entity supports organizing and managing the company's branches.

The system must be able to identify:

- All branches belonging to the company.
- The manager responsible for each branch.
- The location and relevant information of each branch.
- The departments operating within each branch.

The system must also support branch lifecycle operations, including:

- Adding new branches.
- Updating existing branch information.
- Changing branch management assignments.
- Activating or deactivating branches.
- Tracking relevant changes to branch information and organizational structure.

Branch changes must be traceable, preserving relevant historical information instead of losing previous records.

The exact history-tracking mechanism and its supporting entities and attributes remain deferred to the relevant requirements and design stages.

### 6. Open Business Decisions

The following questions have been identified but remain unresolved until the remaining requirements are reviewed.

#### 6.1 Multiple Department and Branch Assignments

Can one employee belong to multiple departments across multiple branches simultaneously?

For example, can the same employee have an assignment in the HR department within Branch 1 and another assignment in the Finance department within Branch 2?

**Status:** Open Decision.

#### 6.2 Assignment-Specific Permissions

Can the same employee or system user have different permissions depending on their department or branch assignments?

For example, can a user have different permissions when operating within the HR department in Branch 1 compared with the Finance department in Branch 2?

**Status:** Open Decision.

These questions must remain open until the remaining requirements clarify the intended business rules.

### 7. Important Design Principles

- All company employees must be represented in one centralized `Employee` entity.
- Employees must remain distinguishable through their organizational assignments.
- `Department` and `Branch` must be represented as independent organizational entities.
- Employee identity must remain independent of department and branch assignments.
- The system must support identifying the organizational structure of the company.
- Relevant changes to branches and their organizational information must be traceable.
- Multiple department or branch assignments must not be assumed until confirmed by the business requirements.

### 8. Deferred Design Decisions

The following details are not finalized at this stage:

- The complete set of `Branch` attributes.
- How branch managers are assigned and changed.
- How departments are organized within branches.
- How employee assignments to departments and branches are represented.
- Whether employees can have multiple simultaneous department assignments.
- Whether employees can have assignments across multiple branches.
- Whether permissions can vary according to department or branch assignments.
- How primary and secondary assignments are identified.
- How branch and employee assignment changes are tracked.
- The detailed relationship structure between employees, departments, branches, roles, and permissions.

----

## FR-09 — Common User Interface Across All Departments

### 1. Requirement Understanding

FR-09 states that the system shall provide a common user interface accessible to employees across all departments.

This requirement establishes that employees across the company must be able to access and use the system through a consistent application environment.

However, providing a common system does not necessarily mean that every user must have an identical interface or see the same available functions.

### 2. Database Responsibilities

From a Database Engineering perspective, this requirement does not introduce any new database entities or attributes.

The database must support the existing system requirements by maintaining the information needed for:

- User permissions.
- Employee information.
- Department and branch assignments.
- Access authorization.
- Other data required by the system's existing business operations.

The database provides the information and authorization mechanisms required by the Backend to determine which operations a user is allowed to perform.

### 3. UI/UX and Frontend Responsibilities

The decision regarding how the user interface is presented belongs to the UI/UX and Frontend design stages, not the Database Design stage.

Possible approaches include:

- Providing one common interface with different available functions depending on the user's permissions.
- Providing different interface layouts or experiences for specific user categories, such as Managers and HR Employees.
- Combining both approaches depending on the system's requirements.

For example, Managers may have a different interface experience from regular employees because their responsibilities and explicitly assigned permissions differ.

The final decision regarding interface structure, layout, and user experience must be determined by the UI/UX design process.

### 4. Permission-Based Functionality

Although the interface design is outside the scope of Database Engineering, the system must continue to enforce permission-based access.

- Users must only be able to perform operations for which they have explicitly assigned permissions.
- Permissions must not be granted automatically based on job roles, departments, or branches.
- The Backend must validate the required permissions before executing an operation.
- Hiding a button or interface element does not replace Backend authorization.

The interface may display or hide available functions according to the user's permissions, but actual authorization must always be enforced by the Backend.

### 5. Database Design Decision

FR-09 does not introduce any new database entity or attribute.

No changes to the existing database model are required solely to determine whether the system will use one interface or multiple interface layouts.

The database will continue supporting the existing permission and access-control model, while interface structure and presentation remain the responsibility of the UI/UX and Frontend teams.

### 6. Deferred Decisions

The following decisions are outside the current Database Engineering scope:

- Whether all users will share one identical interface.
- Whether Managers will have a different interface layout.
- Whether interface components will be displayed dynamically according to permissions.
- The final interface structure and user experience.

These decisions will be addressed during the UI/UX and Frontend design stages.

----

## FR-10 — Permission-Based Access Control

### 1. Requirement Understanding

FR-10 states that access to employee information and system functionalities shall be controlled through assigned permissions.

This requirement establishes that users must only be allowed to access employee information and perform system operations according to the permissions explicitly assigned to them.

Access must not be granted automatically based on a user's job role, department, or branch.

### 2. Permission Assignment

Permissions must be explicitly assigned to users by authorized personnel responsible for permission management.

The following principles apply:

- Each user must receive explicitly assigned permissions.
- Permissions must not be inherited automatically from job roles.
- Users holding the same job role may have different permission sets.
- Having a particular department or branch assignment does not automatically grant permissions.
- Permission assignment and permission management must be restricted to authorized personnel.

### 3. Permission Assignment Scope

Permission management must respect the organizational scope of the authorized person responsible for assigning permissions.

An authorized person may manage permissions only within the branches and departments they are explicitly authorized to manage.

For example:

- An authorized HR administrator in Branch 1 may manage permissions within the HR department in Branch 1, provided this responsibility has been explicitly delegated.
- They cannot automatically manage permissions for the HR department in Branch 2.
- They cannot manage permissions for Finance in Branch 1 unless they are explicitly authorized to do so.

Being a Department Manager or Branch Manager does not automatically grant permission-management authority.

### 4. Multiple Department and Branch Assignments

The possibility of assigning one employee or system user to multiple departments across multiple branches remains an open business decision identified in FR-08.

If multiple assignments are supported, the same user may require different permissions depending on their organizational assignment and responsibilities.

For example:

| User Assignment | Illustrative Permissions |
|---|---|
| HR — Branch 1 | Employee.View, Employee.Update |
| Finance — Branch 2 | Employee.View |
| HR — Branch 3 | Employee.View, Employee.Status.Update |

In this scenario, the same user may have different permissions across different department and branch assignments.

This is an illustrative scenario only and must not be treated as a confirmed business rule until multiple assignments are confirmed.

### 5. Distinction Between Roles, Permissions, and Authorization

The following concepts must remain independent:

| Concept | Responsibility |
|---|---|
| Job Role | Represents the user's organizational or professional role |
| Permission | Defines which system operations the user is allowed to perform |
| Permission Administrator | Represents an authorized person responsible for managing and assigning permissions |
| Department Scope | Defines the departments within which access or permission management is authorized |
| Branch Scope | Defines the branches within which access or permission management is authorized |

A user's job role does not automatically determine their permissions.

Similarly, having permission to perform an operation does not automatically grant access to every employee record. The applicable department and branch access restrictions must also be satisfied.

### 6. Open Business Decisions

The following questions remain unresolved and require confirmation from the company's business and management stakeholders.

#### 6.1 Permission Management Authority

Who is responsible for assigning permissions to system users?

Possible approaches include:

- **Senior Company Management:** Senior managers are responsible for granting and managing permissions.
- **Department Managers:** Department heads manage permissions for users within their departments.
- **Business Owner / Company Owner:** The company or business owner has the authority to grant and manage permissions.
- **Delegated Administrators:** Specific individuals are formally authorized to manage permissions within defined organizational scopes.

No approach has been selected yet.

#### 6.2 Permission Management Hierarchy

The following questions also require clarification:

- Is there one central authority responsible for all permission assignments?
- Can multiple authorized individuals manage permissions?
- Can Department Managers assign permissions within their departments?
- Can Branch Managers assign permissions within their branches?
- Is there a higher management level with company-wide permission-management authority?
- Who is authorized to modify or revoke previously assigned permissions?
- Does granting certain permissions require approval from a higher management level?
- Can an authorized person delegate permission-management responsibilities to another person?

All these decisions must be defined by the company's business rules.

### 7. Database Design Implications

FR-10 reinforces the need to maintain a permission-management mechanism independent of job roles.

However, the exact database implementation remains deferred.

The following design details have not yet been finalized:

- Permission assignment structure.
- Permission administrator authorization.
- Department-based permission-management scope.
- Branch-based permission-management scope.
- Multiple assignment support.
- Assignment-specific permissions.
- Permission approval and delegation mechanisms.
- Permission modification and revocation tracking.

These details will be addressed during the entity, attribute, relationship, and database design stages.

### 8. Important Design Principles

- Permissions must be explicitly assigned to users.
- Permissions must not be inherited automatically from job roles, departments, or branches.
- Permission assignment must be performed only by explicitly authorized personnel.
- Permission administrators must operate within their authorized organizational scope.
- Permission management authority must be distinguished from ordinary employee permissions.
- The same user may require different permissions across multiple assignments if multiple assignments are supported.
- The authority responsible for granting, modifying, and revoking permissions remains an open business decision.

----

## FR-11, FR-12, and FR-13 — Access Control and HR Authorization Principles

### 1. Requirement Understanding

FR-11, FR-12, and FR-13 reinforce the access-control principles established in the previous requirements.

Together, they clarify that accessing the system does not automatically grant access to all employee information or system functionalities. Users must only be able to perform operations and access information permitted by their explicitly assigned permissions and authorized organizational scope.

These requirements do not introduce new database entities or attributes at this stage.

### 2. Permission-Based Access

Access to employee information and system functionalities must remain controlled through explicitly assigned permissions.

The following principles apply:

- Users must only access information and perform operations permitted by their assigned permissions.
- Being able to sign in to the system does not grant access to all employee records.
- Having a particular job role does not automatically grant permissions.
- Users with the same job role may have different permission sets.
- Access must also respect the user's explicitly authorized department and branch scope.

The permission and organizational access-control model established in the previous requirements remains applicable.

### 3. HR Personnel and Employee Representation

HR personnel are company employees and must be represented within the same centralized `Employee` entity as all other employees.

The system must not treat HR personnel as a separate employee category requiring a separate employee entity.

Their distinction comes from their job roles, responsibilities, and explicitly assigned permissions.

For example:

| User | Responsibilities | Illustrative Permissions |
|---|---|---|
| HR Manager | Manage HR operations | Employee.View, Employee.Create, Employee.Update |
| HR Employee | Register new employees | Employee.Create |
| HR Viewer | Review employee information | Employee.View |

These examples are illustrative only and do not represent the final permission list.

### 4. Role-Appropriate Permissions

HR personnel must receive permissions appropriate to their assigned responsibilities.

Not all HR personnel must have the same access or authority.

For example, two employees holding the same HR Manager job role may have different permissions depending on their responsibilities and explicitly granted authorization.

This reinforces the previously established principle that:

- Job roles and permissions are independent concepts.
- Permissions are assigned explicitly to individual users.
- Permissions are not inherited automatically from job roles.
- Permission assignments must be managed by authorized personnel within their delegated organizational scope.

### 5. Authentication vs. Authorization

These requirements also clarify the distinction between Authentication and Authorization.

#### 5.1 Authentication

Authentication verifies the identity of a user attempting to sign in to the system.

For example, a user provides valid login credentials to prove their identity.

Authentication answers:

**Who are you?**

#### 5.2 Authorization

Authorization determines which information and system operations an authenticated user is allowed to access or perform.

For example, an authenticated HR employee may be allowed to register new employees but may not have permission to update their information.

Authorization answers:

**What are you allowed to access or do?**

Successfully signing in does not automatically grant access to all system functionalities or employee records.

### 6. Database Design Implications

These requirements do not introduce any new database entities or attributes at this stage.

The existing concepts already identified are sufficient to represent the principles described:

- `Employee`: Represents all company employees, including HR personnel.
- `SysRoles`: Represents predefined company job roles.
- `SysPermissions`: Represents the available system permissions.

The existing permission assignment and organizational access-scope concepts remain applicable.

Authentication and authorization must remain separate security concerns. Their exact implementation details will be addressed in the appropriate system and database design stages.

### 7. Important Design Principles

- All HR personnel remain part of the centralized employee structure.
- HR personnel must receive permissions appropriate to their responsibilities.
- Employees with the same job role may have different permissions.
- System access does not automatically grant access to all employee records.
- Authentication and authorization are separate concerns.
- Permissions must be explicitly assigned and must not be inherited automatically from job roles.
- Department and branch authorization restrictions continue to apply.

### 8. Final Analysis Decision

FR-11, FR-12, and FR-13 reinforce and clarify decisions already established in previous requirements, particularly FR-01, FR-03, FR-07, and FR-10.

Therefore:

- No new entity is introduced.
- No new attribute is introduced.
- No new permission-assignment mechanism is required.
- No changes to the current database model are required solely because of these requirements.

These requirements are consolidated here to avoid repeating the same access-control decisions across multiple requirement analyses.

----

## FR-14 and FR-15 — Employee Personal and Contact Information

### 1. Requirement Understanding

FR-14 and FR-15 define the types of employee information that the system must store.

Both requirements reinforce the responsibility of the previously identified centralized `Employee` entity, which represents all employees across the company, regardless of their departments or branches.

These requirements do not introduce a new conceptual entity at this stage.

### 2. FR-14 — Employee Personal Information

FR-14 states that the system shall store employee personal information.

The `Employee` entity is responsible for maintaining employee records, including their personal information.

The following principles apply:

- All company employees must be represented within the same centralized `Employee` entity.
- Each employee must have personal information associated with their employee record.
- Personal information must remain associated with the correct employee.
- Employee personal information must be accessible according to the established permission and access-control rules.

### 3. FR-15 — Employee Contact Information

FR-15 states that the system shall store employee contact information.

Contact information is another category of information associated with employee records.

The system must maintain employee contact information to support communication with employees.

The following principles apply:

- Contact information must be associated with the corresponding employee.
- Contact information is part of the employee's overall information.
- Access to contact information must follow the existing permission and authorization rules.

### 4. Relationship Between Personal and Contact Information

Personal information and contact information represent two different categories of employee data.

However, both belong to the overall employee record maintained by the centralized `Employee` entity.

These requirements reinforce the responsibility of `Employee` as the central employee record rather than introducing separate employee categories.

### 5. Database Design Decision

| Requirement | Responsibility |
|---|---|
| FR-14 | Store employee personal information |
| FR-15 | Store employee contact information |

The following decisions are established:

- `Employee` remains the centralized entity for all company employees.
- Personal information is associated with the employee record.
- Contact information is associated with the employee record.
- No new conceptual entity is introduced by these requirements.

However, the exact database representation of each information category remains open.

It has not yet been determined whether all personal and contact information will be stored directly as attributes within `Employee` or whether certain information types will require separate entities.

This decision will depend on the detailed requirements for each information category and their characteristics.

### 6. Important Design Principles

- All employees must remain represented within one centralized `Employee` entity.
- Personal and contact information must be associated with the correct employee.
- Personal information and contact information are distinct data categories.
- Both categories must follow the existing access-control and permission rules.
- No additional entity should be introduced without a clear requirement-based justification.

### 7. Final Analysis Decision

FR-14 and FR-15 reinforce the existing responsibility of the `Employee` entity to maintain employee information.

They do not introduce any new conceptual entity at this stage.

The detailed attributes and the final storage structure for personal and contact information will be determined when the corresponding detailed requirements are analyzed.

----

# FR-16 and FR-17 — Employee Job Information and Organizational Assignments

## 1. Requirements Overview

- **FR-16:** The system shall store employee job-related information.
- **FR-17:** The system shall maintain employee department and branch assignments.

These requirements introduce an important concept: **Assignment**.

The Assignment concept represents an employee's organizational placement within the company, including the department, branch, and job role associated with a particular assignment.

## 2. Assignment as a Core Entity

The system must support employees who work in multiple departments, branches, or job roles simultaneously.

Therefore, storing a single department or branch directly as the employee's only organizational assignment would not satisfy the requirements.

A separate `Assignment` entity is needed to represent and distinguish each employee assignment.

The Assignment concept helps the system identify:

- Which employee the assignment belongs to.
- Which branch the employee is assigned to.
- Which department the employee is assigned to.
- Which job role or roles are associated with the assignment.
- When the assignment starts.
- When the assignment ends, if applicable.
- Whether the assignment is primary or secondary, according to the applicable business rules.

Each assignment must be distinguishable from other assignments belonging to the same employee.

## 3. Multiple Assignments per Employee

An employee may have multiple simultaneous assignments across different departments and branches.

For example:

| Assignment | Employee | Branch | Department | Job Role |
|---|---|---|---|---|
| A-001 | Beshoy | Cairo | HR | HR Specialist |
| A-002 | Beshoy | Alexandria | Finance | Financial Analyst |

This allows the system to represent the employee's different organizational responsibilities without creating duplicate employee records.

The Assignment concept also supports maintaining assignment history when an employee changes departments, branches, or job roles.

## 4. Assignment-Specific Permissions

A critical security requirement is that permissions must not be mixed across an employee's different assignments.

When an employee has multiple job roles, permissions must be managed separately within their authorized assignment scope.

Permissions are explicitly assigned manually. They are not automatically inherited from job roles, departments, or branches.

For example:

| Assignment | Job Role | Permission |
|---|---|---|
| A-001 | HR Specialist | Employee.View |
| A-001 | HR Specialist | Employee.Update |
| A-002 | Financial Analyst | Invoice.View |
| A-002 | Financial Analyst | Invoice.Create |

Each permission represents an independently assigned authorization.

This separation prevents an employee from using permissions granted for one assignment to perform operations within another unauthorized branch or department.

### 4.1 Assignment-Specific Authorization Scope

Having a permission does not automatically grant access to all company branches or departments.

The system must validate both:

1. The employee has the required permission.
2. The requested operation falls within the branch and department scope explicitly authorized for that permission.

Conceptually:

`CanPerformAction = HasPermission AND HasAuthorizedAssignmentScope`

For example, if Beshoy has `Employee.Update` under his Cairo HR assignment, this does not authorize him to update employee records belonging to the Alexandria branch.

Permissions assigned within one assignment must not automatically extend to another assignment.

### 4.2 Backend Authorization Enforcement

The backend must validate permissions and their authorized organizational scope whenever an operation is executed.

Hiding or displaying interface buttons according to permissions is not sufficient security enforcement.

The backend must independently verify that the requested operation is permitted within the applicable branch and department scope.

This prevents **Permission Scope Leakage**, where a permission granted for one organizational scope is incorrectly used in another scope.

## 5. Employment Information vs. Assignment Information

Employment information and assignment information must be distinguished.

Not every employment-related attribute belongs to an individual assignment.

Examples:

| Employment Information | Assignment Information |
|---|---|
| Employee Number | Assigned Branch |
| Hire Date | Assigned Department |
| Current Employment Status | Assignment Job Role |
| Contract Type | Assignment Start Date |
| Employment Contract Information | Assignment End Date |

For example, moving an employee from HR to Finance does not mean the employee has been hired again.

The employee's original hiring information must remain distinguishable from the dates and details of subsequent assignments.

## 6. Partial Resolution of Previous Open Question

A previous open question was:

**Can one employee belong to multiple departments and branches simultaneously?**

This question has been partially resolved by FR-16, FR-17, and the related assignment requirements.

The system must support multiple simultaneous assignments, allowing an employee to be represented in multiple departments and branches.

However, some details remain open:

- Whether every assignment must have exactly one job role or may include multiple job roles.
- Whether the same job role can exist across multiple assignments.
- Whether permissions can differ for the same job role across different assignments.
- How assignment-specific manager responsibilities are represented.
- The detailed rules for primary and secondary assignments.

The ability to have multiple assignments is supported, but the complete business rules governing those assignments still require clarification.

## 7. Agreed Concepts

The following concepts have been established:

- `Employee` remains the centralized entity representing every company employee.
- `Assignment` is a separate conceptual entity representing an employee's organizational placement.
- An employee may have multiple simultaneous assignments.
- Each assignment must be distinguishable from the employee's other assignments.
- Assignments identify the relevant branch and department.
- Job roles must be represented in the context of employee responsibilities.
- Assignment start and end dates support organizational assignment history.
- Permissions are explicitly assigned and managed independently rather than automatically inherited from job roles.
- Permissions must remain separated by their authorized assignment scope.
- Having a permission in one branch or department does not automatically authorize the same operation in another branch or department.
- Backend authorization must enforce both permission ownership and organizational scope.

## 8. Deferred Design Decisions

The following details will be addressed during subsequent analysis and database design:

- Complete Assignment attributes.
- Whether an assignment can contain multiple job roles.
- The detailed representation of assignment-specific permissions.
- How branch and department authorization scopes are stored and enforced.
- Assignment-specific reporting and management responsibilities.
- Primary and secondary assignment rules.
- Assignment history and change-tracking implementation.
- Entity relationships, cardinalities, keys, and constraints.

**Important:** The concepts documented here establish the business understanding of employee assignments and authorization scope. They do not finalize the physical database structure or the relationships between entities.

----

# FR-18 — Employee Hiring Information

## 1. Requirement Overview

**FR-18:** The system shall maintain employee hiring information.

This requirement introduces a dedicated conceptual entity named `HiringInformation` to maintain information related to the employee's hiring process and initial employment with the company.

## 2. HiringInformation as a Separate Entity

`HiringInformation` will be treated as a separate entity from `Employee`.

The main reason for this separation is that hiring information includes important employment-related records that should be managed independently from the employee's basic personal information.

Keeping these records separate improves organization, maintainability, and future extensibility.

## 3. Separation from Employee and Assignment

Hiring information must be distinguished from both employee information and organizational assignment information.

### Employee

The `Employee` entity represents the employee's core identity and basic personal information.

### HiringInformation

The `HiringInformation` entity represents information related to the employee's hiring process and initial employment with the company.

Examples of relevant information include:

- Original Hire Date.
- Initial hiring details.
- Other information directly related to the employee's hiring process.

### Assignment

The `Assignment` entity represents the employee's organizational placement within the company.

Examples include:

- Assigned Branch.
- Assigned Department.
- Job Role.
- Assignment Start Date.
- Assignment End Date.

Changing an employee's department, branch, or job role does not mean that the employee has been hired again.

The original hiring information must remain independent of subsequent organizational assignments.

## 4. Separation of Employment Contracts and Employee Documents

Employment contracts and employee documents are important records that require independent management.

They will be represented through separate conceptual entities rather than being combined into `HiringInformation`.

### Employment Contracts

A separate `EmploymentContracts` entity will manage employment contract records.

Examples of relevant information include:

- Contract Type.
- Contract Start Date.
- Contract End Date.
- Contract Status.
- Contract Renewal Information.

The system must preserve previous contracts when a contract is renewed or replaced, rather than simply overwriting historical information.

### Employee Documents

A separate `EmployeeDocuments` entity will manage employee documents and their relevant information.

Examples include:

- Birth Certificate.
- National ID.
- Educational Certificates.
- Other official or employment-related documents.

Depending on the document type, relevant information may include:

- Document Type.
- Document Number.
- Issuing Authority.
- Issue Date.
- Expiration Date, when applicable.
- Document Status.
- Renewal or replacement information.

Not every document has an expiration date. Document attributes must reflect the nature and requirements of each document type.

Historical documents must be retained when replaced or updated, according to the applicable document retention rules.

## 5. Why Separate These Entities?

Separating hiring information, employment contracts, and employee documents provides several benefits:

- Better organization of employee-related information.
- Easier management of contracts and documents.
- Support for multiple contracts throughout an employee's employment lifecycle.
- Support for multiple documents of the same type.
- Preservation of historical records.
- Easier tracking of document expiration and renewal dates.
- Reduced duplication of information.
- Better maintainability and future extensibility.

## 6. Agreed Conceptual Decisions

The following decisions have been established:

- `HiringInformation` is a separate conceptual entity from `Employee`.
- Hiring information is independent of organizational assignments.
- `Assignment` represents the employee's organizational placement, not the original hiring process.
- `EmploymentContracts` is a separate conceptual entity.
- `EmployeeDocuments` is a separate conceptual entity.
- Contract renewals must preserve previous contract records.
- Document replacement and renewal must preserve relevant historical records.
- Original hiring information must not be changed simply because an employee moves to another branch or department.

## 7. Deferred Design Decisions

The following details will be analyzed during subsequent database design:

- Complete attributes of `HiringInformation`.
- Complete attributes of `EmploymentContracts`.
- Complete attributes of `EmployeeDocuments`.
- Whether hiring information can have multiple historical records.
- Document-specific validation and expiration rules.
- Contract renewal and replacement rules.
- Historical record retention policies.
- Entity relationships, cardinalities, keys, and constraints.

**Important:** The separate entities represent the agreed conceptual organization of the information. Their complete structures and relationships will be finalized after analyzing the remaining requirements.

----

# FR-19 — Authorized Review of Employee Information

## 1. Requirement Overview

**FR-19:** The system shall allow authorized HR personnel to review employee information.

This requirement confirms the previously established employee information access and authorization principles.

## 2. No New Entity or Attribute

FR-19 does not introduce any new conceptual entity or attribute.

The requirement is already covered by the existing `Employee` entity and the previously analyzed permission-based access control mechanism.

## 3. Employee Information Review Authorization

Authorized HR personnel must have the appropriate permission to review employee information.

The conceptual permission `Employee.View` is used as an illustrative example. Its final name may differ from the official Permissions Specification.

However, having this permission alone does not automatically grant access to all employee records.

Access must also be restricted to the explicitly authorized organizational scope.

The system must validate:

1. The user has the required employee viewing permission.
2. The user is explicitly authorized to access the relevant department.
3. The user is explicitly authorized to access the relevant branch.

Conceptually:

`CanViewEmployee = HasEmployeeViewPermission AND HasDepartmentAuthorization AND HasBranchAuthorization`

## 4. Consistency with Previous Requirements

FR-19 reinforces the following previously established principles:

- Employee information remains centralized within the `Employee` entity.
- Access to employee information is controlled through explicitly assigned permissions.
- System access does not automatically grant access to all employee records.
- HR personnel are company employees and do not automatically receive identical access rights.
- Department and branch authorization scopes must be enforced.
- Backend authorization must validate access independently of the user interface.

## 5. Agreed Decision

FR-19 does not require additional entities, attributes, or new authorization concepts.

It confirms the existing employee viewing and access control rules established in the analysis of FR-01, FR-03, and FR-10 through FR-13.

**Important:** FR-19 is treated as a confirmation of previously analyzed requirements, not as a new database design requirement.

----

# FR-20 — Company Department Information

## 1. Requirement Overview

**FR-20:** The system shall maintain information about company departments.

This requirement confirms the previously identified `Department` entity.

## 2. Department as an Existing Entity

The `Department` entity represents the different departments within the company.

It is responsible for storing and organizing the information related to each company department.

The detailed attributes of this entity will be identified later during the **Attributes Discovery** phase.

No detailed attributes are finalized at this stage.

## 3. Purpose of the Department Entity

The `Department` entity serves several important purposes:

- Stores information about all departments within the company.
- Represents the company's departmental organizational structure.
- Identifies the departments to which employees are assigned through their `Assignment` records.
- Provides an organizational context for classifying job roles.
- Supports department management, information updates, and status tracking.

## 4. Relationship with Employee Assignments and Job Roles

### Employee Assignments

Employees are associated with departments through their `Assignment` records.

This supports employees who may have multiple assignments across different departments.

### Job Roles

Job roles are organized within the company's departmental structure.

A job role is associated with its relevant department, according to the applicable organizational rules.

The detailed rules governing this association will be reviewed during further requirements analysis and database design.

## 5. Previously Agreed Decisions

The following concepts have already been established:

- `Department` is an independent entity.
- It is separate from the centralized `Employee` entity.
- All company departments must be represented within the system.
- Employee department assignments are represented through the `Assignment` concept.
- Department attributes will be identified during the Attributes Discovery phase.

## 6. Agreed Decision

FR-20 does not introduce a new entity because `Department` was already identified during the analysis of previous requirements, particularly FR-07.

This requirement confirms the need to maintain company department information and reinforces the existing conceptual design.

**Important:** The complete department attributes and entity relationships will be defined during their respective analysis and database design phases.

----

# FR-21 — Company Branch Information

## 1. Requirement Overview

**FR-21:** The system shall maintain information about company branches.

This requirement confirms the previously identified `Branch` entity.

## 2. Branch as an Existing Entity

The `Branch` entity represents the different branches belonging to the company.

It is responsible for storing and organizing the information related to each company branch.

The detailed attributes of this entity will be identified later during the **Attributes Discovery** phase.

No detailed attributes are finalized at this stage.

## 3. Purpose of the Branch Entity

The `Branch` entity serves several important purposes:

- Stores information about all company branches.
- Represents the company's branch structure.
- Identifies the branches to which employees are assigned through their `Assignment` records.
- Supports branch management and information updates.
- Provides organizational context for employee assignments across different company locations.

## 4. Relationship with Employee Assignments

Employees are associated with company branches through their `Assignment` records.

This supports employees who may have multiple simultaneous assignments across different branches.

The `Branch` entity remains independent of the `Employee` entity, while `Assignment` represents the employee's organizational placement within a particular branch.

## 5. Previously Agreed Decisions

The following concepts have already been established:

- `Branch` is an independent entity.
- It is separate from the centralized `Employee` entity.
- All company branches must be represented within the system.
- Employee branch assignments are represented through the `Assignment` concept.
- Branch attributes will be identified during the Attributes Discovery phase.

## 6. Agreed Decision

FR-21 does not introduce a new entity because `Branch` was already identified during the analysis of FR-08.

This requirement confirms the need to maintain company branch information and reinforces the existing conceptual design.

**Important:** The complete branch attributes and entity relationships will be defined during their respective analysis and database design phases.

----

# FR-22 — Employee Department Assignment

## 1. Requirement Overview

**FR-22:** The system shall support assigning employees to departments.

This requirement confirms that the system must support assigning employees to company departments.

## 2. Assignment Entity

The existing `Assignment` entity is responsible for representing an employee's assignment to a department.

It records which department an employee is assigned to, while keeping the `Employee` and `Department` entities independent.

## 3. Previously Identified Entities

- **Employee:** Represents the employee being assigned.
- **Department:** Represents the department to which the employee is assigned.
- **Assignment:** Represents the employee's organizational assignment to a department.

No new entity is introduced by this requirement.

## 4. Previously Agreed Decisions

- Employee-to-department assignments are represented through the existing `Assignment` entity.
- Department remains an independent entity.
- Department assignment information is not treated as a direct employee attribute.
- The `Assignment` entity supports the organizational assignment information identified in the previous requirements.

## 5. Attributes and Relationships

The detailed attributes of `Assignment` and its relationships with `Employee` and `Department` will be defined during the dedicated attributes and relationships analysis stages.

## 6. Conclusion

FR-22 confirms the previously identified `Assignment` entity and its responsibility for representing employee-to-department assignments.

No additional entity is required.

----

# FR-23 and FR-24 — Employee Branch Assignment and Authorized Organizational Information Access

## 1. FR-23 — Employee Branch Assignment

**Requirement:**

The system shall support assigning employees to company branches.

### 1.1 Existing Entities

This requirement confirms the previously identified entities:

- **Employee:** Represents the employee being assigned.
- **Branch:** Represents a company branch.
- **Assignment:** Represents the employee's organizational assignment, including the assigned branch.

### 1.2 Previously Agreed Decisions

- Employee-to-branch assignments are represented through the existing `Assignment` entity.
- `Branch` remains an independent entity.
- Branch assignment information is not treated as a direct employee attribute.
- The existing `Assignment` entity supports organizational assignments across company branches.

### 1.3 Conclusion

FR-23 confirms the existing `Assignment` and `Branch` entities.

No new entity is introduced.

---

## 2. FR-24 — Authorized Access to Department and Branch Information

**Requirement:**

The system shall allow authorized personnel to view department and branch information.

### 2.1 Existing Entities

This requirement concerns the previously identified entities:

- **Department:** Stores information about company departments.
- **Branch:** Stores information about company branches.

No additional entity is required.

### 2.2 Access Control

Viewing department and branch information must follow the previously established authorization principles:

- Users must have the appropriate explicitly assigned permission.
- Users must be authorized to access the relevant organizational scope.
- Having access to the system does not automatically grant access to all department and branch information.
- Authorization must be enforced by the backend.

### 2.3 Previously Agreed Decisions

- Department and Branch remain independent entities.
- Access to their information is controlled through the existing permission and authorization approach.
- Permission names and detailed access rules remain subject to the Permissions Specification and previously identified open decisions.

### 2.4 Conclusion

FR-24 confirms the existing authorization approach for viewing `Department` and `Branch` information.

No new entity or attribute is introduced.

---

## 3. Overall Conclusion

| Requirement | Analysis Result |
|---|---|
| FR-23 | Confirms the existing `Assignment` and `Branch` entities. |
| FR-24 | Confirms the existing `Department`, `Branch`, and authorization principles. |

Both requirements reinforce previously established decisions and do not introduce new entities or attributes.

----

# FR-25, FR-26, and FR-27 — Employee Employment Status and Status Change History

## 1. FR-25 — Maintaining Employee Employment Status

**Requirement:**

The system shall maintain the employment status of each employee.

### 1.1 Existing Entity: Employee

The `Employee` entity contains an attribute named `EmploymentStatus`.

This attribute represents the employee's current employment status.

**Decision:**
- `EmploymentStatus` is an attribute of the existing `Employee` entity.
- It represents the current status of the employee.

---

## 2. FR-26 — Supporting Employment Status Changes

**Requirement:**

The system shall support changes in employee employment status.

### 2.1 Existing Entity: Employee

The `EmploymentStatus` attribute must support updates whenever an authorized change to an employee's employment status is performed.

**Previously Agreed Decisions:**

- Changing employment status requires a dedicated permission.
- The status update permission is independent of general employee update permission.
- Having general employee update permission does not automatically grant permission to change employment status.
- Having status update permission does not grant permission to modify other employee information.
- Status updates are restricted to the `EmploymentStatus` attribute.

---

## 3. FR-27 — Historical Record of Employment Status Changes

**Requirement:**

The system shall maintain a complete historical record of relevant employee employment status changes.

### 3.1 New Entity: EmployeeStatusHistory

This requirement introduces a new entity named `EmployeeStatusHistory`.

Its responsibility is to maintain an audit and historical record of changes made to the `EmploymentStatus` attribute.

The purpose of this entity is to preserve the details of each status change rather than keeping only the employee's current status.

### 3.2 Information to Be Recorded

The historical record must allow the system to identify:

| Information | Purpose |
|---|---|
| Employee | Identifies the employee whose status was changed. |
| PreviousStatus | Identifies the status before the change. |
| NewStatus | Identifies the status after the change. |
| ChangeReason | Explains why the status was changed. |
| ChangedBy | Identifies the user who performed the change. |

### 3.3 Important Distinction

Two different people-related references must be distinguished:

- **Employee:** The person whose employment status was changed.
- **ChangedBy:** The user who performed the status change.

They may refer to two different people.

### 3.4 Historical Data Preservation

The responsibilities of the two entities are distinct:

- `Employee` maintains the employee's current `EmploymentStatus`.
- `EmployeeStatusHistory` maintains the historical records of changes to that attribute.

Updating the current status must not overwrite or erase the previous historical records.

---

## 4. Consolidated Analysis Decisions

| Requirement | Analysis Result |
|---|---|
| FR-25 | Confirms `EmploymentStatus` as an attribute of `Employee`. |
| FR-26 | Confirms that the employee's employment status can be updated under the previously agreed authorization rules. |
| FR-27 | Introduces `EmployeeStatusHistory` to preserve the historical changes made to `EmploymentStatus`. |

### Identified Entities

- `Employee` — Existing entity.
- `EmployeeStatusHistory` — New entity introduced by FR-27.

### Final Conclusion

The employee's current employment status is maintained in the `Employee` entity through the `EmploymentStatus` attribute.

All relevant changes to this attribute must be recorded separately in `EmployeeStatusHistory`, allowing the system to identify the affected employee, the previous and new statuses, the reason for the change, and the user who performed it.

The detailed attributes and relationships will be addressed in their dedicated analysis stages.

----

### FR-28: Employee Information Change History

The system shall maintain historical records of relevant changes made to employee information.

These records shall allow the system to identify the employee whose information was changed, the user who performed the change, the reason for the change, the date and time of the change, and the previous and new values.

This history shall provide a record of relevant employee information changes, such as changes to phone numbers, email addresses, registration documents, identification documents, and other employee information.

----

FR-29: Employee History Review
Requirement:

The system shall allow authorized HR personnel to review employee history.

Analysis:

This requirement confirms that authorized HR personnel must be able to review the historical records associated with an employee.

The review shall include the historical records maintained by the system, particularly:
- Employee Status History: To review the changes that occurred to the employee's employment status.
- Employee Information Change History: To review relevant changes made to the employee's information, including previous values, new values, reasons for changes, users who performed the changes, and change dates.
Entity Impact:

No new entity is introduced by this requirement.

The requirement relies on the existing historical records:
- EmployeeStatusHistory
- EmployeeInformationChangeHistory
Important Business Rule:

Access to employee history must be restricted to authorized HR personnel. The ability to review employee history does not automatically grant access to modify employee information or historical records.

FR-30: Employee Information Retention
Requirement:

The system shall preserve relevant employee information after an employee leaves the company.

Analysis:

This requirement establishes that employee information and historical records must remain preserved after the employee leaves the company.

The system shall use Soft Delete rather than permanently deleting the employee record.

When an employee leaves the company, the system must retain the relevant information associated with the employee, including:
- The reason for leaving the company.
- The details and circumstances surrounding the employee's departure.
- The relevant supporting documents associated with the departure, such as:
  - Resignation documents.
  - Termination or dismissal documents.
  - Contract expiration documents.
The employee's historical records must also remain preserved, including employee status changes and relevant employee information changes.

Entity Impact:

No new entity is confirmed by this requirement at this stage.

The requirement reinforces the need to preserve the existing employee records and their associated historical information.

Important Business Rules:
- Employees who leave the company must not be permanently deleted from the system.
- Soft Delete must be used to preserve employee records.
- Relevant departure reasons, details, and supporting documents must be retained.
- Historical records associated with the employee must remain available after departure, subject to the appropriate authorization rules.
Important Note:

The detailed representation of employee departure information and its associated attributes will be examined during the Entity and Attribute Discovery phases. No additional entity or attributes are being finalized at this stage.

----

وعموما ايوه في ناس مسؤوله بناء علي صلاحياتهم
FR-31: Employee Branch and Department Assignment History
Requirement:

The system shall allow authorized personnel to view an employee's current and historical branch and department assignments.

Analysis:

This requirement confirms that the system must provide authorized personnel with the ability to review an employee's organizational assignments, both current and historical.

Since the system uses the Assignment concept to represent an employee's placement within the organization, the assignment records must make it possible to identify:

The employee's current department and branch assignments.

The employee's previous department and branch assignments.

The changes that occurred to the employee's organizational placement over time.

The assignments associated with a specific employee, whether current or historical.

This allows authorized personnel to understand where an employee is currently assigned and review their previous organizational placements.

Entity Impact:

No new entity is introduced by this requirement.

It relies on the existing entities:

Employee

Assignment

Department

Branch

The Assignment entity remains responsible for representing the employee's organizational placement, while Department and Branch represent the organizational units associated with that assignment.

Important Business Rules:

Viewing current and historical assignments must be restricted to authorized personnel.

Authorization must be determined based on the permissions assigned to the user.

Being an HR employee, manager, or member of a particular department or branch does not automatically grant access to all employee assignments.

The existing Department and Branch authorization rules must be enforced when accessing assignment information.

Historical assignment information must remain available for authorized review, not just the employee's current placement.

Important Note:

The requirement does not introduce a new assignment-history entity. Historical organizational placement is part of the existing Assignment concept.

----

FR-32: Direct Manager Information
Requirement:

The system shall maintain the direct manager information for each employee.

Analysis:

This requirement establishes that the system must maintain information identifying the direct manager responsible for each employee.

The system must be able to identify who manages an employee within the organizational structure. This is important because managers are responsible for supervising employees assigned to their departments and handling their related managerial responsibilities.

The system must also maintain information identifying the manager responsible for each department, since the department manager is responsible for the employees working under that department.

Entity Impact:

No new entity is introduced by this requirement.

The manager information will be represented as an attribute within the existing organizational structure, rather than introducing a separate Manager entity.

The existing Employee entity already represents all employees, including those who hold managerial positions. Therefore, a manager is still an Employee, not a separate type of entity.

Important Business Rules:
- Each employee's direct manager must be identifiable.
- The manager responsible for a department must be identifiable.
- Managerial responsibility must be maintained explicitly and must not be assumed merely because an employee belongs to a department.
- Access to managerial information and related employee operations remains subject to the existing authorization and permission rules.
Important Note:

The exact attributes and how the direct manager information will be represented will be addressed during Attribute Discovery.

No separate Manager entity is introduced at this stage.

----

FR-33: Organizational Reporting Relationships
Requirement:

The system shall support organizational reporting relationships between employees.

Analysis:

This requirement establishes that the system must support and maintain the reporting structure between employees within the organization.

The system must be able to identify the reporting relationships between employees, showing which employees report to which managers within the organizational hierarchy.

This allows the organization to understand its reporting structure and identify managerial responsibilities across the organization.

The reporting relationships must reflect the actual organizational hierarchy rather than being based only on department or branch membership.

Entity Impact:

No new entity is introduced by this requirement at this stage.

The reporting relationship can be represented through the existing Employee concept, since managers and employees are both represented as employees within the system.

The exact attribute structure required to represent these relationships will be addressed during Attribute Discovery.

Important Business Rules:
- The system must support reporting relationships between employees.
- Reporting relationships must identify the employee's manager within the organizational hierarchy.
- Managerial relationships must be explicitly maintained.
- Reporting relationships must not be automatically inferred from department or branch membership.

FR-34: Primary Direct Manager
Requirement:

The system shall allow each employee to have a primary direct manager, except employees holding the highest organizational position.

Analysis:

This requirement establishes that each employee must have one primary direct manager who is directly responsible for them within the organizational structure.

However, employees holding the highest organizational positions are exceptions to this rule because they do not report to another manager within the company's organizational hierarchy.

For example, the Chief Executive Officer (CEO) or the highest-ranking company director may not have a direct manager within the organization.

This means the system must support employees who have a primary direct manager as well as employees who legitimately have no direct manager because they occupy the highest organizational position.

Entity Impact:

No new entity is introduced by this requirement.

The primary direct manager information will be maintained using the existing Employee entity, where the manager is also an employee within the system.

Important Business Rules:
- Each employee must have one primary direct manager.
- Employees holding the highest organizational position are exempt from this requirement.
- The primary direct manager must be identifiable for each employee.
- An employee without a direct manager must represent a legitimate exception based on their organizational position, not an arbitrary missing value.
- The reporting relationship must reflect the actual organizational hierarchy.
Important Note:

FR-32, FR-33, and FR-34 are related but establish different aspects of managerial information:
- FR-32: Maintains direct manager information.
- FR-33: Supports organizational reporting relationships between employees.
- FR-34: Establishes the rule that each employee has one primary direct manager, with an exception for the highest organizational positions.
The exact attributes and representation of these relationships will be determined during Attribute Discovery.

----

FR-35: Official Employee Identification Documents
Requirement:

The system shall maintain official identification documents associated with each employee.

Analysis:

This requirement introduces a new and independent concept: Official Identification.

Official identification documents represent the formal documents used to identify and verify an employee's identity, such as:
- National Identity Cards.
- Passports.
- Driving Licenses.
- Residence Permits.
- Other official identification documents accepted by the company.
Although these documents belong to an employee, they represent a different type of information from the employee's personal information and contact information.

Employee personal information describes the employee as a person, while official identification documents represent the legal documents used to establish and verify their identity.

An employee may have multiple official identification documents, including multiple documents of the same type. These documents must be maintained independently, with their own identification details and statuses.

The system must also preserve previous identification documents when an employee changes their primary identification document or when an existing document expires or gets cancelled.

Entity Impact:
New Independent Entity
A new entity named OfficialIdentification must be introduced.

This entity must be maintained separately from the existing Employee entity.

The Employee entity remains responsible for storing the employee's personal information, while OfficialIdentification is responsible for maintaining the employee's official identification documents.

Important Business Rules:
1. Every employee must have at least one official identification document accepted by the company.
2. An employee may have multiple official identification documents.
3. An employee may have multiple documents of the same type, including multiple passports or national identity documents.
4. Each identification document must have a document type and identification number.
5. Each identification document must have an issuing country or issuing authority, depending on the document type.
6. Each employee must have exactly one Primary Identification Document at a time.
7. An employee may change their Primary Identification Document, while preserving information about previous documents.
8. Each identification document must have a status:
   - Valid
   - Expired
   - Cancelled
9. Expired or cancelled identification documents must not be permanently deleted from the employee's records.
10. Identification document numbers must be unique within the same document type and issuing authority, according to the company's identification validation policy.
11. Authorized HR personnel may add, update, or change an employee's identification documents.
12. Changes to identification documents must preserve relevant historical information.
Important Distinction:

OfficialIdentification is a separate entity and must not be treated as a collection of attributes inside the Employee entity.

The separation is necessary because official identification documents have their own business rules, multiple records per employee, independent statuses, and historical requirements.

Relationship with Existing Concepts:
- Employee: Maintains the employee's personal information.
- OfficialIdentification: Maintains the employee's official identification documents.
- EmployeeInformationChangeHistory: Maintains historical records of relevant employee information changes.
Important Note:

The exact attributes, relationships, and representation of identification document history will be addressed during the appropriate discovery phases. No additional entities or attributes are being finalized at this stage.

----

![001-HR-MODULE-ENTITY-DISCOVERY](/001-ENTITY-AND-ATTRIBUTES-DISCOVERY-MODULES/001-HR-MODULE/HR-MODULE-IMAGES/001-HR-MODULE-ENTITY-DISCOVERY.svg)
