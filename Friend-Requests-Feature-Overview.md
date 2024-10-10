

This document explains the functionalities and methods involved in implementing the "Friend Requests" feature. It includes searching for friends, sending friend requests, and managing pending friend requests. The project uses Appwrite as the backend service to handle database operations, such as retrieving user details and updating request statuses.

## 1. Overview of Features
- **Friend Search**: Users can search for friends using a search input, displaying potential friends based on their names.
- **Send Friend Request**: Users can send a friend request to selected users.
- **Pending Friend Requests**: Displays the list of pending friend requests sent by other users.
- **Accept/Reject Friend Requests**: Users can accept or reject incoming friend requests.
- **Prevent Duplicate Requests**: Ensures that friend requests to the same user cannot be sent multiple times.

---

## 2. Appwrite Client Setup
- Initializes the Appwrite SDK using the project’s endpoint and project ID.
- Sets up the `Databases` and `Account` services to interact with the database and fetch user information.

---

## 3. Methods Overview

### 3.1 `fetchFriendRequests` Method
- **Purpose**: Fetches all friend requests that are sent to the currently logged-in user.
- **Operations**:
  - Queries the database for records where the `friendId` is equal to the current user’s ID and the request status is `pending`.
  - Calls `displayFriendRequests` to populate the UI with the list of requests.
- **Error Handling**: Logs any errors encountered during the query process.

### 3.2 `getUserInfo` Method
- **Purpose**: Retrieves user information based on the user ID.
- **Operations**:
  - Searches the database for the user document corresponding to the given `userId`.
  - Returns the user’s name (or a default value if not found).
- **Error Handling**: Returns a fallback value of "Unknown User" if the request fails.

### 3.3 `displayFriendRequests` Method
- **Purpose**: Displays the list of pending friend requests.
- **Operations**:
  - Clears the previous list of requests.
  - Loops through each friend request document and creates a list item for each request.
  - Includes "Accept" and "Reject" buttons for each request, which trigger the `updateFriendRequestStatus` method.
- **UI Interaction**: Dynamically updates the DOM to show friend requests.

### 3.4 `updateFriendRequestStatus` Method
- **Purpose**: Updates the status of a friend request (either `accepted` or `rejected`).
- **Operations**:
  - Sends an update request to the database to change the status of the friend request.
  - Refreshes the list of friend requests by calling `fetchFriendRequests`.
- **Error Handling**: Displays an error message if the status update fails.

### 3.5 `searchFriends` Method
- **Purpose**: Searches for potential friends by their name when the user types into the search field.
- **Operations**:
  - Queries the database for users whose names match the search input.
  - Calls `displaySearchResults` to display the results of the search.
- **Event Listener**: This method is triggered by the `input` event on the search field.

### 3.6 `fetchExistingRequests` Method
- **Purpose**: Fetches a list of existing friend requests sent by the current user.
- **Operations**:
  - Queries the database for all friend requests where the current user is the sender and the status is `pending`.
  - Returns the list of friend IDs for which requests are already sent.
- **Error Handling**: Logs an error message if the request fails.

### 3.7 `displaySearchResults` Method
- **Purpose**: Displays the list of potential friends matching the search query.
- **Operations**:
  - Clears the existing search results.
  - Filters out the current user from the list of results to prevent sending requests to oneself.
  - For each result, displays the user’s name and a "Send Friend Request" button.
  - Disables the button if a request to the user is already pending.
- **Button Interaction**: The button triggers the `sendFriendRequest` method when clicked.

### 3.8 `sendFriendRequest` Method
- **Purpose**: Sends a new friend request to the selected user.
- **Operations**:
  - Creates a new document in the friend requests collection with the request details.
  - Updates the button state to indicate that the request has been sent (disabling it and changing its label).
- **Error Handling**: Logs an error message if the request fails to send.

### 3.9 `window.onload` Event Handler
- **Purpose**: Initializes the page when it loads.
- **Operations**:
  - Retrieves the current user’s details from Appwrite.
  - Calls `fetchFriendRequests` to load any pending friend requests.
  - Redirects to the login page if the user is not authenticated.

---

## 4. User Experience (UX) Features
- **UI/UX Enhancements**: 
  - Use of animations (`fadeIn`) to create a smooth loading effect for the containers.
  - Button interactions include hover, click, and disabled states to improve user experience.
- **Real-Time Updates**: After sending a request or updating its status, the UI dynamically reflects the changes.

---

## 5. Data Structure
- **Friend Requests Collection**:
  - `userId`: ID of the user who sent the request.
  - `friendId`: ID of the user receiving the request.
  - `status`: Indicates whether the request is `pending`, `accepted`, or `rejected`.
  - `created_at`: Timestamp when the request was created.
  - `updated_at`: Timestamp when the request status was last updated.

---

## 6. Error Handling
- All methods implement basic error handling by logging errors to the console and providing fallback options (e.g., showing default values or alerting the user in case of authentication issues).
- UI-based alerts are used to notify users of successful or failed actions, such as when a friend request is sent or updated.
