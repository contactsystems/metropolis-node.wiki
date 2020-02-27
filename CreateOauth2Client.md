# CreateOauth2Client
## SDK Type: _Javascript/Node.js_
**Description**
Allows a Developer to create a OAuth 2 Client.
---

### Required Inputs
* **domain** ~ _The domain URL for the redirection system._
* **description** ~ _Identifies the use of the OAuth2 Client._
* **asset_issuer_uid** ~ _The UID of an Asset Issuer._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var domain = "";
var description = "";
var asset_issuer_uid = "";
sdk.createOauth2Client(domain, description, asset_issuer_uid).then((data) => {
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


