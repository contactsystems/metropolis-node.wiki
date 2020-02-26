# CreateLockedGameSessionOAuth
## SDK Type: _Javascript/Node.js_
**Description**
Creates a Game Session with the inventory locked by an Asset Issuer for a User.
---
### Required Inputs
* **oauth_access_token** ~ _This is a Token that is obtained via the oAuth2 Implementation in Contact Systems._
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._
* **user_uid** ~ _The UID of a User._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **LinkAssetIssuerAccountToUser**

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
