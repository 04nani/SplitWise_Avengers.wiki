# Transaction Management

to implement this function a new field will be created to display the total amount of transactions between friends. This field will be updated dynamically to reflect the net amount.

The amount display field will be styled to ensure it stands out visually, with a color scheme that matches the application’s overall theme.

<img width="1411" alt="Screen Shot 2024-11-13 at 6 52 18 PM" src="https://github.com/user-attachments/assets/e3bc7f92-ba45-48db-a921-9b955ec8950c">

This function will query the database to retrieve transaction data between the current user and their friends.

This function will analyze the fetched transactions and determine the net amount owed or lent by the user.

```
async function calculateBalance(expenses, currentUserId, friendId) {
  let totalBalance = 0;
  expenses.forEach(expense => {
    const isPayee = expense.paidById === currentUserId;

    const splits = (expense.splitMembers || "").split('##').map(split => {
        const [id, amount] = split.split('$$');
        return { id: id, amount: parseFloat(amount) };
    });

    console.log(splits);

    // Update total balance
    const split = splits.find(split => split.id === friendId);
    const splitAmount = split ? split.amount : 0;
    if (isPayee) {
        totalBalance -= splitAmount;
    } else {
        totalBalance += splitAmount;
    }
  });
  return totalBalance;
}
```

This function takes the list of transactions and calculates the net amount based on each transaction’s type and amount.
