# Group Chat

To implement this feature A message input field and a display area for messages were added to the interface.

Custom styles were applied to enhance readability and ensure the chat interface aligns with the project's visual theme.

<img width="797" alt="Screen Shot 2024-11-13 at 6 20 16 PM" src="https://github.com/user-attachments/assets/ef490ba7-b48e-49ed-a449-e6b2e8feca26">

The chat interface follows a simple, structured layout, with clear sections for the header, messages, and input.

<img width="797" alt="Screen Shot 2024-11-13 at 6 21 08 PM" src="https://github.com/user-attachments/assets/f6de9165-c3b1-4d24-a68b-0066762b7047">

A new collection in Appwrite stores all chat messages for group conversations.

```
function subscribeToMessages() {
    if (unsubscribe) {
        unsubscribe();
    }

    unsubscribe = client.subscribe(
        `databases.${DATABASE_ID}.collections.${GROUP_MESSAGES_COLLECTION_ID}.documents`,
        response => {
            const message = response.payload;

            if (message.groupId === groupId) {
                if (response.events.includes('databases.*.collections.*.documents.*.create')) {
                    if (!document.getElementById(`message-${message.$id}`)) {
                        displayMessages([message], false);
                    }
                }
            }
        }
    );
}
```

The subscribeToMessages function enables real-time message updates in the chat interface by leveraging Appwrite’s subscription feature.