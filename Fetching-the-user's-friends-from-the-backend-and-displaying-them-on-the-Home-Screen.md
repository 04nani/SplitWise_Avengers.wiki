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



const getFriendsData = async () => {
  try {
    const response = await databases.listDocuments(
      "66f9e43e00253528c7a8", // Replace with your database ID
      "66fc597e0027848acf57" // Collection ID for 'FriendCollections'
    );

    const user_1 = await account.get();
    console.log(`"user id : ${user_1.$id}"`);

    // Log the retrieved data to the console
    console.log(response.documents);

    var resp = response.documents;

    user_friendslist = [];

    resp.forEach(async (element) => {
      if (userid != element.friendId) {
        if (user_friendslist.indexOf(element.friendId) == -1) {
          user_friendslist.push(element.friendId);
          try {
            const response = await databases.listDocuments(
              "66f9e43e00253528c7a8", // Replace with your database ID
              "66f9e45d002562334094", // Collection ID for the 'users' collection
              [Appwrite.Query.equal("accountId", element.friendId)] // Query by accountId field
            );

            // Loop through the friend list and get each friend's details
            const friends = response.documents;

            console.log(friends);

            // Create <li> element with class
            const liElement = document.createElement("li");
            liElement.className = "py-3 sm:py-4";

            // Create div for flex container
            const flexDiv = document.createElement("div");
            flexDiv.className =
              "flex items-center space-x-3 rtl:space-x-reverse";

            // Create the image container
            const imgDiv = document.createElement("div");
            imgDiv.className = "flex-shrink-0";

            // Create the image element
            const imgElement = document.createElement("img");
            imgElement.className = "w-8 h-8 rounded-full";
            imgElement.src =
              "https://img.freepik.com/premium-vector/man-male-young-person-icon_24877-30218.jpg";
            imgElement.alt = friends[0].name;

            // Append the image to its container
            imgDiv.appendChild(imgElement);

            // Create the flex-1 container for name and email
            const contentDiv = document.createElement("div");
            contentDiv.className = "flex-1 min-w-0";

            // Create <p> for name
            const nameParagraph = document.createElement("p");
            nameParagraph.className =
              "text-sm font-semibold text-gray-900 truncate dark:text-white";
            nameParagraph.textContent = friends[0].name;

            // Create <p> for email
            const emailParagraph = document.createElement("p");
            emailParagraph.className =
              "text-sm text-gray-500 truncate dark:text-gray-400";
            emailParagraph.textContent = friends[0].email;

            // Append name and email to the content container
            contentDiv.appendChild(nameParagraph);
            contentDiv.appendChild(emailParagraph);

            // Create span for the availability status
            const availabilitySpan = document.createElement("span");
            const dotSpan = document.createElement("span");

            if (element.status == "accepted") {
              availabilitySpan.className =
                "inline-flex items-center bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded-full dark:bg-green-900 dark:text-green-300";
              dotSpan.className = "w-2 h-2 me-1 bg-green-500 rounded-full";
            } else {
              availabilitySpan.className =
                "inline-flex items-center bg-red-100 text-red-800 text-xs font-medium px-2.5 py-0.5 rounded-full dark:bg-red-900 dark:text-red-300";
              dotSpan.className = "w-2 h-2 me-1 bg-red-500 rounded-full";
            }

            // Create inner span for the dot

            //w-2 h-2 me-1 bg-red-500 rounded-full

            // Set availability text

            const availabilityText = document.createTextNode(element.status);

            // Append the dot and text to the availability span
            availabilitySpan.appendChild(dotSpan);
            availabilitySpan.appendChild(availabilityText);

            // Append all elements to the flex container
            flexDiv.appendChild(imgDiv);
            flexDiv.appendChild(contentDiv);
            flexDiv.appendChild(availabilitySpan);

            // Append flexDiv to the <li> element
            liElement.appendChild(flexDiv);

            // Append <li> to an existing <ul> or <ol> element
            document.querySelector("ul").appendChild(liElement);
          } catch (error) {
            console.error("Failed to retrieve data:", error);
          }
        } else {
          console.log("GAPS ");
        }

        ///// cuter
      } else {
      }
      console.log(element);

      // 66fc9df006e60a5356bc
    });
  } catch (error) {
    console.error("Failed to retrieve data:", error);
  }
};




<img width="1368" alt="Screenshot 2024-10-10 at 10 17 28 am" src="https://github.com/user-attachments/assets/3f449d5d-9c39-47a0-8ee4-708dc669232c">
