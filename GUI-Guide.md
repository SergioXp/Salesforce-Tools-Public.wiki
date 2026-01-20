# GUI Guide (Streamlit Interface)

The interface acts as a wrapper around the powerful Python Core. It is designed to be **Status-Aware** and **Safe**.

## Navigation
The sidebar contains the main navigation grouped by function:
*   🏠 **Home**: Dashboard stats.
*   🔄 **Sync**: Metadata synchronization tools.
*   🔍 **Audit**: Security auditors.
*   ⚙️ **Config**: API Keys and Connection settings.

## Common Components

### Org Selector
Always present at the top of operational views.
*   **Source**: The "Truth" (e.g., Production).
*   **Target**: The destination (e.g., Sandbox).
*   *Note: The tool prevents selecting the same org for both slots.*

### Execution Logs
Every operation displays a **Live Console** at the bottom of the screen.
*   Real-time feedback on what the backend is doing (SOQL queries, deploying...).
*   **Download Log**: You can download the full execution log as a `.txt` file for compliance records.

### Safety Mechanisms
*   **Dry Run**: Most operations default to "Dry Run" mode (Simulation). You must explicitly uncheck it to perform write operations.
*   **Confirmations**: Destructive actions (like Revoking Tokens) require a double-confirmation modal.
