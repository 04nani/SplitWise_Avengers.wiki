**Settle Up Feature Overview**
The "Settle Up" feature is designed to allow users to record payments made to settle shared expenses. It provides a user-friendly interface to input and validate the payment amount and updates the system with the relevant transaction details. Below is a detailed explanation of the tasks involved in implementing this feature.

**User Interface (UI) Design**

The **Settle Up Overlay**:
- This Covers the entire screen when active, ensuring the user's focus is solely on the settlement process.
- This also Features a clean and minimalistic design with clear sections, that includes:
  - A title, **Settle Up**.
  - An input field for entering the settlement amount.
  - Two buttons:
    - **Settle Up** is used to confirm and process the settlement.
    - **Cancel** is used to close the overlay and reset the input field.

** Interaction Flow**
1. The overlay is initially hidden.
2. By clicking on the "Settle" button displays the overlay.
3. The user inputs the amount and either confirms or cancels the action.

Behavior and Functionality

1. Opening the Overlay
The overlay becomes visible when the user clicks the "Settle" button. This ensures a smooth transition from the expense list to the payment input screen.

2. Input Validation
Before processing the settlement, the system ensures:
- The entered amount is not empty.
- The amount is a valid number greater than zero.

If these conditions are not met, the user is prompted with an error message to enter a valid amount.

3. Recording Settlement
Upon confirmation, the settlement is recorded in two collections:
1. **Activities Collection**: Logs a detailed record of the action, including:
   - Description of the payment.
   - User and friend involvement.
   - The amount and time of the transaction.

2. **Expenses Collection**: Records the specifics of the payment, such as:
   - Payer and receiver details.
   - Amount settled.
   - A status of "settled" for the transaction.

 4. Dynamic Expense Updates
After successfully recording the settlement:
- The expense list is updated in real-time to reflect the new balance.
- The overlay closes automatically, resetting the input field for future use.

<img src="https://github.com/user-attachments/assets/2ed36647-6b47-4823-8941-c754463dfa27" alt="Screenshot 2024-11-12 223618" width="400">

 5. Error Handling
If the system encounters any issues during the settlement process:
- An error message is displayed to the user.
- The console logs the error for debugging purposes.



Key Highlights

- **Ease of Use**: The overlay simplifies the process of entering and confirming payments with an intuitive design.
- **Robust Validation**: Prevents invalid inputs to ensure accurate records.
- **Real-Time Feedback**: Updates the expense list dynamically to keep users informed.
- **Error Resilience**: Handles potential issues gracefully with alerts and logs.



This approach ensures a seamless and efficient settlement process, enhancing the overall user experience while maintaining data integrity .
