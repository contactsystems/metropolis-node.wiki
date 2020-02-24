# GetUserLinkedAccount
## SDK Type: _Javascript/Node.js_
**Description**
Gets an Asset Issuer account for a User.
---
### Required Inputs
* **asset_issuer_uid** ~ _The UID of an Asset Issuer, which is defined as an entity that creates, issues, and manages digital assets._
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
sdk.getUserLinkedAccount(asset_issuer_uid, user_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```