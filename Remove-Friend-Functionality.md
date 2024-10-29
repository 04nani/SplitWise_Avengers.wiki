This document explains the functionalities and methods used to implement the **"Remove Friends"** feature, allowing users to view their current friends, remove a selected friend, and dynamically update the UI. The feature uses Appwrite for database operations, enabling seamless friend management.



## 1. Overview of Features

- **List Current Friends**: Users can view a list of their current friends.
- **Remove Friend**: Users can remove a selected friend from their list.
- **Confirmation Prompt**: A prompt confirms if the user wants to proceed with the removal.
- **Dynamic List Update**: The friend list updates dynamically upon removal without requiring a page refresh.
- **Error Handling**: Handles errors that may occur during the removal process, notifying users accordingly.



## 2. Appwrite Client Setup

- **Initialization**: Configures the Appwrite SDK with the project endpoint and project ID.
- **Service Setup**: Sets up `Databases` and `Account` services for handling friend data and retrieving the current user’s details.


## 3. Methods Overview

### 3.1 `fetchFriends` Method
- **Purpose**: Retrieves the list of current friends from the Appwrite database.
- **Operations**:
  - Queries the database for documents where the friendship status is `accepted` and the user is either the sender or receiver.
  - Calls `displayFriendsList` to update the UI with the friend list.
- **Error Handling**: Logs any errors encountered during the retrieval process.

### 3.2 `displayFriendsList` Method
- **Purpose**: Displays the current friend list in the UI.
- **Operations**:
  - Clears any previous friend list entries.
  - Loops through each friend document and creates a list item with a "Remove Friend" button.
  - Sets up the button to trigger the `removeFriend` method when clicked.
- **UI Interaction**: Dynamically updates the DOM to reflect the friend list.

### 3.3 `removeFriend` Method
- **Purpose**: Removes the selected friend from the user’s friend list.
- **Operations**:
  - Sends an update request to change the friendship status to `removed`.
  - Calls `fetchFriends` to refresh the list after successful removal.
- **Confirmation Prompt**: A prompt confirms the user’s intent before executing the removal.
- **Error Handling**: Logs errors if the removal fails and alerts the user.


## 4. User Experience (UX) Enhancements

- **Real-Time Updates**: Reflects changes in the friend list immediately after removal.
- **Confirmation Prompt**: Prevents accidental removal by asking for user confirmation.
- **Error Notifications**: Alerts users if any errors occur during the friend removal process.



## 5. Data Structure

- **Friends Collection**:
  - `userId`: ID of the user who initiated the friendship.
  - `friendId`: ID of the user on the receiving end of the friendship.
  - `status`: Indicates if the relationship is `accepted`, `pending`, or `removed`.
  - `updated_at`: Timestamp of the last status update.


## 6. Error Handling

Each method includes error handling by logging errors to the console and notifying the user if actions (such as friend removal) fail. UI alerts inform the user of the success or failure of friend removal actions, ensuring a smooth and clear experience.