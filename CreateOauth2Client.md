# CreateOauth2Client
## SDK Type: _Javascript/Node.js_
**Description**
Allows a Developer to create a oAuth 2 Client.
---
### Required Inputs
* **domain** ~ _This is the Domain URL for the Redirection System._
* **description** ~ _This allows you to Set what this oAuth 2 Client is for._
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._

### Notes
> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**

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
