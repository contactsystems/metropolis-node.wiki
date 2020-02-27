# UpdateAssetSchemaWithImage
## SDK Type: _Javascript/Node.js_
**Description**
Updates an existing Asset Issuer.
---

### Required Inputs
* **asset_schema_uid** ~ _The UID of an Asset Schema, which is defined by the unique properties that make up a digital asset._
* **schema_name** ~ _An Asset Schema’s name._
* **schema_json** ~ _A JSON Schema, which is required to create an Asset Schema https://json-schema.org/_
* **issellable** ~ _Enables minted Assets to be sold._
* **istradable** ~ _Enables minted Assets to be traded between Users._
* **isrevocable** ~ _Enables an Asset Issuer to remove a minted Asset from a User’s inventory._
* **isburnable** ~ _Enables an Asset Issuer to delete a minted Asset from a User’s inventory._
* **isactive** ~ _Enables Asset Schemas to be minted; if “Inactive”, the developer is unable to mint new Assets._
* **tags** ~ _List of tags for an associated Asset Schema; Max is 5._
* **category** ~ _Category ID for a category._
* **image_file** ~ _The directory location of an image file._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_schema_uid = "";
var schema_name = "";
var schema_json = "";
var issellable = false;
var istradable = false;
var isrevocable = false;
var isburnable = false;
var isactive = false;
var tags = "";
var category = "";
var image_file = "";
sdk.updateAssetSchemaWithImage(asset_schema_uid, schema_name, schema_json, issellable, istradable, isrevocable, isburnable, isactive, tags, category, image_file).then((data) => {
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


