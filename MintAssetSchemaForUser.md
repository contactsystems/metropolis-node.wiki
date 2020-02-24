# MintAssetSchemaForUser
## SDK Type: _Javascript/Node.js_
**Description**
Enables an Asset Issuer to mint an Asset Schema into an Asset & then assign it to a User's inventory.
---
### Required Inputs
* **asset_schema_uid** ~ _The UID of an Asset Schema, which is defined by the unique properties that make up a digital asset._
* **user_uid** ~ _The UID of a User._
* **json_payload** ~ _The JSON Schema Payload, which is required to mint an Asset._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateAssetSchema**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var asset_schema_uid = "";
var user_uid = "";
var json_payload = "";
sdk.mintAssetSchemaForUser(asset_schema_uid, user_uid, json_payload).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```