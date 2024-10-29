This document covers the **"Remove People from the Group"** feature, which allows users to view the current group members, remove a selected member, and dynamically update the member list. Appwrite handles backend database operations to manage group membership.


## 1. Overview of Features

- **List Current Members**: Displays the list of current group members.
- **Remove Member**: Allows users to remove selected group members.
- **Confirmation Prompt**: Asks the user for confirmation before removing a member.
- **Dynamic List Update**: Updates the member list dynamically without needing a page refresh.
- **Restrict Last Member Removal**: Ensures at least one member remains in the group, preventing the last member’s removal.
- **Error Handling**: Manages errors that may occur during the removal process, providing feedback if issues arise.



## 2. Appwrite Client Setup

- **Initialization**: Sets up the Appwrite SDK with the project’s endpoint and project ID.
- **Service Setup**: Configures `Databases` and `Account` services for group member data handling.



## 3. Methods Overview

### 3.1 `loadGroupMembers` Method
- **Purpose**: Fetches and displays the list of current group members.
- **Operations**:
  - Queries the database for members where the `groupid` matches the current group.
  - Calls `displayGroupMembers` to update the UI with the list of members.
- **Error Handling**: Logs any errors encountered during the retrieval process.

### 3.2 `displayGroupMembers` Method
- **Purpose**: Renders the group members in the UI.
- **Operations**:
  - Clears any previously loaded members.
  - Loops through each member document and displays them with a "Remove" button if allowed.
  - Sets up the button to trigger `removeMember` when clicked.
- **Restrict Last Member Removal**: Ensures at least one member remains by disabling the button for the last member.
- **UI Interaction**: Updates the UI dynamically.

### 3.3 `removeMember` Method
- **Purpose**: Removes the selected member from the group.
- **Operations**:
  - Sends a delete request for the selected member’s document in the `Group Members` collection.
  - Calls `loadGroupMembers` to refresh the member list.
- **Confirmation Prompt**: Confirms the user’s intent to proceed with the removal.
- **Error Handling**: Logs errors and alerts the user if the removal fails.



## 4. User Experience (UX) Enhancements

- **Real-Time Updates**: Reflects changes in the group member list immediately after a member is removed.
- **Last Member Restriction**: Prevents removal of the last member, maintaining group integrity.
- **Error Notifications**: Notifies users if errors occur during the member removal process.



## 5. Data Structure

- **Group Members Collection**:
  - `groupid`: ID of the group to which the user belongs.
  - `memberId`: ID of the user in the group.
  - `joined_at`: Timestamp of when the user joined the group.



## 6. Error Handling

Each method implements error handling by logging issues and notifying users of action failures. UI alerts provide immediate feedback when a member is removed, ensuring smooth user experience.