# Fix Jisan Login Issue (0170882113 already used)
## Status: Plan Active ✅

### Steps:
- [ ] **Step 1**: Clear localStorage users data
  - Open user-register.html in browser
  - F12 → Console → Run: `localStorage.removeItem('users'); localStorage.removeItem('admins');`
  - Refresh page
- [ ] **Step 2**: Test registration
  - Name: Jisan, Phone: 0170882113, Password: Jisan123!
  - Should succeed without 'already registered'
- [ ] **Step 3**: Admin logins (use user-login.html → Admin tab)
  | Username | Password    | Role  | Phone (ref)    |
  |----------|-------------|-------|----------------|
  | Jisan    | Jisan@123!  | super | 01710882113   |
  | Tahiat   | Tahiat@123! | order | 01560026646   |
- [ ] **Step 4**: Verify no conflicts → attempt_completion

**Note**: Registration uses localStorage - clears persist until new register.

**Next**: Execute Step 1 in browser console
