# HR Module — Attribute Values Reference

This document describes the expected values or stored content for every attribute in the HR Module tables.

**Value definition:**

- **Requirement-defined values:** Values explicitly stated in the business requirements.
- **Examples:** Illustrative values that are not confirmed as mandatory choices.
- **No fixed values specified:** The requirements do not define a fixed list of values.

---

## 1. BRANCHES

| Attribute                    | Values / Stored Content                                                    |
| ---------------------------- | -------------------------------------------------------------------------- |
| `BranchCode`                 | A company-defined branch code. Example: `BR-001`, `BR-002`.                |
| `BranchName`                 | The actual branch name. Example: `Cairo Main Branch`, `Alexandria Branch`. |
| `BranchStatus`               | **Active**, **Inactive**.                                                  |
| `BranchAddressCountry`       | The country name. Example: `Egypt`, `Saudi Arabia`.                        |
| `BranchAddressCity`          | The city name. Example: `Cairo`, `Alexandria`, `Riyadh`.                   |
| `BranchAddressStreet`        | The street address. Example: `Tahrir Street`.                              |
| `BranchEmail`                | The branch contact email. Example: `cairo@company.com`.                    |
| `BranchPhoneNumber`          | The branch contact phone number. Example: `+20212345678`.                  |
| `BranchCreationDate`         | The actual date the branch was created.                                    |
| `BranchLastModificationDate` | The date of the latest modification to the branch information.             |
| `BranchManager`              | The employee designated as the branch manager. Example: `EMP-001`.         |

**Requirement-defined values:** `BranchStatus` = Active / Inactive.

---

## 2. EMPLOYEE_STATUS_HISTORY

| Attribute                   | Values / Stored Content                                                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `EmployeeNumber`            | The employee number of the employee whose status changed. Example: `EMP-001`.                                                             |
| `PreviousEmployeeStatus`    | One of the employment status values listed below.                                                                                         |
| `NewEmployeeStatus`         | One of the employment status values listed below.                                                                                         |
| `EffectiveDatetime`         | The date and time when the status change becomes effective.                                                                               |
| `RecordedDateTime`          | The date and time when the change was recorded in the system.                                                                             |
| `ReasonOfStatusChange`      | A written explanation of the status change. Example: `Employee submitted a resignation`.                                                  |
| `ResponsibleEmployeeNumber` | The identifier of the user responsible for recording or executing the change. Example: `EMP-015`, if the responsible user is an employee. |
| `NewStatusApproval`         | An approval reference or supporting document reference, when applicable. Example: `APP-102` or a document reference.                      |
| `AdditionalNotes`           | Optional explanatory notes. Example: `Approved by HR management`.                                                                         |

### Employment Status Values

The following values are explicitly listed in FR-27:

1. `Draft`
2. `Pending Approval`
3. `Pre-boarding`
4. `Active`
5. `On Leave`
6. `Suspended`
7. `Notice Period`
8. `Terminated`
9. `Resigned`
10. `Retired`
11. `Deceased`

**Important:** These values apply to both `PreviousEmployeeStatus` and `NewEmployeeStatus`.

---

## 3. EMPLOYEES

| Attribute                            | Values / Stored Content                                                                                                                                                                                 |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EmployeeNumber`                     | A unique company employee number. Example: `EMP-001`.                                                                                                                                                   |
| `EmployeeStatus`                     | One of the employment status values defined in FR-27: Draft, Pending Approval, Pre-boarding, Active, On Leave, Suspended, Notice Period, Terminated, Resigned, Retired, Deceased.                       |
| `EmployeeFullName`                   | The employee's actual full name. Example: `Ahmed Mohamed Ali`.                                                                                                                                          |
| `EmployeeDateOfBirth`                | The employee's actual date of birth.                                                                                                                                                                    |
| `EmployeeGender`                     | **Male**, **Female**.                                                                                                                                                                                   |
| `EmployeeMaterialStatus`             | Single – Married – Divorced – Widowed – Separated – Engaged                                                                                                                                             |
| `EmployeePhoto`                      | The employee's personal photo or a reference to the stored photo.                                                                                                                                       |
| `EmployeeNationality`                | The employee's nationality. Example: `Egyptian`, `Saudi`, `Jordanian`.                                                                                                                                  |
| `EmployeePhoneNumber`                | One or more actual personal phone numbers. Example: `+201012345678`.                                                                                                                                    |
| `EmployeePhoneNumberStatus`          | Active / Inactive.                                                                                                                                                                                      |
| `EmployeePhoneNumberType`            | Primary – Secondary                                                                                                                                                                                     |
| `EmployeeEmail`                      | The employee's personal email address. Example: `ahmed@gmail.com`.                                                                                                                                      |
| `EmployeeEmailStatus`                | Active / Inactive.                                                                                                                                                                                      |
| `EmployeeCompanyEmail`               | The employee's company email address. Example: `ahmed@company.com`.                                                                                                                                     |
| `EmployeeCompanyEmailStatus`         | Active – Inactive – Verified – Unverified – Pending Verification – Suspended – Bounced                                                                                                                  |
| `EmployeeEmergencyPhoneNumber`       | The phone number of an emergency contact. Example: `+201055555555`.                                                                                                                                     |
| `EmployeeEmergencyPhoneNumberStatus` | &#x20;Active / Inactive.                                                                                                                                                                                |
| `EmployeeEmergencyPersonName`        | The actual name of the emergency contact. Example: `Mohamed Ahmed`.                                                                                                                                     |
| `EmergencyPersonRelationShip`        | The relationship between the employee and the emergency contact. Examples: `Father`, `Mother`, `Brother`, `Sister`, `Spouse`. The requirements require the relationship but do not define a fixed list. |
| `EmployeeAddressNumber`              | The building or property number, if applicable. Example: `15`.                                                                                                                                          |
| `EmployeeAddressType`                | Primary – Secondary                                                                                                                                                                                     |
| `EmployeeAddressCountry`             | The country of the employee's residential address. Example: `Egypt`.                                                                                                                                    |
| `EmployeeAddressCity`                | The city of the employee's residential address. Example: `Cairo`.                                                                                                                                       |
| `EmployeeAddressStreet`              | The street of the employee's residential address. Example: `Nasr Street`.                                                                                                                               |
| `EmployeePostalCode`                 | The postal code of the residential address. Example: `11511`.                                                                                                                                           |

### Important Notes

- FR-15 explicitly requires multiple phone numbers to be supported.
- FR-15 allows multiple residential addresses and requires one current primary address

---

## 4. EMPLOYEE_INFO_CHANGE_HISTORY

| Attribute                   | Values / Stored Content                                                                                                                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EmployeeNumber`            | The employee number of the employee whose information changed. Example: `EMP-001`.                                                                  |
| `ResponsibleEmployeeNumber` | The identifier of the person who performed the change. Example: `EMP-015`.                                                                          |
| `CoulmnName`                | The name of the employee information attribute that changed. Examples: `EmployeePhoneNumber`, `EmployeeEmail`, `EmployeeNationality`.               |
| `ChangeType`                | The type of change. Suggested examples: `Add`, `Update`, `Remove`. These values are not explicitly defined in FR-28.                                |
| `OldValue`                  | The previous value before the change. Example: `ahmed@gmail.com`.                                                                                   |
| `NewValue`                  | The new value after the change. Example: `ahmed.ali@gmail.com`.                                                                                     |
| `Approval`                  | An approval reference or approval information, if applicable. The requirements do not define permitted values or require approval for every change. |
| `ReasonOfChange`            | A written explanation of why the information was changed. Example: `Employee updated personal contact information`.                                 |
| `ChangeDate`                | The date and time when the information change occurred.                                                                                             |

**Important:** FR-28 only requires historical records of relevant employee information changes. The exact change categories and detailed values are not defined in the current requirement.

---

## 5. EMPLOYEE_HINRING_INFORMATION

| Attribute                   | Values / Stored Content                                                                                                                                                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EmployeeNumber`            | The employee number. Example: `EMP-001`.                                                                                                                                                                                               |
| `EmployeehiringDate`        | The employee's actual Hire Date.                                                                                                                                                                                                       |
| `EmployeeType`              | **Full-Time**, **Part-Time**, **Temporary**. These are the examples explicitly listed in FR-16.                                                                                                                                        |
| `EmployeeContractType`      | The employee's contract type. FR-16 requires this value but does not provide a list of permitted contract types. Examples for consideration: `Fixed-Term`, `Indefinite`, `Temporary`. These are illustrative, not requirement-defined. |
| `EmployeeContractStartDate` | The actual start date of the employment contract, when a contract exists.                                                                                                                                                              |
| `EmployeeContractEndDate`   | The actual contract end date, when applicable.                                                                                                                                                                                         |
| `EmployeeHiringManager`     | The employee responsible for the hiring process. Example: `EMP-015`. The current requirements do not explicitly require this attribute.                                                                                                |
| `EmployeeOfferDate`         | The date the employment offer was issued. The current requirements do not explicitly require this attribute.                                                                                                                           |
| `EmployeeOfferAcceptDate`   | The date the employee accepted the offer. The current requirements do not explicitly require this attribute.                                                                                                                           |
| `EmployeeProbationPeriod`   | The employee's probation duration. Example: `3 Months`, `6 Months`. FR-16 says this information is optional but does not define permitted durations.                                                                                   |

### Employment Type Values

FR-16 explicitly provides these examples:

1. `Full-Time`
2. `Part-Time`
3. `Temporary`

---

## 6. EMPLOYEE_ASSIGNMENT

| Attribute                  | Values / Stored Content                                                                                                                                               |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EmployeeNumber`           | The employee number. Example: `EMP-001`.                                                                                                                              |
| `EmployeeAssignmentNumber` | A company-defined assignment identifier. Example: `ASG-001`.                                                                                                          |
| `EmployeeBranchNumber`     | The branch identifier associated with the assignment. Example: `BR-001`.                                                                                              |
| `EmployeeBranchType`       | Suggested values: `Primary`, `Additional`. These represent the primary branch and additional branch assignments described in FR-16.                                   |
| `EmployeeDepartmentNumber` | The department identifier associated with the assignment. Example: `DEP-001`.                                                                                         |
| `EmployeeDepartmentType`   | Suggested values: `Primary`, `Additional`. These represent the primary department and additional department assignments described in FR-16.                           |
| `EmployeeJobRole`          | The employee's actual job role. Examples: `Accountant`, `HR Specialist`, `Sales Representative`, `Branch Manager`. These are examples, not a list specified by FR-16. |
| `EmployeeJobRoleType`      | Permanent – Fixed-Term – Temporary – Full-Time – Part-Time – Freelance – Internship – Seasonal                                                                        |
| `EmployeeManager`          | The employee designated as responsible manager for the assignment, when applicable. Example: `EMP-010`.                                                               |
| `EmployeeStartDate`        | The actual start date of the assignment.                                                                                                                              |
| `EmployeeEndDate`          | The actual end date of the assignment, when applicable.                                                                                                               |
| `EmployeeAssignmentStatus` | Suggested values: `Active`, `Ended`. The requirements distinguish active and ended assignments.                                                                       |

### Assignment Designation Values

- `Primary`
- `Additional`

These values describe the assignment's designation, not the employee's employment status.

### Assignment Status Values

- `Active`
- `Ended`

---

## 7. EMPLOYEE_OFFICIAL_IDENTIFICATION

| Attribute                              | Values / Stored Content                                                                                                                                         |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EmployeeOfficialIdentification`       | The official identification document itself or a reference to its stored file. The exact meaning of this attribute needs clarification.                         |
| `EmployeeIdentificationType`           | The type of official identification document. Examples: `National ID`, `Passport`, `Residence Permit`. The company must define which document types it accepts. |
| `EmployeeOfficialIdentificationNumber` | The actual identification number printed on the document. Example: `29801011234567`.                                                                            |
| `EmployeeIssuingAuthority`             | The authority that issued the document. Example: `Ministry of Interior`. Required depending on the document type.                                               |
| `EmployeeIssuingCountry`               | The country that issued the document. Example: `Egypt`, `Saudi Arabia`. Required depending on the document type.                                                |
| `EmployeeIdentificationPriority`       | **Primary**, **Secondary**.                                                                                                                                     |
| `EmployeeIdentificationStatus`         | **Valid**, **Expired**, **Cancelled**.                                                                                                                          |
| `AdditionalNotes`                      | Optional notes related to the identification document. Example: `Document submitted for verification`.                                                          |
| `EmployeeIdentificationDateTime`       | The date and time associated with an identification-related event. The exact event represented by this attribute is not specified in FR-14.                     |

### Identification Priority Values

1. `Primary`
2. `Secondary`

FR-14 requires exactly one Primary Identification Document per employee at a time. Other identification documents may be Secondary.

### Identification Status Values

1. `Valid`
2. `Expired`
3. `Cancelled`

### Identification Type Examples

- `National ID`
- `Passport`
- `Residence Permit`

These are examples of possible document types. The requirements say accepted official identification documents but do not provide the complete accepted-document list.

---

## 8. DEPARTMENTS

| Attribute                        | Values / Stored Content                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `Departmentname`                 | The actual department name. Example: `Human Resources`, `Finance`, `Sales`.                                  |
| `DepartmentCode`                 | A company-defined department code. Example: `DEP-001`, `DEP-002`.                                            |
| `DepartmentStatus`               | **Active**, **Inactive**.                                                                                    |
| `DepartmentDescription`          | A written description of the department. Example: `Responsible for employee administration and recruitment`. |
| `DepartmentCreationDate`         | The actual date the department was created.                                                                  |
| `DepartmentManager`              | The employee currently designated as department manager. Example: `EMP-005`.                                 |
| `DepartmentLastModificationDate` | The date of the latest modification to the department information.                                           |
|                                  |                                                                                                              |

### Department Status Values

1. `Active`
2. `Inactive`

---

## 9. SYSTEMROLES

| Attribute                | Values / Stored Content                                                                                                     |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| `SystemRoleNumber`       | A company-defined system role identifier. Example: `ROLE-001`.                                                              |
| `SystemRoleName`         | The name of the predefined system role. The exact role names must be defined by the company's access-control specification. |
| `SystemRoleStatus`       | Active – Inactive – Deleted – Archived – Suspended – Deprecated – Disabled – Draft – Pending Review – Retired               |
| `SystemRoleCreationDate` | The date the system role was created.                                                                                       |
| `SystemRoleUpdateDate`   | The date the system role was last updated.                                                                                  |

### System Role Name

The current requirements establish that predefined system roles exist, but they do not provide the official role names or a complete list of permitted values.

Do not treat examples such as `HR`, `Manager`, or `Administrator` as confirmed system roles unless they are approved in the access-control specification.

---

## 10. SYSTEMPERMISSION

| Attribute                      | Values / Stored Content                                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `SystemPermissionNumber`       | A company-defined permission identifier. Example: `PERM-001`.                                                             |
| `SystemPermissionStatus`       | Active – Inactive – Deleted – Archived – Suspended – Deprecated – Disabled – Draft – Pending Review – Retired             |
| `SystemPermissionName`         | The official name of a system permission. The exact permission names must be defined in the access-control specification. |
| `SystemPermissionCreationDate` | The date the system permission was created.                                                                               |
| `SystemPermissionUpdateDate`   | The date the system permission was last updated.                                                                          |

### System Permission Name

The current requirements establish that permissions exist and must be explicitly assigned. However, they do not enumerate the official permission names or their complete list of values.

Do not assume permission names such as `ViewEmployees`, `EditEmployees`, or `DeleteEmployees` are confirmed requirements.

