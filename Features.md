# Features

Profile Updation Page 
 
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

This Code is used is to make a form for username and password update and the valdations for the following forms.
