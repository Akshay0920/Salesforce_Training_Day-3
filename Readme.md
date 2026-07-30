# Salesforce Interview Readiness Bootcamp – Day 3 Assignment

---

# Features Implemented

## Feature 1 – Auto Populate Application Date

### Description

Whenever a new Application is created, the Application Date is automatically populated with the current date.

### Tool Used

Record-Triggered Flow (Before Save)

### Screenshot

![Screenshot 1](screenshots/application-date-flow.png)
---

> **Insert Screenshot:** Start Element Configuration

---

> **Insert Screenshot:** Assignment Element

---

> **Insert Screenshot:** Successful Execution

---

## Feature 2 – Email Notification

### Description

Whenever a student submits an Application, an email notification is automatically sent to the Placement Officer.

### Tool Used

Record-Triggered Flow (After Save)

### Screenshot

> **Insert Screenshot:** Email Flow Canvas

---

> **Insert Screenshot:** Email Action Configuration

---

> **Insert Screenshot:** Successful Email Flow Execution

---

## Feature 3 – Automatic Offer Letter Creation

### Description

Whenever the Application Status changes to **Selected**, Salesforce automatically creates an Offer Letter record.

### Tool Used

Record-Triggered Flow (After Save)

### Screenshot

> **Insert Screenshot:** Offer Letter Flow Canvas

---

> **Insert Screenshot:** Create Records Element

---

> **Insert Screenshot:** Offer Letter Record Created Successfully

---

# Validation Rules

## Validation Rule 1

### Requirement

Student CGPA must be greater than or equal to the Job's Minimum CGPA.

### Formula

```text
Student__r.CGPA__c < Job__r.Minimum_CGPA__c
```

### Error Message

```
Student CGPA is below the minimum requirement.
```

### Screenshot

> **Insert Screenshot:** Validation Rule 1

---

## Validation Rule 2

### Requirement

Application Date cannot be after the Job Closing Date.

### Formula

```text
Application_Date__c > Job__r.Closing_Date__c
```

### Error Message

```
Application Date cannot be after the Job Closing Date.
```

### Screenshot

> **Insert Screenshot:** Validation Rule 2

---

## Validation Rule 3

### Requirement

Mandatory fields cannot be left blank.

### Formula

```text
OR(
ISBLANK(Student__c),
ISBLANK(Job__c)
)
```

### Error Message

```
Student and Job are mandatory fields.
```

### Screenshot

> **Insert Screenshot:** Validation Rule 3

---

# Part 3 – Design Challenge

| Requirement | Solution | Reason |
|-------------|----------|--------|
| Reject duplicate applications | Validation Rule | Prevents duplicate records from being saved |
| Auto-fill Application Date | Flow | Simple declarative automation |
| Send Email | Flow | Built-in email action |
| Reject low CGPA | Validation Rule | Prevents invalid applications |
| Create Offer Letter | Flow | Automatically creates related records |

---

# Part 6 – Trigger vs Flow Debate

## 1. Update a field automatically

**Flow**

Simple field updates are best handled using Flow.

---

## 2. Create a related record

**Flow**

Flows can easily create related records without Apex.

---

## 3. Send an email notification

**Flow**

Flow provides built-in email actions.

---

## 4. Call an external REST API

**Trigger (Apex)**

Apex is required for HTTP callouts to external systems.

---

## 5. Perform complex calculations involving multiple objects

**Trigger (Apex)**

Complex business logic is easier to implement in Apex.

---

## 6. Process 10,000 imported records

**Trigger (Apex)**

Apex provides better performance and scalability for large data volumes.

---

# Part 8 – Debugging Challenge

## 1. What problem might occur?

Multiple automations updating the same field can cause conflicts and unexpected behavior.

---

## 2. Could automation repeatedly execute?

Yes.

Triggers, Flows, and Workflows updating the same field can repeatedly fire each other, causing recursion.

---

## 3. How would you redesign this solution?

I would keep automation in one place whenever possible.

- Use Validation Rules for validation.
- Use Flow for declarative automation.
- Use Apex only for complex logic.

This reduces maintenance and avoids automation conflicts.

---

# Requirements Solved Using Flow

- Auto-fill Application Date
- Send Email Notification
- Create Offer Letter Record

---

# Requirements Solved Using Validation Rules

- Reject Low CGPA
- Prevent Late Applications
- Ensure Mandatory Fields

---

# Requirements That Would Need Apex

- External REST API Integration
- Complex Multi-object Business Logic
- Large-scale Data Processing
- Advanced Calculations

---

# Conclusion

This assignment demonstrates the implementation of Salesforce declarative automation using Record-Triggered Flows and Validation Rules. The Placement Management System now automates application processing, enforces business rules, and maintains data integrity without requiring Apex for standard automation scenarios.
