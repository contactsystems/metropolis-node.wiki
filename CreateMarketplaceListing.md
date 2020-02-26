# CreateMarketplaceListing
## SDK Type: _Javascript/Node.js_
**Description**
Assign's a Marketplace Asset to be Listed on the Marketplace.
---
### Required Inputs
* **user_inventory_uid** ~ __
* **sale_price** ~ __
* **listing_data** ~ __

### Notes
> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateAssetSchema**
4. **CreateMarketplaceAssetQuantity**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var user_inventory_uid = "";
var sale_price = "";
var listing_data = "";
sdk.createMarketplaceListing(user_inventory_uid, sale_price, listing_data).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
