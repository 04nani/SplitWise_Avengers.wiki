# Friends List Feature Documentation

This document explains the functionalities and methods involved in implementing the "Friends List" feature. It details how the system retrieves a user's friends and dynamically displays the list with relevant user information. Appwrite is used as the backend service to handle database operations, such as retrieving friend details and displaying their status.

## 1. Overview of Features
- **Display Friends List**: Shows the list of friends for the logged-in user.
- **Friend Status**: Displays the status of each friend (e.g., accepted, pending).
- **Dynamic UI Updates**: The friends list is dynamically updated based on real-time data fetched from the backend.

---

## 2. Appwrite Client Setup
- Initializes the Appwrite SDK using the project’s endpoint and project ID.
- Configures `Databases` and `Account` services to interact with the database and fetch user details.

---

## 3. Methods Overview

### 3.1 `getFriendsData` Method
- **Purpose**: Fetches all friends of the currently logged-in user.
- **Operations**:
  - Queries the database for friend records where the current user is involved.
  - For each friend, queries the users' collection to retrieve detailed user information such as their name and email.
  - Dynamically creates UI elements (`<li>`, `<div>`, etc.) to display friend details, including their profile picture, name, email, and current status.
- **Error Handling**: Logs any errors encountered during the query process and provides fallback error messages in the console.

### 3.2 UI Rendering
- **Purpose**: Dynamically renders the friends list based on the data retrieved from the database.
- **Operations**:
  - Clears any existing elements from the friends list (`<ul>` element) before rendering new ones.
  - Loops through each friend document and creates list items (`<li>`) with their profile picture, name, email, and status.
  - The status of the friend is indicated by a colored badge (green for "accepted", red for other statuses).
  
---

## 4. User Experience (UX) Features
- **Real-Time Rendering**: The friends list is updated in real-time as the data is fetched from the backend.
- **Visual Feedback**: Status badges (green for accepted, red for pending/rejected) provide visual feedback on the current state of the friend relationship.
- **Profile Picture Placeholder**: A default profile picture is displayed if a friend has not uploaded one.

---

## 5. Data Structure
- **Users Collection**: Stores the details of all users.
  - `accountId`: Unique ID associated with the user's account.
  - `name`: The display name of the user.
  - `email`: The user's email address.
  - `status`: The status of the friend request (e.g., `accepted`, `pending`, etc.).
- **Friend Collection**: Stores the friend relationships.
  - `userId`: ID of the user who initiated the friendship.
  - `friendId`: ID of the user who received the friend request.
  - `status`: Indicates whether the friend request is `accepted`, `pending`, or `rejected`.

---

## 6. Error Handling
- Logs any issues with data retrieval or API calls directly to the console.
- Provides fallback handling if user data cannot be retrieved, ensuring that the UI remains functional and displays a default message.
<img width="1368" alt="Screenshot 2024-10-10 at 10 17 28 am" src="https://github.com/user-attachments/assets/3f449d5d-9c39-47a0-8ee4-708dc669232c">
