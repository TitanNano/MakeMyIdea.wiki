##Auth-Flows

- **Collection Name:** auth-flows
- **Model:** AuthFlow

```javascript
{
    flowNonce : {string}, /** UNIQUE **/
    type : {string},
    expires : {number}
    accessToken : {string}
}