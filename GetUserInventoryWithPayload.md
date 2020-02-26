# GetUserInventoryWithPayload
## SDK Type: _Javascript/Node.js_
**Description**
Get's a users inventory with payload data.
---
### Required Inputs
* **asset_issuer_uid** ~ __
* **user_uid** ~ __

### Notes
> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_issuer_uid = "";
var user_uid = "";
sdk.getUserInventoryWithPayload(asset_issuer_uid, user_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
