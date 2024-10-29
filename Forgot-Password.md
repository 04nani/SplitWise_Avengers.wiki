The "Forgot Password" form consists of a single input field where users enter their email address. The form includes client-side JavaScript validation to ensure a valid email format.

<img width="327" alt="Screen Shot 2024-10-28 at 7 01 24 PM" src="https://github.com/user-attachments/assets/3c523880-d732-423d-a997-4b5361405d42">

Text field where users enter their registered email.
Triggers the password recovery process.

Use Appwrite’s database services to check if the email exists.

If the email exists, use Appwrite’s account.createRecovery() method to create a password reset token and send a recovery email.

<img width="440" alt="Screen Shot 2024-10-28 at 7 04 31 PM" src="https://github.com/user-attachments/assets/f4a12b3e-81e9-4c17-b65f-36663563430d">

Enable users to reset their passwords securely by generating a reset link through email and requiring strong passwords for the new password.

Render fields for "New Password" and "Confirm Password" with a submit button.

<img width="308" alt="Screen Shot 2024-10-28 at 7 08 04 PM" src="https://github.com/user-attachments/assets/29d6842a-ab64-4bff-848a-39f667aa4b5b">


