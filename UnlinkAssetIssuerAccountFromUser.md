# UnlinkAssetIssuerAccountFromUser
## SDK Type: _Javascript/Node.js_
**Description**
Unlinks an Asset Issuer's account to a C0NTACT Systems User account.
---
### Required Inputs
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._
* **user_uid** ~ _The UID of a User._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **LinkAssetIssuerAccountToUser**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var asset_issuer_uid = "";
var user_uid = "";
sdk.unlinkAssetIssuerAccountFromUser(asset_issuer_uid, user_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```