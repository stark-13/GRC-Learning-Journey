# GRC Analysis – Day 01

## Case Study: Excessive Access to a Customer Database

This repository contains my Day 1 Governance, Risk, and Compliance (GRC) case analysis. The exercise explores how a GRC professional can identify and assess an access-control risk, investigate the business need for access, and recommend appropriate controls.

## 1. Case Scenario

A company has **10 employees with access to its customer database**, even though only **4 employees currently need that access** to perform their job responsibilities.

The key concern is excessive access to sensitive customer information. The scenario indicates a potential risk; it does not prove that misuse or a security incident has occurred.

## 2. Initial GRC Assessment

### Main risk

Employees who do not require database access for their current responsibilities may retain excessive permissions. If an account is misused or compromised, sensitive customer information could be accessed, modified, or disclosed without an appropriate business justification.

### First step as a GRC professional

Before changing permissions, review:

- Current user access permissions.
- Each employee's job responsibilities.
- Access request and approval records.

This review helps establish which employees have a legitimate business need for database access.

## 3. Proposed Access Review

The example below illustrates how access should be assessed against job responsibilities. It is an illustrative allocation from the case analysis, not a claim about real employees.

| Employee | Example role | Customer database access in the example | Initial review consideration |
|---|---|---:|---|
| Employee A | Database Administrator | Yes | Access is relevant to database duties; verify the required level of privilege and approval. |
| Employee B | Security Analyst | Yes | Confirm the specific security duties that require database access. |
| Employee C | Customer Support | Yes | Confirm the customer-support tasks and data scope that require access. |
| Employee D | Finance Officer | Yes | Verify the finance-related business need and permitted data scope. |
| Employees E–J | No database-related duties | No | Access is not indicated as necessary by the example role; validate with the relevant manager and approval records before removal. |

**Important:** Do not assume that the six employees without an identified database-related duty have malicious intentions. The appropriate response is to investigate the business need and evidence, then adjust access based on verified responsibilities and approvals.

## 4. GRC Principle Applied: Principle of Least Privilege (PoLP)

The Principle of Least Privilege means granting users only the access necessary to perform their assigned responsibilities.

For this case, access should be limited to employees with an approved business need, with permissions restricted to the level required for their work.

Key distinction:

- **Risk is a possibility, not proof that an incident has happened.**
- Excessive permissions are a condition that may increase risk; they do not, by themselves, establish that an employee has misused access.

## 5. Example Risk Register Entry

| Field | Assessment |
|---|---|
| Risk title | Excessive access privileges to the customer database |
| Risk description | Employees who do not require database access for their current responsibilities may retain excessive permissions. If their accounts are misused or compromised, sensitive customer information could be accessed, modified, or disclosed without appropriate business justification. |
| Potential impact | Customer data exposure; financial and reputational damage; regulatory and legal consequences. |

## 6. Recommended Controls

1. **Role-Based Access Control (RBAC):** Align permissions with approved job roles and responsibilities.
2. **Principle of Least Privilege:** Grant only the minimum access needed to perform assigned duties.
3. **Periodic access reviews:** Reassess user permissions regularly and when job responsibilities change.
4. **Access approval records:** Maintain evidence of who approved access and the business reason for it.
5. **Database activity monitoring:** Monitor activity and investigate unusual access patterns.

## 7. Practical GRC Approach

The case analysis follows this sequence:

1. **Identify the situation:** Ten employees have database access, but only four currently need it for their work.
2. **Identify the risk:** Excessive access may increase the possibility of unauthorized access to customer information.
3. **Gather evidence:** Review permissions, job responsibilities, and approval records.
4. **Assess business need:** Validate access requirements with the relevant managers and system owner.
5. **Recommend controls:** Apply least privilege, role-based access, periodic reviews, documented approvals, and activity monitoring.
6. **Review and follow up:** Confirm that approved permissions reflect current responsibilities and that exceptions are documented.

## 8. Key Takeaways

- Access should be based on a legitimate and documented business need.
- Apply least privilege to reduce unnecessary exposure.
- Review evidence before deciding whether access should be changed.
- Do not equate excessive access with malicious intent or a confirmed incident.
- Good GRC analysis considers people, processes, business responsibilities, risks, and controls.

## 9. Learning Reflection

This exercise helped me understand that GRC is not about making assumptions or blaming employees. It is about examining the situation objectively, validating business requirements, identifying potential risks, and recommending proportionate controls.

It also reinforced the importance of distinguishing a potential risk from a confirmed incident.

---

**Author:** Radsaran Ehalaivan  
**Topic:** Governance, Risk, and Compliance (GRC) – Day 01  
**Focus:** Access control, least privilege, risk assessment, and recommended controls

![Project Screenshot](GRC-DAY-01.jpeg)

> This is an educational case analysis based on the scenario provided for Day 1 GRC learning. The employee names and role allocations are illustrative. No real customer data or employee records are included.
