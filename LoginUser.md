# LoginUser
## SDK Type: _Javascript/Node.js_
**Description**
Enables User log in.
---

### Required Inputs
* **user_email** ~ _A User’s email address._
* **user_password** ~ _A User’s password._

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var user_email = "";
var user_password = "";
sdk.loginUser(user_email, user_password).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
---

