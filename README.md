# Bitasmbl-Simple-Budget-&-Expenses-Dashboard-ed5f3c-Nodar_Mebunia

## Description
Build a web application that allows users to track their income and expenses, visualize monthly spending patterns with charts, and gain insights into their financial habits. Focus on simplicity, intuitive charts, and interactive summaries.

## Tech Stack
- Objective-C
- MobX
- Chart.js

## Requirements
- Categorize expenses and show monthly totals
- Provide a summary of monthly or yearly budgets
- Allow users to edit or delete previous entries
- Visualize spending patterns using interactive charts
- Allow users to input income and expense entries

## Installation
Follow these steps to set up the project locally.

1. Clone the repository (replace URL if your repo name differs):

   git clone https://github.com/MrBitasmblTester/Bitasmbl-Simple-Budget-&-Expenses-Dashboard-ed5f3c-Nodar_Mebunia.git

2. Objective-C (native app) setup:
   - Open the Xcode project or workspace included in the repository (project file with .xcodeproj or .xcworkspace) using Xcode on macOS.
   - Build the project in Xcode (Product → Build) and resolve any signing or provisioning profiles as required by your development machine.

3. JavaScript frontend (MobX + Chart.js) setup (if the repository contains a web frontend component):
   - Navigate to the web frontend directory if present (for example: ./web or ./frontend). If no directory is present but you need to run a web-based chart demo, create a web directory and initialize a package.json there.

   Example commands (run inside the web frontend directory):

   npm install mobx chart.js

   (If using a bundler/dev server, also run your project's configured install command; the above installs the required libraries by name.)

Notes:
- No additional environment variables are required by the listed stacks by default.
- The repository layout may include both an Objective-C project and a small web bundle for charts; follow the respective steps above based on what exists in the repo.

## Usage
- Native Objective-C app:
  1. Open the Xcode project file included in the repository.
  2. Select a simulator or a connected device and run the app (Product → Run).
  3. Use the app UI to input income and expense entries, edit or delete entries, and view summaries.

- Web frontend (MobX + Chart.js) if present:
  1. In the web frontend directory, run the configured start script (commonly npm start or a bundler command) to launch a local dev server.
  2. The web frontend should read the persisted entries (for example, from an exported JSON file or a shared resource) and render interactive charts using Chart.js, with state managed by MobX.

- General behavior expected from the project (based on requirements):
  - Add income and expense entries with category and date.
  - Edit and delete existing entries; the UI and persisted data should update accordingly.
  - View categorized monthly totals and monthly/yearly budget summaries.
  - Interact with charts to inspect spending patterns.

## Implementation Steps
1. Clone the repository to your machine using the provided owner username and the repository name shown above.
2. Locate and open the Objective-C Xcode project (.xcodeproj or .xcworkspace) at the repository root; build to confirm the native project loads in Xcode.
3. Define an Entry data model in Objective-C with fields such as identifier, amount, date, category, and type (income or expense). Implement serialization to and from JSON for interoperability with any web components.
4. Implement local persistence in Objective-C for entries (NSUserDefaults, file-based JSON, or Core Data) so entries survive app restarts and can be queried by month and category.
5. Build native UI screens in Objective-C:
   - Add Entry screen for creating income/expense records.
   - List view for browsing entries with edit and delete actions.
   - Summary view that computes monthly totals and monthly/yearly budget summaries.
6. Implement edit and delete functionality in the native UI that updates persistent storage and notifies any observers to refresh displayed lists and summaries.
7. Compute categorized monthly totals and budget summaries in Objective-C by aggregating stored entries by category and by month/year; expose these computations through JSON serialization functions for consumption by a charting component if needed.
8. If the project includes a web frontend for charts: initialize a web folder (if not present), install the required JS packages (npm install mobx chart.js), and create a small bundle that:
   - Loads entries JSON exported by the native app or reads a shared data file.
   - Uses MobX to represent application state (entries, filters, selected month/year).
   - Uses Chart.js to render interactive charts (e.g., bar/pie/time series) that reflect category totals and monthly trends.
9. Wire updates so that when entries are added/edited/deleted in Objective-C, the serialized JSON is refreshed; the MobX store should be updated (manually reload or via a lightweight bridge) so Chart.js redraws charts with current data.
10. Add input validations for amounts and dates, and implement unit/manual tests for:
    - Entry creation, editing, deletion flows
    - Aggregation logic for monthly totals and budget summaries
    - Chart update behavior when data changes
11. Iterate on UI/UX for simplicity and interactivity: ensure charts are interactive (hover/tooltips), categories are editable, and summaries are clearly labeled for monthly vs yearly views.

## API Endpoints (Optional)
This project does not require backend API routes by the selected stacks and stated requirements. If you choose to add a backend later, define endpoints to return JSON lists of entries and aggregated summaries for the frontend or other clients.