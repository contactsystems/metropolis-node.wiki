# GetUserDataOAuth
## SDK Type: _Javascript/Node.js_
**Description**
Gets user's base data based on OAuth
---
### Required Inputs
* **oauth_access_token** ~ _This is a Token that is obtained via the oAuth2 Implementation in Contact Systems._

### Notes
> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var oauth_access_token = "";
sdk.getUserDataOAuth(oauth_access_token).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
