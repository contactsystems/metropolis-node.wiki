# EndGameSession
## SDK Type: _Javascript/Node.js_
**Description**
Ends a Game Session for a User.
---
### Required Inputs
* **user_uid** ~ _The UID of a User._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateGameSession**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var user_uid = "";
sdk.endGameSession(user_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```