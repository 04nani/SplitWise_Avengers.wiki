## Introduction

This document provides an overview of the Add Expense page implementation, focusing on the HTML structure, JavaScript functionality, and Appwrite integration. It describes the key components and their purposes.

## HTML Structure

The Add Expense page HTML includes:
- A container with a card layout
- A heading "Add an Expense"
- Form groups for various inputs:
  - Amount
  - Description
  - Category (with autocomplete)
  - Date
  - Paid by (dropdown)
  - Split with (friend selection)
  - Split method (radio buttons)
  - Split inputs (dynamically generated)
- An "Add Expense" button

## JavaScript Implementation

### Appwrite Initialization

**Purpose:** Set up the Appwrite SDK for use in the application.

**Description:** Initializes the Appwrite client with the project's endpoint and project ID. Sets up the Databases and Account modules.

### Fetch Categories

**Purpose:** Retrieve and display expense categories.

**Description:** Fetches categories from Appwrite based on URL parameters (group or individual expense). Sets up category autocomplete functionality.

### Fetch Friends or Group Members

**Purpose:** Retrieve the list of friends or group members for expense splitting.

**Description:** Fetches friends or group members from Appwrite based on URL parameters. Populates the payer dropdown and sets up friend selection functionality.

### Friend Selection

**Purpose:** Allow users to select friends to split the expense with.

**Description:** Implements friend search, selection, and removal functionality. Updates the UI and split calculations accordingly.

### Split Calculation

**Purpose:** Calculate and display expense splits based on the chosen method.

**Description:** Handles different split methods (equal, percentages, shares, exact amounts) and updates the UI with split inputs.

### Form Submission

**Purpose:** Handle the submission of the expense form.

**Description:** Collects form data, validates inputs, and sends the expense data to Appwrite. Creates transactions for each split.

### Error Handling

**Purpose:** Manage and display error messages for various scenarios.

**Description:** Handles errors during API calls, form submission, and user interactions. Displays user-friendly error messages.

## Appwrite Integration Points

- **Category Management:** Uses Appwrite's Database API to fetch and display expense categories.
- **User Management:** Utilizes Appwrite's Account API to get current user information.
- **Friend/Group Management:** Fetches friends or group members using Appwrite's Database API.
- **Expense Creation:** Creates new expense documents in the Appwrite database.
- **Transaction Creation:** Creates transaction documents for each split in the expense.

## Related Documentation

For more detailed information on the Appwrite services used, refer to:
- Appwrite Database API documentation
- Appwrite Account API documentation