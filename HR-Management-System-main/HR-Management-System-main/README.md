# HR Management System — Frontend Only

**Technology:** HTML, CSS and JavaScript. No backend, Node.js, Express or MySQL.

## Run it
1. Extract the folder and open it in Visual Studio Code.
2. Install/enable the **Live Server** extension.
3. Right-click `login.html` → **Open with Live Server**.
4. Sign in with the demo account or register a new account.

### Demo credentials
- Email: `admin@nimbushr.com`
- Password: `admin123`

## Implemented features
- Employee add, view, edit, delete, search and department filtering
- Attendance marking, date/search filtering and CSV export
- Leave requests with approve/reject actions
- Payroll creation and CSV export
- Dynamic dashboard and HR summary report
- Settings save/load
- Login/register form validation (demo-only)

## Data storage and limitations
The app stores data in this browser's `localStorage`, so it persists after refresh in the same browser profile. It is not a shared database; another browser/device will not see the same data. Clearing site data removes it. The login is for demonstration only and is **not secure production authentication**.

To reset demo data, open Developer Console and run:
```js
localStorage.removeItem('hrms_frontend_v1');
localStorage.removeItem('hrms_users');
localStorage.removeItem('hrms_user');
location.reload();
```
