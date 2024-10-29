The chat interface functionality, styling, and backend integration, along with suggestions for enhancement. This chat application is designed for real-time communication using Appwrite and provides a smooth, user-friendly interface.

<img width="608" alt="Screen Shot 2024-10-28 at 7 31 55 PM" src="https://github.com/user-attachments/assets/ac9c6ef7-acb2-4ed1-bfcb-1ae472e3bcf9">

 async function fetchFriendDetails(friendId) {
    const response = await databases.listDocuments('database-id', 'users-collection-id', [
        Appwrite.Query.equal('accountId', friendId)
    ]);
    const friend = response.documents[0];
    document.getElementById('userName').textContent = friend.name;
    document.getElementById('friendAvatar').textContent = friend.name.charAt(0);
}

 async function sendMessage() {
    const messageInput = document.getElementById('messageInput');
    const content = messageInput.value.trim();
    if (!content) return;
        await databases.createDocument('database-id', 'messages-collection-id', Appwrite.ID.unique(), {
        content,
        senderId: currentUserId,
        receiverId: friendId
    });
    messageInput.value = '';
}

 function displayMessage(message) {
    const messageWrapper = document.createElement('div');
    messageWrapper.className = `message-wrapper ${message.senderId === currentUserId ? 'message-sent' : 'message-received'}`;
    messageWrapper.innerHTML = `
        <div class="message">${message.content}</div>
        <div class="timestamp">${new Date(message.$createdAt).toLocaleTimeString()}</div>
    `;
    document.getElementById('messagesContainer').appendChild(messageWrapper);
}

This chat interface provides users with a reliable and visually appealing chat experience, leveraging the Appwrite SDK to handle real-time messaging, error handling, and message history efficiently.