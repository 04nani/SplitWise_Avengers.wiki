# Groups List Feature Documentation

This document explains the functionalities and methods involved in implementing the "Groups List" feature. It details how the system retrieves the user's groups and dynamically displays the list with relevant group information. Appwrite is used as the backend service to handle database operations, such as retrieving group details and displaying their status.

## 1. Overview of Features
- **Display Groups List**: Shows the list of groups for the logged-in user.
- **Dynamic UI Updates**: The group list is dynamically updated based on real-time data fetched from the backend.

---

## 2. Appwrite Client Setup
- Initializes the Appwrite SDK using the project’s endpoint and project ID.
- Configures `Databases` services to interact with the database and fetch group details for the user.

---

## 3. Methods Overview

### 3.1 `getGroups` Method
- **Purpose**: Fetches all groups that the currently logged-in user is a member of.
- **Operations**:
  - Queries the database for group records where the current user is a member.
  - For each group, queries the `users` collection to retrieve detailed group information such as the group name.
  - Dynamically creates UI elements (`<li>`, `<div>`, etc.) to display group details, including group name, status, and availability.
- **Error Handling**: Logs any errors encountered during the query process and provides fallback error messages in the console.

---

### 3.2 UI Rendering
- **Purpose**: Dynamically renders the group list based on the data retrieved from the database.
- **Operations**:
  - Clears any existing elements from the group list (`<ul>` element) before rendering new ones.
  - Loops through each group document and creates list items (`<li>`) with their name.

---

## 4. User Experience (UX) Features
- **Real-Time Rendering**: The group list is updated in real-time as the data is fetched from the backend.

---

## 5. Data Structure
- **Users Collection**: Stores the details of all users.
  - `groupid`: Unique ID associated with the group.
  - `groupName`: The name of the group.
- **Friend Collection**: Stores the friend relationships.
  - `userId`: ID of the user who is part of the group.
  - `groupid`: ID of the group the user belongs to.

---

## 6. Error Handling
- Logs any issues with data retrieval or API calls directly to the console.
- Provides fallback handling if group data cannot be retrieved, ensuring that the UI remains functional and displays a default message.






const getGroups = async () => {
  try {
    const response = await databases.listDocuments(
      "66f9e43e00253528c7a8", // Replace with your database ID
      "66ffef8e000e9a26e8bf", // Collection ID for 'FriendCollections'
      // Appwrite.Query.equal('$id', element.groupid),      // Filter by document ID
      [Appwrite.Query.equal("memberId", userid)]
    );

    // Log the retrieved data to the console
    console.log(response.documents);

    var resp = response.documents;

    resp.forEach(async (element) => {
      // console.log(element.groupid);

      // 66fc9df006e60a5356bc

      try {
        const response = await databases.listDocuments(
          "66f9e43e00253528c7a8", // Replace with your database ID
          "66ffed4e001b7299c97c", // Collection ID for the 'users' collection

          [Appwrite.Query.equal("$id", element.groupid)]
        );

        // Loop through the friend list and get each friend's details
        const friends = response.documents;

        // console.log(friends);

        // console.log()

        // Create <li> element with class
        const liElement = document.createElement("li");
        liElement.className = "py-3 sm:py-4";

        // Create div for flex container
        const flexDiv = document.createElement("div");
        flexDiv.className = "flex items-center space-x-3 rtl:space-x-reverse";

        // Create the image container
        const imgDiv = document.createElement("div");
        imgDiv.className = "flex-shrink-0";

        // Create the image element
        const imgElement = document.createElement("img");
        imgElement.className = "w-8 h-8 rounded-full";
        imgElement.src =
          "https://img.freepik.com/premium-vector/man-male-young-person-icon_24877-30218.jpg";
        imgElement.alt = friends[0]["groupName"];

        // Append the image to its container
        // imgDiv.appendChild(imgElement);

        // Create the flex-1 container for name and email
        const contentDiv = document.createElement("div");
        contentDiv.className = "flex-1 min-w-0";

        // Create <p> for name
        const nameParagraph = document.createElement("p");
        nameParagraph.className =
          "text-sm font-semibold text-gray-900 truncate dark:text-white";
        nameParagraph.textContent = friends[0]["groupName"];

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

        // if(element.status=="accepted"){
        // availabilitySpan.className = 'inline-flex items-center bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded-full dark:bg-green-900 dark:text-green-300';
        // dotSpan.className = 'w-2 h-2 me-1 bg-green-500 rounded-full';

        // }
        // else{
        // availabilitySpan.className = 'inline-flex items-center bg-red-100 text-red-800 text-xs font-medium px-2.5 py-0.5 rounded-full dark:bg-red-900 dark:text-red-300';
        // dotSpan.className = 'w-2 h-2 me-1 bg-red-500 rounded-full';
        // }

        // Create inner span for the dot

        //w-2 h-2 me-1 bg-red-500 rounded-full

        // Set availability text

        const availabilityText = document.createTextNode(element.status);

        // Append the dot and text to the availability span
        availabilitySpan.appendChild(dotSpan);
        // availabilitySpan.appendChild(availabilityText);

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
    });
  } catch (error) {
    console.error("Failed to retrieve data:", error);
  }
};


<img width="1348" alt="Screenshot 2024-10-10 at 10 17 41 am" src="https://github.com/user-attachments/assets/e8e6ba00-23ab-4e26-a727-1a02ed360156">

