# UpdateInventoryAsset
## SDK Type: _Javascript/Node.js_
**Description**
This allows an Asset Issuer to Update an Asset within a User's inventory.
---
### Required Inputs
* **inventory_uid** ~ _The UID of an Inventory Asset stored on a User's Account._
* **json_payload** ~ _The JSON Schema Payload, which is required to mint an Asset._

### Notes
> Prerequisites are Listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **MintAssetSchemaForUser**

---
```javascript
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var inventory_uid = "";
var json_payload = "";
sdk.updateInventoryAsset(inventory_uid, json_payload).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```