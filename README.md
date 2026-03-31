Bank Simulator – Windows Forms
Overview

Bank Simulator is a simple banking application built with C# Windows Forms. It allows users to create accounts, login as clients, and perform basic banking operations such as deposits, withdrawals, and transfers. An admin panel provides an overview of all client accounts and highlights account balances based on thresholds.


Features
Client Side
Create Account: Users can register a new account by providing a username, password, and initial deposit.
Login: Users can login with their username and password.
Banking Operations (after successful login):
Deposit: Add funds to the account.
Withdraw: Remove funds from the account, with validation for insufficient funds.
Transfer: Transfer money to another account using the destination account number.
Admin Side
View Accounts: Admin can see all accounts in a DataGridView.
Visual Feedback: Account balances are color-coded:
Red for balances below 100
Yellow for balances between 100 and 1000
Green for balances above 1000
