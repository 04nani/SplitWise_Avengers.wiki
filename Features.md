# Features

Profile Updation Page 
 
To implement This Feature a Profile Update form is added in which we can change the username of the person and also reset password for the account and also  sign out button is implemented to logout from the site.

<body>
    <div class="container">
        <h1>Edit Profile</h1>
        <div id="alertMessage" class="hidden">Changes saved successfully!</div>
        <form id="profileForm">
            <div class="form-group">
                <label for="username">Username:</label>
                <input type="text" id="username" required disabled>
            </div>
            <div class="form-group">
                <label for="email">Email:</label>
                <input type="email" id="email" required disabled>
            </div>

            <div class="btn-group">
                <button type="button" class="btn btn-primary" id="editButton">Edit Profile</button>
                <button type="button" class="btn btn-secondary" id="resetPasswordButton">Reset Password</button>
                <button type="button" class="btn btn-danger" id="signOutButton">Sign Out</button>
            </div>

            <div class="btn-group hidden" id="editControls">
                <button type="button" class="btn btn-primary" id="saveButton">Save Changes</button>
                <button type="button" class="btn btn-secondary" id="cancelButton">Cancel</button>
            </div>
        </form>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/appwrite@11.0.0"></script>
    <script>
        const { Client, Account, ID, Databases } = Appwrite;

        const client = new Client()
            .setEndpoint('https://cloud.appwrite.io/v1')
            .setProject("66f9c641001dbbd4bb66");

        const account = new Account(client);
        const databases = new Databases(client);

        const alertMessage = document.getElementById('alertMessage');
        const profileForm = document.getElementById('profileForm');
        const usernameInput = document.getElementById('username');
        const emailInput = document.getElementById('email');
        const editButton = document.getElementById('editButton');
        const saveButton = document.getElementById('saveButton');
        const cancelButton = document.getElementById('cancelButton');
        const resetPasswordButton = document.getElementById('resetPasswordButton');
        const signOutButton = document.getElementById('signOutButton');
        const editControls = document.getElementById('editControls');

        const DATABASE_ID = '66f9e43e00253528c7a8';
        const USERS_COLLECTION_ID = '66f9e45d002562334094';

        let currentUser;

        window.onload = async () => {
            try {
                currentUser = await account.get();
                let profile = await databases.listDocuments(DATABASE_ID, USERS_COLLECTION_ID, [
                    Appwrite.Query.equal('accountId', currentUser.$id),
                ]);
                profile = profile.documents[0];
                console.log('Profile:', profile);

                usernameInput.value = profile.name || '';
                emailInput.value = profile.email || '';
            } catch (error) {
                console.error('Failed to load user data:', error);
            }
        };

        editButton.addEventListener('click', function() {
            toggleEditMode(true);
        });

        cancelButton.addEventListener('click', function() {
            toggleEditMode(false);
        });

        saveButton.addEventListener('click', async function() {
            try {
                // Update user data
                await account.updateName(usernameInput.value);

                // Get the user profile document id from the database
                const profile = await databases.listDocuments(DATABASE_ID, USERS_COLLECTION_ID, [
                    Appwrite.Query.equal('accountId', currentUser.$id),
                ]);
                console.log('Profile:', profile.documents[0]);

                // Update the user profile document
                await databases.updateDocument(
                    DATABASE_ID,
                    USERS_COLLECTION_ID,
                    profile.documents[0].$id,
                    {
                        name: usernameInput.value,
                    }
                );

                toggleEditMode(false);
                alertMessage.classList.remove('hidden');
                setTimeout(() => alertMessage.classList.add('hidden'), 3000);
            } catch (error) {
                console.error('Failed to save changes:', error);
                alert("Failed to save changes. Please try again.");
            }
        });

        resetPasswordButton.addEventListener('click', function() {
            window.location.href = 'resetPassword.html';
        });

        signOutButton.addEventListener('click', async function() {
            try {
                await account.deleteSession('current');
                window.location.href = 'login.html';
            } catch (error) {
                console.error('Failed to sign out:', error);
                alert("Failed to sign out. Please try again.");
            }
        });

        function toggleEditMode(isEditing) {
            usernameInput.disabled = !isEditing;
            editButton.classList.toggle('hidden', isEditing);
            editControls.classList.toggle('hidden', !isEditing);
        }
    </script>
</body>
