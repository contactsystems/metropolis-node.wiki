# LinkAssetIssuerAccountToUser
## SDK Type: _Javascript/Node.js_
**Description**
Links an Asset Issuer's account to a C0NTACT Systems User account.
---
### Required Inputs
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._
* **user_uid** ~ _The UID of a User._
* **game_username** ~ _This is the Username from the Asset Issuer's Database to Link to a User within C0NTACT Systems._
* **game_uid** ~ _This is the Unique Identifier from the Asset Issuer's Database to Link a User within C0NTACT Systems._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_issuer_uid = "";
var user_uid = "";
var game_username = "";
var game_uid = "";
sdk.linkAssetIssuerAccountToUser(asset_issuer_uid, user_uid, game_username, game_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
