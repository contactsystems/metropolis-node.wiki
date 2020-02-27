# CreateMarketplaceListing
## SDK Type: _Javascript/Node.js_
**Description**
Assigns an Asset to be listed on the marketplace.
---

### Required Inputs
* **user_inventory_uid** ~ _The UID of an Asset in a User's inventory_
* **sale_price** ~ _The Price set in cents (e.g., 100 = 1.00 USD)_
* **listing_data** ~ _Used to display additional data for an Asset listed on sale._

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
---

### Notes




> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateAssetSchema**
4. **CreateMarketplaceAssetQuantity**


