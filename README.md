# Tricentis Tosca – Oracle Prebuilt Library

A collection of prebuilt Tricentis Tosca automation assets for Oracle Fusion Cloud, designed to accelerate test automation across key Oracle business modules. This repository includes 204 test cases spanning 13 Oracle functional areas, delivered in two deployment variants: **Tosca On-Premises (Commander)** and **Tosca Cloud**.

---

## Overview

The Oracle Fusion Prebuilt Library provides predefined automation modules, test data templates, and reusable test assets that reduce the time and effort required to build, execute, and maintain automated tests for Oracle Cloud Fusion. It follows Tosca best practices and is structured to support end-to-end business process testing out of the box.

### What's Included

| Oracle Module            | Test Cases |
|--------------------------|:----------:|
| CRM                      | 39         |
| Financial                | 34         |
| Project Management       | 49         |
| HCM                      | 26         |
| Procurement              | 26         |
| Supply Chain             | 11         |
| Warehouse Management     | 7          |
| Order Management         | 4          |
| Period Open/Close        | 3          |
| Inventory Management     | 2          |
| General Accounting       | 1          |
| Intercompany Accounting  | 1          |
| Reports                  | 1          |
| **Grand Total**          | **204**    |

### What This Pack Does Not Cover

- Customer-specific customizations or third-party integrations
- Performance, security, or load testing
- Functional validation outside the supported Oracle modules listed above

---

## Repository Structure

```
/
├── OnPrem/                        # Tosca Commander (On-Premises) assets
│   ├── Oracle_Tosca_OnPrem_Accelerator_Pack.tsu
│   └── docs/
│       └── Tosca_OnPrem_Oracle_Accelerator_User_Guide.pdf
├── Cloud/                         # Tosca Cloud assets
│   ├── Oracle_Tosca_Cloud_Accelerator_Pack.tsu
│   └── docs/
│       └── Tosca_Cloud_Oracle_Accelerator_User_Guide.pdf
└── README.md
```

> **Note:** Refer to the user guides in each `docs/` folder for detailed setup instructions specific to your deployment.

---

## Prerequisites

### For Tosca On-Premises (Commander)

- Tricentis Tosca Commander **2025.1.1+**
- Access to Oracle Cloud Fusion (Test / UAT environment)
- Tosca user rights for Folder, Module, Test Case creation, and Execution
- Completed Tosca training: Fundamentals, Automation Specialist Level 1 (AS1), and AS2 (Centralized Test Data)

### For Tosca Cloud

- Tricentis Tosca Cloud 
- Access to Oracle Cloud Fusion (Test / UAT environment)
- Tosca Cloud user role: **Admin** or **Contributor**
- Completed Tosca Cloud Fundamentals training

### Oracle Compatibility

| Attribute        | Value        |
|-----------------|--------------|
| Oracle Fusion Type | HRZ       |
| Content Release  | 22CD01       |
| Code Release     | 25C          |

---

## Getting Started

### Tosca On-Premises (Commander)

1. Open **Tosca Commander**.
2. Right-click on the *Project Root* folder and select **Import Subset**.
3. Select `Oracle_Tosca_OnPrem_Accelerator_Pack.tsu`.
4. Confirm module merger mapping and resolve any conflicts.
5. Validate the folder structure after import.
6. Run a sample test case to confirm the setup is working.

> **Tip:** Before importing into an existing repository, create a dedicated component folder first to avoid conflicts with existing assets.

**Configure Test Cases for Execution:**

- Open the Test Configuration Parameter (TCP) object for your environment.
- Update `Username`, `Password`, and environment URL in the TCP.
- If your Oracle environment uses a dedicated login page, replace the default *Login to Oracle* test step with the *Login to Oracle only with login page* variant.
- Click **Update All**, then create an Execution List and run your tests.

---

### Tosca Cloud

1. Open your **Tosca Cloud instance**.
2. In the left-hand pane, navigate to **Build → All Assets**.
3. Click **Import Artifacts** and select `Oracle_Tosca_Cloud_Accelerator_Pack.tsu`.
4. Once imported, configure test cases using the TCPs as described in the Cloud User Guide.

> **Migrating from On-Prem to Cloud:** After configuring test cases in Tosca Commander, use the **Upload to Cloud** option from the Home Ribbon to migrate them to Tosca Cloud.

---

## Creating End-to-End Flows

Individual test cases are designed as reusable building blocks that can be chained together to form complete cross-module business process scenarios.

**Example – CRM Lead to Order:**

1. Create Lead (Marketing / Sales)
2. Qualify Lead → Convert to Opportunity
3. Create Account & Contact
4. Opportunity Management (Pipeline, Forecast)

Combine test cases from different modules to reflect the real-world Oracle business processes relevant to your project.

---

## Maintaining the Oracle Library

**After Oracle UI Updates:**
- Rescan only the impacted modules rather than the full pack.
- Use Tosca's **Self-Healing** feature to handle minor UI changes automatically.
- Disable (do not delete) scanned controls that are no longer needed.

**Re-importing a New Version:**
- Re-import is recommended only when new Oracle versions bring major UI changes or additional functional coverage is needed.
- Before re-importing, clone the existing accelerator folder and name it `V1_Backup`.
- Import the new subset, compare folders, and selectively move new or updated modules.

**Self-Healing (On-Prem):**  
Create a Test Configuration Parameter named `Self-Healing` with value `Weighted` or `Combination` to enable Tosca's self-healing execution mode, which automatically adapts to changed UI controls and reduces test maintenance effort.

---

## Best Practices

**Do:**
- Use this pack as the baseline framework — extend it rather than replace it.
- Keep accelerator assets in a dedicated folder structure within your repository.
- Use Recovery and Cleanup Scenarios to improve execution stability.
- Leverage **Tosca CoPilot** to generate TQL queries in plain language instead of writing them manually.
- Regularly review execution logs to proactively identify and address instability.

**Don't:**
- Modify core accelerator components (Modules, Reusable Test Step Blocks) directly unless necessary.
- Hard-code credentials, URLs, or test data — use TCPs instead.
- Duplicate components when reuse is possible.
- Use static waits, which lead to flaky test executions.
- Bypass the established naming conventions or folder structure.

**Naming Conventions (On-Prem):**
- **Module:** `O_<SubModule> | <Functionality> | <ScreenName>`
- **Module Attribute:** Match the control name as visible on-screen
- **Test Case Folder:** `<Module> → <SubModule> → Test Case Templates or Test Cases`

---

## Troubleshooting

| Issue | Cause | Resolution |
|-------|-------|------------|
| Duplicate or conflicting components after import | Assets imported directly into root or an existing structure | Create a dedicated folder before importing and follow the recommended import steps |
| Missing or broken module references | Incomplete import or repository conflicts | Re-import affected modules and ensure all dependent folders are selected |
| Execution failures after Oracle update | UI changes affecting module attributes | Perform impact analysis, rescan impacted modules, and validate synchronization points |

For detailed troubleshooting steps, Oracle UI synchronization challenges, and logging/diagnostics guidance, refer to the user guides in the `docs/` folder.

---

## Intended Audience

- **Tosca Automation Engineers** designing and executing automated tests
- **QA Leads and Test Managers** overseeing Oracle testing initiatives
- **Functional Testers** transitioning to automation with Tosca
- **Project teams** working on Oracle implementations, upgrades, or regression testing
---

