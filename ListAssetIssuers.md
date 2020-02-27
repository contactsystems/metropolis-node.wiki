# ListAssetIssuers
## SDK Type: _Javascript/Node.js_
**Description**
Lists all Asset Issuers for an Organization.
---

### Required Inputs
* **organization_uid** ~ _The UID of an Organization._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var organization_uid = "";
sdk.listAssetIssuers(organization_uid).then((data) => {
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


