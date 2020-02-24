# GetUserFromGameSession
## SDK Type: _Javascript/Node.js_
**Description**
Gets a User's data from a Game Session.
---
### Required Inputs
* **user_session** ~ _The User Session passed from the Desktop Login App._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateGameSession**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var user_session = "";
sdk.getUserFromGameSession(user_session).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```