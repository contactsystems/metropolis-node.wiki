# EndGameSessionOAuth
## SDK Type: _Javascript/Node.js_
**Description**
Ends a Game Session for a User.
---
### Required Inputs
* **oauth_access_token** ~ _This is a Token that is obtained via the oAuth2 Implementation in Contact Systems._
* **user_uid** ~ _The UID of a User._

### Notes
> Prerequisites are listed below, if any are required.
1. **CreateOrganization**
2. **CreateAssetIssuer**
3. **CreateGameSession**

---
```javascript
var access = "00000000-0000-0000-0000-000000000000", secret = "00000000-0000-0000-0000-000000000000";
var contact = require('metropolis-node'), sdk = new contact(access, secret);
var oauth_access_token = "";
var user_uid = "";
sdk.endGameSessionOAuth(oauth_access_token, user_uid).then((data) => {
  console.log(data);
}).catch((err) => {
  console.log(err);
});
```
