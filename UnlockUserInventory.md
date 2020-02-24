# UnlockUserInventory
## SDK Type: _Javascript/Node.js_
**Description**
Unlocks a User's inventory during a Game Session if the Game Session is locked.
---
### Required Inputs
* **asset_issuer_uid** ~ _The UID of an Asset Issuer, which is defined as an entity that creates, issues, and manages digital assets._
* **user_uid** ~ _The UID of a User._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **GrantUserOwnership**
4. **CreateGameSession**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var asset_issuer_uid = "";
var user_uid = "";
sdk.unlockUserInventory(asset_issuer_uid, user_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```