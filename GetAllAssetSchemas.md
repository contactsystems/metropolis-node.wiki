# GetAllAssetSchemas
## SDK Type: _Javascript/Node.js_
**Description**
Gets all Asset Schemas created by an Asset Issuer.
---
### Required Inputs
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateAssetSchema**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var asset_issuer_uid = "";
sdk.getAllAssetSchemas(asset_issuer_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```