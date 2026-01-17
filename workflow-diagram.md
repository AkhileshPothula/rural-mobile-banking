# Rural Banking App — Workflow Diagrams

## 1. High-Level Architecture
```mermaid
graph TB
    subgraph Frontend
        UI[Static HTML/CSS/JS]
    end
    subgraph Backend
        API[Express API]
        Auth[Auth Routes]
        Tx[Transaction Routes]
    end
    subgraph Data
        DB[(MongoDB)]
        Users[Users Collection]
        Transactions[Transactions Collection]
    end
    UI -->|HTTP| API
    API --> Auth
    API --> Tx
    Auth --> DB
    Tx --> DB
    DB --> Users
    DB --> Transactions
```

## 2. Signup / Login Flow
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth API
    participant DB as MongoDB
    U->>F: Submit name + PIN
    F->>A: POST /api/auth/signup or /api/auth/login
    A->>DB: Find/Insert User
    DB-->>A: User data (or error)
    A-->>F: {user: id, name, balance}
    F-->>U: Show Dashboard / Error
```

## 3. Transfer (Peer-to-Peer)
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant T as Transaction API
    participant DB as MongoDB
    U->>F: Initiate Transfer (recipient, amount)
    F->>T: POST /api/transactions/transfer {userId, type:'transfer', amount, recipientName}
    T->>DB: Find sender (debit)
    T->>DB: Find recipient (credit)
    T->>DB: Create Transaction record (enriched with from/to IDs/names)
    DB-->>T: Updated balances + receipt
    T-->>F: Receipt with transactionId, balanceAfter
    F-->>U: Show receipt
```

## 4. Bill Payment
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant T as Transaction API
    participant DB as MongoDB
    U->>F: Pay Bill (merchant, amount)
    F->>T: POST /api/transactions/transfer {userId, type:'bill', amount, merchant}
    T->>DB: Find and debit user
    T->>DB: Create Transaction record (merchant field)
    DB-->>T: Updated balance + receipt
    T-->>F: Receipt with merchant, balanceAfter
    F-->>U: Show receipt
```

## 5. Mini Statement
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant T as Transaction API
    participant DB as MongoDB
    U->>F: Request Mini Statement
    F->>T: GET /api/transactions/statement/:userId
    T->>DB: Find last 5 Transactions for userId
    DB-->>T: Array of transactions (with IST dates)
    T-->>F: {transactions: [...]}
    F-->>U: Render list
```

## 6. Data Model Relationships
```mermaid
erDiagram
    USER {
        ObjectId _id
        String name
        String pin
        Number balance
        Date createdAt
        Date updatedAt
        String createdAtIST
        String updatedAtIST
    }
    TRANSACTION {
        ObjectId _id
        ObjectId userId
        ObjectId fromUserId
        String fromName
        ObjectId toUserId
        String toName
        String type
        Number amount
        Date date
        String dateIST
        String merchant
        String note
    }
    USER ||--o{ TRANSACTION : "userId"
    USER ||--o{ TRANSACTION : "fromUserId"
    USER ||--o{ TRANSACTION : "toUserId"
```

## 7. API Endpoints Summary
```mermaid
mindmap
  root((API))
    /api/auth
      POST /signup
      POST /login
      GET /users
      GET /users/:id
    /api/transactions
      GET /balance/:userId
      POST /transfer
      GET /statement/:userId
      GET /all/:userId
      GET /lookup/:transactionId
    Frontend Routes
      /
      /login.html
      /dashboard.html
      /transaction.html
      /receipt.html
```

## How to View
- Copy any diagram block into a Mermaid-enabled editor (GitHub, VS Code, Mermaid Live Editor).
- For a single-page view, concatenate all blocks into one `.md` and open in a Mermaid preview.
