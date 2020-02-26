# DisableAssetSchema
## SDK Type: _Javascript/Node.js_
**Description**
Disables an enabled Asset Schema.
---
### Required Inputs
* **asset_schema_uid** ~ _This is the UID of a Asset Schema that was Created by the Asset Issuer making the Request._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateAssetSchema**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_schema_uid = "";
sdk.disableAssetSchema(asset_schema_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
