---
description: Visual verification of UI components
---
1. **Setup**: Check if dev server is running (port 3000/5173). If not, start it.
2. **Navigation**: Open browser to the local URL.
3. **Capture**: 
   - Navigate to the route modified.
   - Wait 2 seconds for hydration.
   - Take a screenshot `verification_snapshot.png`.
4. **Analysis**:
   - Compare screenshot with expectation (based on user request).
   - Check for: Broken images, text overflow, misalignment.
5. **Report**: Return the screenshot to the user.
