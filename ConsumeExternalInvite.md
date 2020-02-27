# ConsumeExternalInvite
## SDK Type: _Javascript/Node.js_
**Description**
Activates keys for a User.
---

### Required Inputs
* **asset_issuer_uid** ~ _The UID of an Asset Issuer, which is defined as an entity that creates, issues, & manages digital assets._
* **invite_key** ~ _The invite key sent to a User._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_issuer_uid = "";
var invite_key = "";
sdk.consumeExternalInvite(asset_issuer_uid, invite_key).then((data) => {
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


