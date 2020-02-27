# DispatchExternalInvite
## SDK Type: _Javascript/Node.js_
**Description**
Invites Users to join the marketplace.
---

### Required Inputs
* **asset_issuer_uid** ~ _The UID of an Asset Issuer, which is defined as an entity that creates, issues, & manages digital assets._
* **game_email** ~ _The email address of a User._
* **game_username** ~ _The username from an Asset Issuer's database to link to a User._
* **game_uid** ~ _The Unique Identifier from an Asset Issuer's database to link a User._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_issuer_uid = "";
var game_email = "";
var game_username = "";
var game_uid = "";
sdk.dispatchExternalInvite(asset_issuer_uid, game_email, game_username, game_uid).then((data) => {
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


