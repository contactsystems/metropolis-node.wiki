# GetUserInventoryAsset
## SDK Type: _Javascript/Node.js_
**Description**
Gets Asset data for an Asset within a User’s inventory.
---

### Required Inputs
* **asset_uid** ~ _An Asset within a User's inventory._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_uid = "";
sdk.getUserInventoryAsset(asset_uid).then((data) => {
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


