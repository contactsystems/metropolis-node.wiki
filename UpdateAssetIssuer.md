# UpdateAssetIssuer
## SDK Type: _Javascript/Node.js_
**Description**
Updates an Asset Issuer.
---
### Required Inputs
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._
* **issuer_name** ~ _An Asset Issuer’s name._
* **issuer_industry** ~ _Name of the Industry the Asset Issuer is apart of._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var asset_issuer_uid = "";
var issuer_name = "";
var issuer_industry = "";
sdk.updateAssetIssuer(asset_issuer_uid, issuer_name, issuer_industry).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```