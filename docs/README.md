# COBOL Account Management Programs

The COBOL programs in [`src/cobol/`](../src/cobol/) implement a small, menu-driven account manager. The current implementation handles one in-memory balance; it does not identify or store individual students.

## Programs

### [`main.cob`](../src/cobol/main.cob) — `MainProgram`

Displays the account-management menu, reads the user's selection, and dispatches account actions to `Operations`.

Key behavior:

- Option 1 requests the current balance.
- Option 2 requests a credit.
- Option 3 requests a debit.
- Option 4 exits the program.
- Other selections display an invalid-choice message and return to the menu.

### [`operations.cob`](../src/cobol/operations.cob) — `Operations`

Performs the requested account operation and displays its result. It reads the stored balance before changing it and asks the user for an amount for credits and debits.

Key behavior:

- A balance inquiry displays the current balance.
- A credit adds the entered amount and saves the result.
- A debit is applied and saved only when the balance is at least the entered amount; otherwise, it displays an insufficient-funds message.

### [`data.cob`](../src/cobol/data.cob) — `DataProgram`

Provides the balance storage interface used by `Operations`.

Key behavior:

- `READ` copies the stored balance to the caller.
- `WRITE` replaces the stored balance with the caller's value.
- The balance starts at `1000.00` and is held in working storage, so it is in memory only and resets when the program starts again.

## Account rules currently implemented

- There is one shared account balance, initialized to `1000.00`; accounts are not associated with students or other users.
- A debit cannot reduce the balance below zero: it is rejected when the requested amount exceeds the current balance.
- Credits are added to the balance. The program does not define additional credit limits or student-specific restrictions.
- Amounts and the balance use COBOL numeric fields with six integer digits and two implied decimal places (`PIC 9(6)V99`), allowing values up to `999999.99`.
- The program does not persist data between runs.

## Student-account scope

No student-specific business rules are present in these programs. They do not model student IDs, individual student balances, tuition payments, enrollment status, fees, account holds, or student eligibility. Such rules would need to be specified and implemented before this account manager could support student accounts.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations
    participant Data as DataProgram

    loop Until the user exits
        Main->>User: Display menu
        User->>Main: Select an option
        alt View balance
            Main->>Ops: TOTAL
            Ops->>Data: READ balance
            Data-->>Ops: Current balance
            Ops-->>User: Display balance
        else Credit account
            Main->>Ops: CREDIT
            Ops->>User: Request credit amount
            User-->>Ops: Enter amount
            Ops->>Data: READ balance
            Data-->>Ops: Current balance
            Ops->>Ops: Add amount to balance
            Ops->>Data: WRITE updated balance
            Data-->>Ops: Save updated balance
            Ops-->>User: Display confirmation and new balance
        else Debit account
            Main->>Ops: DEBIT
            Ops->>User: Request debit amount
            User-->>Ops: Enter amount
            Ops->>Data: READ balance
            Data-->>Ops: Current balance
            alt Balance is sufficient
                Ops->>Ops: Subtract amount from balance
                Ops->>Data: WRITE updated balance
                Data-->>Ops: Save updated balance
                Ops-->>User: Display confirmation and new balance
            else Insufficient funds
                Ops-->>User: Display insufficient-funds message
            end
        else Exit
            Main-->>User: Display goodbye message
        else Invalid selection
            Main-->>User: Display invalid-choice message
        end
    end
```
