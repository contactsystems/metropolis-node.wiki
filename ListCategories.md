# ListCategories
## SDK Type: _Javascript/Node.js_
**Description**
Lists all categories for an Asset Schema.
---

### Required Inputs


---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);

sdk.listCategories().then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
---

### Notes




> Prerequisites are listed below, if any are required.
1. **None**


