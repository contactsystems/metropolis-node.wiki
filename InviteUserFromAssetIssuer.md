# InviteUserFromAssetIssuer
## SDK Type: _Javascript/Node.js_
**Description**
Invites a User from an Asset Issuer's User System into the C0NTACT System’s User System.
---
### Required Inputs
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._
* **game_username** ~ _This is the Username provided by the Asset Issuer to create a C0NTACT Systems Account by Linking their Asset Issuer account to C0NTACT._
* **game_uid** ~ _This is the Asset Issuer's Unique Identifier to identify the user in their system._
* **game_email** ~ _This is the Email address of the User._

### Notes
> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_issuer_uid = "";
var game_username = "";
var game_uid = "";
var game_email = "";
sdk.inviteUserFromAssetIssuer(asset_issuer_uid, game_username, game_uid, game_email).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
