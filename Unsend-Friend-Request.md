# Unsend Friend Request

To implement an Unsend Friend Request feature, This function will interact with the backend (Appwrite in this case) to remove the friend request from the database.

A button will be added in the user interface next to pending friend requests, allowing the user to unsend a request.

<img width="599" alt="Screen Shot 2024-11-13 at 7 03 22 PM" src="https://github.com/user-attachments/assets/f36779fd-53d4-4c4c-9f0f-4e9d81a1a7e7">

Add an Unsend button next to pending friend requests in the user interface. Each button should call unsendFriendRequest with the specific friend request’s ID.

<div class="friend-request" id="friend-request-12345">
    <span>Friend Request to John Doe</span>
    <button class="unsend-button" onclick="unsendFriendRequest('12345')">Unsend</button>
</div>

This function will delete the friend request document in the database.

`document.getElementById(`friend-request-${friendRequestId}`).remove();`
    `} `
`catch (error) {`
        
`console.error("Error unsending friend request:", error);`
        
`showError("Failed to unsend friend request. Please try again.");`
    `}`
`}`

