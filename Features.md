# Features

## Profile Updation Page 
 
To implement This Feature a Profile Update form is added in which we can change the username of the person and also reset password for the account and also  sign out button is implemented to logout from the site.

         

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

        }

![image](https://github.com/user-attachments/assets/dd38711c-4d84-491d-976f-4e3ad50087f4)

![image](https://github.com/user-attachments/assets/6ffc6582-3e2d-423e-bf70-20e8090c2f3e)

![image](https://github.com/user-attachments/assets/afe3a2f4-0cbd-4947-b983-c816df2da60e)



This Code is used is to make a form for username and password update and the valdations for the following forms.


## Expense Form 

To implement this Feature a expense form is made using Html and to style it CSS. In this expense form we can add the amount, category, description, Date, Paid by whom, Split with and split method.

 <form id="categoryForm">
            <input type="text" id="categoryInput" placeholder="Enter category name" required>
            <button type="submit">Add Category</button>
        </form>
        <ul id="categoryList"></ul>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/appwrite@11.0.0"></script>
    <script>
        // Appwrite configuration
        const client = new Appwrite.Client();
        client
            .setEndpoint('https://cloud.appwrite.io/v1')
            .setProject('66f9c641001dbbd4bb66');

        const databases = new Appwrite.Databases(client);
        const account = new Appwrite.Account(client);

        const DATABASE_ID = "66f9e43e00253528c7a8";
        const FRIENDS_COLLECTION_ID = "66fc597e0027848acf57";
        const USERS_COLLECTION_ID = "66f9e45d002562334094";
        const ACTIVITIES_COLLECTION_ID = "6702c39100338b173d15";
        const GROUP_MEMBERS_COLLECTION_ID = "66ffef8e000e9a26e8bf";
        const TRANSACTION_COLLECTION_ID = "6702d327003c89118e37";
        const CATEGORY_COLLECTION_ID = "66fc56ec0001a77931b0";

        let currentUserId;
        let groupId;

        async function init() {
            try {
                const user = await account.get();
                currentUserId = user.$id;
                
                // Get groupId from URL parameters
                const urlParams = new URLSearchParams(window.location.search);
                groupId = urlParams.get('groupId');

                await getCategories();
            } catch (error) {
                console.error("Error initializing:", error);
                alert("Failed to initialize. Please make sure you're logged in.");
            }
        }

        async function getCategories() {
            try {
                const categories = await databases.listDocuments(DATABASE_ID, CATEGORY_COLLECTION_ID, [
                    Appwrite.Query.equal('creatorId', currentUserId),
                ]);
                
                displayCategories(categories.documents);
            } catch (error) {
                console.error("Error fetching categories:", error);
                alert("Failed to fetch categories. Please try again.");
            }
        }

        function displayCategories(categories) {
            const categoryList = document.getElementById('categoryList');
            categoryList.innerHTML = '';
            categories.forEach(category => {
                const li = document.createElement('li');
                li.textContent = category.categoryName;
                categoryList.appendChild(li);
            });
        }

This Feature defines on how to add, which category and which date the the money is added.
