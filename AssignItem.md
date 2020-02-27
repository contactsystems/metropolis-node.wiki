# AssignItem
## SDK Type: _Javascript/Node.js_
**Description**
Assigns a minted Asset to a User that has not been previously assigned.
---

### Required Inputs
* **asset_uid** ~ _An Asset that has been minted from an Asset Schema, but has not been assigned to a User._
* **recipient_uid** ~ _The User UID to receive an Asset._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_uid = "";
var recipient_uid = "";
sdk.assignItem(asset_uid, recipient_uid).then((data) => {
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


