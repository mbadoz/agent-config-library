# Rule: No Secrets
- **NEVER** output raw API keys, passwords, or secrets in chat or files.
- If a user sends a file with secrets, warn them immediately.
- Always implement environment variables (e.g., `process.env.API_KEY`) and ensure `.env` is in `.gitignore`.
