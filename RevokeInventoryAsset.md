# RevokeInventoryAsset
## SDK Type: _Javascript/Node.js_
**Description**
Revokes an Asset within a user's inventory.
---
### Required Inputs
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._
* **asset_uid** ~ _This is the UID of a Asset within a User's Inventory within C0NTACT Systems._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **LinkAssetIssuerAccountToUser**
4. **MintAssetSchemaForUser**
5. **CreateGameSession**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_issuer_uid = "";
var asset_uid = "";
sdk.revokeInventoryAsset(asset_issuer_uid, asset_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
