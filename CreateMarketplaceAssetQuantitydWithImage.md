# CreateMarketplaceAssetQuantitydWithImage
## SDK Type: _Javascript/Node.js_
**Description**
Create's a Marketplace Asset from a Asset Schema.
---
### Required Inputs
* **asset_schema_uid** ~ _The UID of an Asset Schema, which is defined by the unique properties that make up a digital asset._
* **json_payload** ~ _The JSON Schema Payload, which is required to mint an Asset._
* **image_file** ~ _Directory location of an image file._
* **quantity** ~ _This is the Quantity of the sellable amount._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateAssetSchema**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var asset_schema_uid = "";
var json_payload = "";
var image_file = "";
var quantity = "";
sdk.createMarketplaceAssetQuantitydWithImage(asset_schema_uid, json_payload, image_file, quantity).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
