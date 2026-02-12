# Mermaid Syntax Quick Reference

## 📈 Flowcharts (`graph TD` or `graph LR`)
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -- Yes --> C[Result 1]
    B -- No --> D[Result 2]
```

## 🔄 Sequence Diagrams
```mermaid
sequenceDiagram
    participant User
    participant API
    User->>API: GET /data
    API-->>User: 200 OK (Data)
```

## 🗄️ Entity Relationship Diagrams (ERD)
```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER {
        string username
        string email
    }
    POST {
        string title
        string content
    }
```
