# CreateAssetSchemaWithImage
## SDK Type: _Javascript/Node.js_
**Description**
Creates an Asset Schema.
---
### Required Inputs
* **schema_name** ~ _An Asset Schema’s name._
* **schema_json** ~ _A JSON Schema, which is required to create an Asset Schema https://json-schema.org/_
* **asset_issuer_uid** ~ _This is the UID of a Asset Issuer which can be a Game, Application or Service that interfaces with C0NTACT Systems API._
* **isactive** ~ _Enables Asset Schemas to be minted; if “Inactive”, the developer is unable to mint new Assets._
* **istradable** ~ _Enables minted Assets to be traded between Users._
* **issellable** ~ _Enables minted Assets to be sold._
* **isrevocable** ~ _Enables an Asset Issuer to remove a minted Asset from a User’s inventory._
* **isburnable** ~ _Enables an Asset Issuer delete a minted Asset from a User’s inventory._
* **tags** ~ _List of Tags for a Associated Asset Schema Max is 5._
* **category** ~ _Category ID for a contact systems category._
* **image_file** ~ _Directory location of an image file._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var schema_name = "";
var schema_json = "";
var asset_issuer_uid = "";
var isactive = false;
var istradable = false;
var issellable = false;
var isrevocable = false;
var isburnable = false;
var tags = "";
var category = "";
var image_file = "";
sdk.createAssetSchemaWithImage(schema_name, schema_json, asset_issuer_uid, isactive, istradable, issellable, isrevocable, isburnable, tags, category, image_file).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
