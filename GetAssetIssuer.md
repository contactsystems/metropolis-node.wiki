# GetAssetIssuer
## SDK Type: _Javascript/Node.js_
**Description**
Gets an Asset Issuer's data.
---

### Required Inputs
* **asset_issuer_uid** ~ _The UID of an Asset Issuer._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_issuer_uid = "";
sdk.getAssetIssuer(asset_issuer_uid).then((data) => {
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


