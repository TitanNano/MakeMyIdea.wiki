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
```

##Projects

- **Collection Name:** projects
- **Model:** Project

```javascript
{
    title : {string},
    categories : [{string}],
    description : {string}
    members : [{count : {number}, job : {string}, current : [{user}]}]
}
```