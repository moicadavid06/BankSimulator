Bank Simulator – Windows Forms
Overview

Bank Simulator is a simple banking application built with C# Windows Forms. It allows users to create accounts, login as clients, and perform basic banking operations such as deposits, withdrawals, and transfers. An admin panel provides an overview of all client accounts and highlights account balances based on thresholds.


**Features**:

The Bank Simulator provides an easy-to-use interface for both clients and administrators. Clients can create an account by entering a username, password, and initial deposit, and then log in to perform essential banking operations such as depositing funds, withdrawing money with balance checks, and transferring money to other accounts using their account numbers. Administrators can view all client accounts in a DataGridView, including account numbers, usernames, and balances, with visual cues that highlight account status: red for balances below 100, yellow for balances between 100 and 1000, and green for balances above 1000, allowing quick and clear monitoring of all accounts.


**Technologies Used**:
C#
.NET Framework / Windows Forms
Visual Studio



**Usage**:
Open the project in Visual Studio.

Run the application. The main dashboard (Form1) will appear.

Create a new account by clicking “Create Account”. Fill in username, password, and initial deposit.

Login as a client by clicking “Login”. Enter your username and password.

Perform banking operations: deposit, withdraw, or transfer funds to another account.

Admin view: Click “View Accounts” to see all accounts and their balances.


**Project Structure**:

Form1.cs – Main dashboard containing buttons for creating accounts, client login, and admin view.

FormCreareCont.cs – Form for creating new client accounts.

FormClient.cs – Client interface for login and banking operations.

FormClient.Designer.cs & FormCreareCont.Designer.cs – UI layout code for the corresponding forms.

Banca class – Handles account storage, login, and transfer logic.

Cont class – Represents a client account, storing username, password, balance, and transaction history.

Tranzactie class – Represents individual transactions (deposit, withdrawal, transfer).
