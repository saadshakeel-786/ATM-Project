# National Bank — Console ATM Simulation (C++)

A menu-driven C++ console application simulating core ATM banking operations for **National Bank**, built with a structured ASCII interface and persistent file storage.

## Features

* **4-Digit PIN Authentication:** Secures account access at startup and denies entry (`Access Denied! Incorrect PIN.`) on invalid attempts.
* **Persistent PIN Management:** Allows users to update their 4-digit PIN after verifying their current PIN and confirming the new one—retaining the updated PIN across program restarts.
* **Balance Enquiry:** Displays the user's current account balance in real time.
* **Cash Deposit:** Accepts deposit amounts and updates the account balance with instant confirmation.
* **Cash Withdrawal:** Processes withdrawal requests and confirms cash dispensing.
* **Fund Transfer:** Supports account-to-account money transfers with double-entry account number confirmation to prevent input errors.
* **Transaction History:** Records and displays deposit and withdrawal activity logs.

## ATM Menu Overview


1. Balance Enquiry
2. Deposit Money
3. Withdraw Money
4. Transaction History
5. Change PIN
6. Transfer Money
7. Exit
