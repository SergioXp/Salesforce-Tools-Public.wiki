# User Manual (Summary)

> This is a high-level summary of the full user manual available in the private repository.

## 1. Introduction
Salesforce Permissions Tools is a desktop-grade web application designed to simplify the lifecycle of Salesforce security metadata. It replaces manual XML editing and complex CLI scripts with a visual interface.

## 2. Core Modules

### 🛡️ Security & Auditing
*   **Connected Apps Monitor**: Detects active sessions from external tools (Workbench, Dataloader). Allows "Killing" sessions remotely.
*   **Named Credentials Auditor**: Prevents Sandboxes from connecting to Production endpoints by auditing Named Credentials URLs.
*   **Login Inspector**: Analyzes Login History to find inactive users, frozen accounts, and brute-force attempts.

### 🔄 Metadata Synchronization
*   **Permission Sync**: The flagship feature.
    1.  Select **Source Org** (e.g., Dev) and **Target Org** (e.g., UAT).
    2.  The tool compares Field Level Security (FLS) and Object Permissions.
    3.  Generates a "Delta" package deployable with one click.
    *   *Supports*: Profiles and Permission Sets.

### 🔍 Comparators
*   **Profile Diff**: Visual side-by-side comparison of two profiles to spot regressions.
*   **Sharing Rules Audit**: Detects differences in Sharing criteria between environments.

## 3. Operations
*   **Data Seeder V2**: Clones complex record hierarchies (e.g., Account -> Contacts -> Cases) from Prod to Sandbox for testing.
*   **Apex Doctor**: AI-powered analysis of Apex Exceptions. Paste a stack trace, and it downloads the relevant code to pinpoint the bug.
