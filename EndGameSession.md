# EndGameSession
## SDK Type: _Javascript/Node.js_
**Description**
Ends a Game Session for a User.
---

### Required Inputs
* **user_uid** ~ _The UID of a User._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var user_uid = "";
sdk.endGameSession(user_uid).then((data) => {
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


