# CreateLockedGameSessionOAuth
## SDK Type: _Javascript/Node.js_
**Description**
Creates a Game Session with the inventory locked by an Asset Issuer for a User.
---

### Required Inputs
* **oauth_access_token** ~ _The token that is obtained via 0Auth2._
* **asset_issuer_uid** ~ _The UID of an Asset Issuer._
* **user_uid** ~ _The UID of a User._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var oauth_access_token = "";
var asset_issuer_uid = "";
var user_uid = "";
sdk.createLockedGameSessionOAuth(oauth_access_token, asset_issuer_uid, user_uid).then((data) => {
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
3. **LinkAssetIssuerAccountToUser**


