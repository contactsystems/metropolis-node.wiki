# CreateAssetIssuerWithImage
## SDK Type: _Javascript/Node.js_
**Description**
Creates an Asset Issuer with an image.
---
### Required Inputs
* **organization_uid** ~ _This is the UID of a Organization with-in C0NTACT System's CoreAPI_
* **issuer_name** ~ _An Asset Issuer’s name._
* **issuer_industry** ~ _Name of the Industry the Asset Issuer is apart of._
* **image_file** ~ _Directory location of an image file._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var organization_uid = "";
var issuer_name = "";
var issuer_industry = "";
var image_file = "";
sdk.createAssetIssuerWithImage(organization_uid, issuer_name, issuer_industry, image_file).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
