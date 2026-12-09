# Simple Bank System (C# WinForms)

A desktop banking app built with C# and Windows Forms to practise object-oriented programming.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)

## Features

- Create accounts for an owner, each with a unique `Guid` account number
- Deposit and withdraw, with validation messages
- `SavingAccount` inherits from `BankAccount` and overrides behaviour (inheritance and `virtual` methods)
- All accounts shown in a data grid that refreshes after every action

## Files

| File | Role |
|---|---|
| `BankAccount.cs` | Base account: owner, number, balance with a protected setter |
| `SavingAccount.cs` | Savings account subclass |
| `Form1.cs` | UI logic for creating accounts, deposits and withdrawals |
| `Program.cs` | Entry point |

## Run

Open `SimpleBankSystem.csproj` in Visual Studio and press **F5** (Windows).

---

Made by **George Tsertsvadze** · [Portfolio](https://cercva1.github.io) · [LinkedIn](https://www.linkedin.com/in/george-tsertsvadze-9334b8350/)
