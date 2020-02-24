# GetUserInventoryAsset
## SDK Type: _Javascript/Node.js_
**Description**
Gets Asset data for an Asset within a User’s inventory.
---
### Required Inputs
* **asset_uid** ~ _This is a Asset within a User's Inventory._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **LinkAssetIssuerAccountToUser**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var asset_uid = "";
sdk.getUserInventoryAsset(asset_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```