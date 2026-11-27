============================================================
  STREAMGUARD – Real-Time Financial Fraud Detection using Java
  Chennai Institute of Technology | Dept. of CSBS
  Project Review – 0
============================================================

TEAM MEMBERS:
  Batch Member 1 : MADHAN T       (Reg No: 210425149028)
  Batch Member 2 : AVINASH N T    (Reg No: 210425149006)

------------------------------------------------------------
PROJECT STRUCTURE
------------------------------------------------------------

StreamGuard/
│
├── README.txt
│
└── com/streamguard/
    ├── model/
    │   ├── Transaction.java          → Transaction data model
    │   ├── BankAccount.java          → Abstract base account class
    │   ├── SavingsAccount.java       → Savings account (inherits BankAccount)
    │   └── CurrentAccount.java       → Current account with overdraft (inherits BankAccount)
    │
    ├── rules/
    │   ├── FraudRule.java            → Abstract fraud rule base class
    │   ├── AmountRule.java           → Flags amount > Rs.50,000
    │   ├── LocationRule.java         → Flags location mismatch
    │   ├── TimeRule.java             → Flags transactions 11 PM – 5 AM
    │   └── BalanceRule.java          → Flags insufficient balance
    │
    ├── service/
    │   ├── FraudChecker.java         → Runs all fraud rules
    │   ├── TransactionService.java   → Orchestrates transaction flow
    │   └── FileManager.java          → Reads/writes TransactionHistory.txt
    │
    ├── manager/
    │   └── AccountManager.java       → Manages accounts via HashMap
    │
    └── main/
        └── Main.java                 → Entry point, console menu

TransactionHistory.txt              → Auto-created on first transaction

------------------------------------------------------------
HOW TO RUN
------------------------------------------------------------

Using IntelliJ IDEA:
  1. Open IntelliJ → File → Open → Select the StreamGuard folder
  2. Mark 'StreamGuard' as the Sources Root
  3. Run com.streamguard.main.Main

Using Command Line:
  1. Navigate to the StreamGuard folder
  2. Compile:
       javac -d out com/streamguard/model/*.java \
                    com/streamguard/rules/*.java  \
                    com/streamguard/service/*.java \
                    com/streamguard/manager/*.java \
                    com/streamguard/main/*.java
  3. Run:
       java -cp out com.streamguard.main.Main

------------------------------------------------------------
CORE JAVA CONCEPTS DEMONSTRATED
------------------------------------------------------------

  1. OOP – Encapsulation    : Private fields + getters/setters in Transaction, BankAccount
  2. OOP – Inheritance      : SavingsAccount, CurrentAccount extend BankAccount
                              AmountRule, LocationRule, TimeRule, BalanceRule extend FraudRule
  3. OOP – Abstraction      : BankAccount (abstract), FraudRule (abstract)
  4. OOP – Polymorphism     : check() overridden in every fraud rule class
  5. Collections Framework  : ArrayList<Transaction>, HashMap<Integer, BankAccount>
  6. Exception Handling     : try-catch for invalid input, file errors
  7. File Handling          : FileWriter, BufferedWriter, FileReader, BufferedReader
  8. Loops                  : while(true) main menu loop
  9. Conditionals           : switch-case menu, if-else fraud rules
  10. Methods               : processTransaction(), runAllChecks(), saveTransaction()
  11. Constructors          : Transaction(txnId, amount, location), etc.
  12. Packages              : com.streamguard.model / rules / service / manager / main

------------------------------------------------------------
SAMPLE TEST CASES
------------------------------------------------------------

  Account 1001 (Madhan T, Chennai, Balance: Rs.75,000)
  ┌────────────────────────────┬────────────┬───────────┬──────────┐
  │ Amount                     │ Location   │ Time      │ Result   │
  ├────────────────────────────┼────────────┼───────────┼──────────┤
  │ Rs.25,000                  │ Chennai    │ 10:00 AM  │ SAFE     │
  │ Rs.60,000 (> limit)        │ Chennai    │ 10:00 AM  │ FRAUD    │
  │ Rs.10,000                  │ Mumbai     │ 10:00 AM  │ FRAUD    │
  │ Rs.10,000                  │ Chennai    │ (midnight)│ FRAUD    │
  │ Rs.80,000 (> balance)      │ Chennai    │ 10:00 AM  │ FRAUD    │
  └────────────────────────────┴────────────┴───────────┴──────────┘

============================================================
