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
var ContactSDK = require('contactsdk');
var sdk = new ContactSDK("Secret", "Key");
var user_email = "";
var user_password = "";
sdk.loginUser(user_email, user_password).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```