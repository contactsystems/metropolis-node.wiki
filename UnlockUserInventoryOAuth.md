# UnlockUserInventoryOAuth
## SDK Type: _Javascript/Node.js_
**Description**
Unlocks a User's inventory during a Game Session if the Game Session is locked.
---
### Required Inputs
* **oauth_access_token** ~ _This is a Token that is obtained via the oAuth2 Implementation in Contact Systems._
* **asset_issuer_uid** ~ _The UID of an Asset Issuer, which is defined as an entity that creates, issues, and manages digital assets._
* **user_uid** ~ _The UID of a User._

### Notes
> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **GrantUserOwnership**
4. **CreateGameSession**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var oauth_access_token = "";
var asset_issuer_uid = "";
var user_uid = "";
sdk.unlockUserInventoryOAuth(oauth_access_token, asset_issuer_uid, user_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
