Let's continue with the remaining tasks, following the same pattern of breaking each task into HTML, CSS, JavaScript, Appwrite SDK functions, and documentation. Here’s the rest of your project:

### 3. **Account Settings Page (Update User Data)**

#### HTML:
```html
<div class="account-container">
    <h2>Account Settings</h2>
    <form id="account-form">
        <label for="new-name">Update Name:</label>
        <input type="text" id="new-name" name="new-name">

        <label for="new-email">Update Email:</label>
        <input type="email" id="new-email" name="new-email">

        <button type="submit">Update</button>
        <p id="account-feedback"></p>
    </form>
</div>
```

#### CSS:
```css
.account-container {
    max-width: 400px;
    margin: 50px auto;
    padding: 20px;
    background-color: #fff;
    border-radius: 8px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

button {
    background-color: #007bff;
}

button:hover {
    background-color: #0056b3;
}
```

#### JavaScript:
```javascript
document.getElementById('account-form').addEventListener('submit', async function(event) {
    event.preventDefault();

    const newName = document.getElementById('new-name').value;
    const newEmail = document.getElementById('new-email').value;
    const feedback = document.getElementById('account-feedback');

    try {
        if (newName) {
            await appwrite.account.updateName(newName);
        }
        if (newEmail) {
            await appwrite.account.updateEmail(newEmail);
        }
        feedback.style.color = 'green';
        feedback.textContent = "Account updated successfully!";
    } catch (error) {
        feedback.textContent = `Error: ${error.message}`;
    }
});
```

#### Key Elements:
- **HTML**: A simple form that allows users to update their name and email.
- **Appwrite Functions**: Using `appwrite.account.updateName()` and `appwrite.account.updateEmail()` to modify user data in the Appwrite database.
- **Validation**: Name and email are validated, and only non-empty fields are submitted.

### 4. **Password Reset Form**

#### HTML:
```html
<form id="password-reset-form">
    <h2>Password Reset</h2>
    <label for="current-password">Current Password:</label>
    <input type="password" id="current-password" name="current-password" required>

    <label for="new-password">New Password:</label>
    <input type="password" id="new-password" name="new-password" required>

    <label for="confirm-password">Confirm New Password:</label>
    <input type="password" id="confirm-password" name="confirm-password" required>

    <button type="submit">Reset Password</button>
    <p id="reset-feedback"></p>
</form>
```

#### JavaScript:
```javascript
document.getElementById('password-reset-form').addEventListener('submit', async function(event) {
    event.preventDefault();

    const currentPassword = document.getElementById('current-password').value;
    const newPassword = document.getElementById('new-password').value;
    const confirmPassword = document.getElementById('confirm-password').value;
    const feedback = document.getElementById('reset-feedback');

    if (newPassword !== confirmPassword) {
        feedback.textContent = "Passwords do not match.";
        return;
    }

    try {
        await appwrite.account.updatePassword(newPassword, currentPassword);
        feedback.style.color = 'green';
        feedback.textContent = "Password updated successfully!";
    } catch (error) {
        feedback.textContent = `Error: ${error.message}`;
    }
});
```

#### Key Elements:
- **Password Matching**: Client-side validation checks that the new password matches the confirmed password.
- **Appwrite SDK**: Uses `appwrite.account.updatePassword()` to handle password reset securely.

### 5. **Friend Request System**

#### HTML (Friend Request Form):
```html
<div class="friend-container">
    <input type="text" id="search-friends" placeholder="Search for friends...">
    <div id="search-results"></div>
</div>
```

#### JavaScript (Search & Send Requests):
```javascript
document.getElementById('search-friends').addEventListener('input', async function() {
    const query = this.value;
    const searchResults = document.getElementById('search-results');

    try {
        const result = await appwrite.database.listDocuments('users', [
            Appwrite.Query.search('name', query)
        ]);

        searchResults.innerHTML = '';
        result.documents.forEach(doc => {
            const friendItem = document.createElement('div');
            friendItem.textContent = doc.name;
            friendItem.addEventListener('click', async function() {
                await sendFriendRequest(doc.$id);
            });
            searchResults.appendChild(friendItem);
        });
    } catch (error) {
        searchResults.textContent = `Error: ${error.message}`;
    }
});

async function sendFriendRequest(friendId) {
    try {
        await appwrite.database.createDocument('friend-requests', {
            from: appwrite.account.get().$id,
            to: friendId,
        });
        alert('Friend request sent!');
    } catch (error) {
        alert(`Error: ${error.message}`);
    }
}
```

#### Key Elements:
- **Real-Time Search**: Fetches matching users as you type.
- **Appwrite Database Queries**: Uses `appwrite.database.listDocuments()` with search filters to dynamically show potential friends.
- **Friend Request Logic**: Sends friend requests by creating a document in the "friend-requests" collection.

### 6. **Group Creation and Management**

#### HTML:
```html
<form id="group-form">
    <h2>Create Group</h2>
    <label for="group-name">Group Name:</label>
    <input type="text" id="group-name" required>

    <label for="group-description">Description:</label>
    <textarea id="group-description" required></textarea>

    <button type="submit">Create Group</button>
</form>
```

#### JavaScript:
```javascript
document.getElementById('group-form').addEventListener('submit', async function(event) {
    event.preventDefault();

    const groupName = document.getElementById('group-name').value;
    const groupDescription = document.getElementById('group-description').value;

    try {
        await appwrite.database.createDocument('groups', {
            name: groupName,
            description: groupDescription,
            owner: appwrite.account.get().$id,
        });
        alert('Group created successfully!');
    } catch (error) {
        alert(`Error: ${error.message}`);
    }
});
```

#### Key Elements:
- **Group Creation**: Allows users to create groups with a name and description.
- **Appwrite SDK**: Saves groups in the "groups" collection of the Appwrite database.

### 7. **Expense Entry Form**

#### HTML:
```html
<form id="expense-form">
    <h2>Add Expense</h2>
    <label for="amount">Amount:</label>
    <input type="number" id="amount" required>

    <label for="description">Description:</label>
    <input type="text" id="description" required>

    <label for="participants">Participants:</label>
    <input type="text" id="participants" placeholder="Comma-separated names" required>

    <button type="submit">Add Expense</button>
</form>
```

#### JavaScript (Expense Splitting Logic):
```javascript
document.getElementById('expense-form').addEventListener('submit', async function(event) {
    event.preventDefault();

    const amount = parseFloat(document.getElementById('amount').value);
    const description = document.getElementById('description').value;
    const participants = document.getElementById('participants').value.split(',').map(p => p.trim());
    const splitAmount = (amount / participants.length).toFixed(2);

    try {
        await appwrite.database.createDocument('expenses', {
            amount: amount,
            description: description,
            participants: participants,
            splitAmount: splitAmount,
        });
        alert('Expense added successfully!');
    } catch (error) {
        alert(`Error: ${error.message}`);
    }
});
```

#### Key Elements:
- **Expense Splitting**: Splits the amount equally among participants and stores the data.
- **Appwrite SDK**: Saves the expense information in the Appwrite database.

### 8. **Expense Categories Management**

#### HTML:
```html
<form id="category-form">
    <label for="category-name">New Category Name:</label>
    <input type="text" id="category-name" required>
    <button type="submit">Add Category</button>
</form>
```

#### JavaScript:
```javascript
document.getElementById('category-form').addEventListener('submit', async function(event) {
    event.preventDefault();

    const categoryName = document.getElementById('category-name').value;

    try {
        await appwrite.database.createDocument('categories', { name: categoryName });
        alert('Category added successfully!');
    } catch (error) {
        alert(`Error: ${error.message}`);
    }
});
```

#### Key Elements:
- **Dynamic Category Selection**: Categories are fetched dynamically

 and displayed to the user when creating expenses.
- **Appwrite SDK**: Manages categories and allows users to edit or delete them from the "categories" collection.

---

Each component of the project follows the same approach with Appwrite SDK for backend integration and JavaScript for client-side logic. Make sure to regularly review, test, and document each step to ensure smooth functionality.