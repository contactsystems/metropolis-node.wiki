# ListCategories
## SDK Type: _Javascript/Node.js_
**Description**
Lists all Categories on the Contact Platform.
---
### Required Inputs


### Notes
> Prerequisites are Listed below, if any are required.
1. **None**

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
