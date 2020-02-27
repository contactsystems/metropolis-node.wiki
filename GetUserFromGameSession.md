# GetUserFromGameSession
## SDK Type: _Javascript/Node.js_
**Description**
Gets a User's data from a Game Session.
---

### Required Inputs
* **user_session** ~ _The User Session passed from the Desktop Login App._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var user_session = "";
sdk.getUserFromGameSession(user_session).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
---

### Notes




> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateGameSession**


