# Leave Group

To implement a leave Group feature,This button allows the user to initiate the leave action.

<img width="155" alt="Screen Shot 2024-11-13 at 6 58 14 PM" src="https://github.com/user-attachments/assets/695b626a-e827-40b4-a516-a4e0e07d85fc">

A dialog will prompt the user to confirm they really want to leave the group, preventing accidental exits.

<img width="445" alt="Screen Shot 2024-11-13 at 6 58 52 PM" src="https://github.com/user-attachments/assets/60a2599a-9f6d-4241-8443-24e6beb32cf2">

Once the user leaves, show a success message to confirm the action was successful.

<img width="433" alt="Screen Shot 2024-11-13 at 6 59 19 PM" src="https://github.com/user-attachments/assets/6b650a01-1b8c-420f-9f2a-530448b48fe2">

<button class="leave-group-button" onclick="confirmLeaveGroup()">Leave Group</button>

The confirmLeaveGroup function will prompt the user for confirmation before calling leaveGroup.

function confirmLeaveGroup() {
    const confirmAction = confirm("Are you sure you want to leave the group?");
    if (confirmAction) {
        leaveGroup();
    }
}


