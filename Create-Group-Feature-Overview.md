
This document outlines the functionalities and methods used to create a group and manage group members. It includes adding group members from a friend list, managing selected members, and submitting the group creation form. The project uses Appwrite to handle database operations, including retrieving friends, creating groups, and adding group members.

## 1. Overview of Features
- **Create Group**: Users can create a new group by providing a group name.
- **Search and Add Friends**: Users can search for friends and add them as members to the group.
- **Manage Group Members**: Selected friends are displayed, and users can remove them from the list before submitting the form.
- **Submit Group Form**: The form is submitted to create the group, and selected members are added to the group.

---

## 2. Appwrite Client Setup
- Initializes the Appwrite SDK using the project’s endpoint and project ID.
- Sets up the `Databases` and `Account` services to interact with the database and manage user authentication.

---

## 3. Methods Overview

### 3.1 `getCurrentUserId` Method
- **Purpose**: Retrieves the currently authenticated user’s ID.
- **Operations**:
  - Calls the Appwrite `account.get()` method to fetch the current user’s details.
  - Returns the user's `$id`.
- **Error Handling**: Logs errors if there is an issue retrieving the user information.

### 3.2 `fetchFriendsList` Method
- **Purpose**: Retrieves the list of friends for the current user.
- **Operations**:
  - Queries the database for friend requests that are accepted, where the current user is the `userId`.
  - Returns a list of friends from the `FRIENDS_COLLECTION_ID`.
- **Error Handling**: Logs any errors encountered during the query process.

### 3.3 `fetchFriendsDetails` Method
- **Purpose**: Retrieves detailed information (e.g., name) for each friend.
- **Operations**:
  - Queries the `USERS_COLLECTION_ID` for details of friends using their `accountId`.
  - Returns the friend details, including name and `accountId`.
- **Error Handling**: Logs any errors encountered while fetching friend details.

### 3.4 `displayFriends` Method
- **Purpose**: Displays the list of friends in the autocomplete dropdown.
- **Operations**:
  - Clears the existing dropdown list.
  - Loops through the friend list and displays friends who are not already selected as group members.
  - Adds click events to each friend item to allow adding them to the selected members list.
- **UI Interaction**: Updates the DOM to display the friend suggestions.

### 3.5 `addMember` Method
- **Purpose**: Adds a friend to the group as a selected member.
- **Operations**:
  - Creates a member "bubble" element with the friend’s name and a remove button.
  - Adds the selected member to the group and appends the member bubble to the `selectedMembers` section.
  - Adds the friend’s `accountId` to the `selectedFriends` set to prevent duplicate entries.
  - Removes the member from the autocomplete list once added.
- **UI Interaction**: Dynamically updates the DOM to show selected members.

### 3.6 `removeMember` Method
- **Purpose**: Removes a member from the selected members list.
- **Operations**:
  - Removes the member bubble from the selected members section.
  - Removes the member's `friendId` from the `selectedFriends` set.
  - Re-displays the available friends in the dropdown.
- **UI Interaction**: Updates the DOM to reflect the removal of the member.

### 3.7 `handleSearchInput` Event Listener
- **Purpose**: Filters the friend list as the user types in the search input field.
- **Operations**:
  - Listens for input changes and filters the friends list based on the search term.
  - Calls `displayFriends` to update the dropdown with filtered results.

### 3.8 `createGroup` Method
- **Purpose**: Creates a new group and adds members to it.
- **Operations**:
  - Retrieves the group name from the input field.
  - Gathers the list of selected members, including the current user as the group creator.
  - Sends a request to the Appwrite database to create a new group with the provided name and creator ID.
  - Iterates over the selected members and adds each to the `GROUP_MEMBERS_COLLECTION_ID` with the group ID and member details.
- **Error Handling**: Logs errors and displays an alert if the group creation fails.
- **Success Handling**: Displays a success message when the group is successfully created.

### 3.9 `init` Method
- **Purpose**: Initializes the page when it loads.
- **Operations**:
  - Retrieves the current user ID by calling `getCurrentUserId`.
  - Fetches the list of friends and their details.
  - Displays the friends list in the autocomplete dropdown.

---

## 4. User Experience (UX) Features
- **Autocomplete Dropdown**: Friends can be searched and displayed in a dropdown for quick selection.
- **Selected Members List**: Selected friends are displayed in a visually distinct section with the ability to remove them before form submission.
- **Form Submission**: Upon group creation, all members are added to the group, including the current user.
- **UI Enhancements**: Includes hover effects, button states, and animations to enhance the user experience.

---

## 5. Data Structure
- **Groups Collection** (`GROUPS_COLLECTION_ID`):
  - `groupName`: Name of the group.
  - `creatorid`: ID of the user who created the group.
  - `created_at`: Timestamp when the group was created.

- **Group Members Collection** (`GROUP_MEMBERS_COLLECTION_ID`):
  - `groupid`: ID of the group.
  - `memberId`: ID of the user who is a member of the group.
  - `joined_at`: Timestamp when the user joined the group.

- **Friends Collection** (`FRIENDS_COLLECTION_ID`):
  - `userId`: ID of the user who sent the friend request.
  - `friendId`: ID of the user who received the friend request.
  - `status`: Status of the friend request (e.g., `accepted`).

---

## 6. Error Handling
- All methods implement error handling by logging errors to the console and displaying alerts to the user when necessary.
- UI-based alerts notify users of successful or failed actions, such as when a group is created or if any errors occur during group creation or member addition.
