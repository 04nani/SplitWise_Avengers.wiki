A detailed list of individual expense entries that dynamically displays expenses with details such as amount, description, date, and associated group or friend.

        async function fetchActivities() {
            try {

                const response = await databases.listDocuments(
                    DATABASE_ID, 
                    ACTIVITIES_COLLECTION_ID,
                    [
                        Appwrite.Query.or([
                            Appwrite.Query.equal('paidById', currentUserId),
                            Appwrite.Query.contains('splitMembers', currentUserId)
                        ]),
                        Appwrite.Query.orderDesc('$createdAt')
                    ]
                );

Expense entries are displayed in individual "cards." These cards have distinct border colors to differentiate between expenses associated with groups and those associated with individual friends. Each card contains a concise summary of the expense, including description, date, amount, and person or group name.

<img width="838" alt="Screen Shot 2024-10-28 at 6 12 30 PM" src="https://github.com/user-attachments/assets/50bb0e18-2a50-4804-9e87-a80bdf1c6311">

This approach ensures an efficient and user-friendly experience for tracking expenses, with dynamic and real-time updates.








