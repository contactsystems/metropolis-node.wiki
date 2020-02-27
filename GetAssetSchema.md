# GetAssetSchema
## SDK Type: _Javascript/Node.js_
**Description**
Gets a designated Asset Schema created by an Asset Issuer.
---

### Required Inputs
* **asset_schema_uid** ~ _The UID of an Asset Schema, which is defined by the unique properties that make up a digital asset._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_schema_uid = "";
sdk.getAssetSchema(asset_schema_uid).then((data) => {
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
3. **CreateAssetSchema**


