# Audit Matrix: Security, Performance, and Error Handling

This reference provides a detailed checklist for the Adversarial Reviewer.

## 🛡️ Security Checklist
- **Injection**: Check for direct SQL queries using string interpolation. (Use parameterized queries instead).
- **XSS**: Look for `dangerouslySetInnerHTML` in React or unescaped user input in templates.
- **CSRF**: Verify that state-changing actions (POST/PUT/DELETE) have CSRF protection.
- **Secrets**: Scan for hardcoded API keys, tokens, or private keys.
- **Permissions**: Ensure user-controlled IDs (e.g., `userId` in URL) are validated against the session.

## 🚀 Performance Checklist
- **Complexity**: Identify O(n^2) or higher algorithms. Suggest O(n log n) or O(n) alternatives.
- **React Rendering**: Check for missing `memo`, unnecessary state updates, or unstable keys in lists.
- **Database**: Ensure queries are indexed. Watch for "N+1" query problems.
- **Memory**: Look for event listeners that are never removed or large objects held in global scope.

## 🧪 Error Handling & Reliability
- **Empty Catches**: `try { ... } catch (e) {}` is a red flag. Always log or handle errors.
- **Race Conditions**: Verify `async/await` usage in loops or concurrent state updates.
- **Edge Cases**: Check for `null`/`undefined` handling on API responses.
- **User Feedback**: Ensure the UI shows a meaningful error state when a failure occurs.
