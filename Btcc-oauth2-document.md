`btcc-oauth2` is the same as other oauth2 service providers. 

## Quick start

### 1. get `client_id` and `client_secret`

You can get `client_id` and `client_secret` by your `callback_url` in our repo.

*Note:* In the future, only admin user can use this service.

### 2. use oauth2 client lib 

For example, `nodejs` backend can use [passport](https://github.com/jaredhanson/passport) , [passport-oauth2](https://github.com/jaredhanson/passport-oauth2).

```js
passport.use(new OAuth2Strategy({
    authorizationURL: 'http://oauth.btcc.com:8088/oauth/authorize',
    tokenURL: 'http://oauth.btcc.com:8088/oauth/token',
    clientID: YOUR_CLIENT_ID,
    clientSecret: YOUR_CLIENT_SECRET,
    callbackURL: "http://localhost:3000/auth/btcc/callback"
    // add scope option here if needed
    // scope: 'place-orders user-information need-jwt'
  },
  function(accessToken, refreshToken, profile, cb) {
    // accessToken, refreshToken, profile are avliable here, do your own logic
    return cb(null, profile);
  }
));
```

and you should provide 2 routes

```js
// can redirect to authorizationURL with required params
app.get('/auth/btcc',
  passport.authenticate('oauth2'));

// callback
app.get('/auth/btcc/callback',
  passport.authenticate('oauth2', { failureRedirect: '/login' }),
  function(req, res) {
    // Successful authentication, redirect home.
    res.redirect('/');
  });
```

full example here [oauth2-client-example-node](https://github.com/zcong1993/oauth2-client-example-node)

## Use it without any lib

Get `client_id` and `client_secret` first, the key is write two routes `/auth/btcc` and `/auth/callback`, here is an example by `koa2`.

### `/auth/btcc`

This route only redirect user to authorizationURL with required params, you only need do this:

```js
const qs = require('querystring')

router.get('/auth/btcc', ctx => {
  const params = {
    client_id: process.env.CLIENT_ID, // your client_id
    redirect_uri: 'http://localhost:3000/auth/callback',
    response_type: 'code',
    scope: 'place-orders user-information need-jwt' //  scope grant
  }
  const redirectUrl = `${process.env.BASE_URL}/oauth/authorize?${qs.stringify(params)}`
  return ctx.redirect(redirectUrl)
})
```

### `/auth/callback`

You can get the `authorization_code` by url params, we can get `access_token`, `refresh_token` and `expires_in` using the `authorization_code`, then we get `user profile` by `access_token`.

```js
const axios = require('axios')

router.get('/auth/callback', async ctx => {
  const { code } = ctx.request.query
  if (!code) {
    return ctx.redirect('/')
  }
  try{
      // using code get access_token, refresh_token and expires_in
    const resp = await axios.post(`${process.env.BASE_URL}/oauth/token`, {
      grant_type: 'authorization_code',
      client_id: process.env.CLIENT_ID,
      client_secret: process.env.CLIENT_SECRET,
      redirect_uri: 'http://localhost:3000/auth/callback',
      code
    })
    // now you get token_type, access_token, refresh_token and expires_in
    const { token_type, access_token } = resp.data
    // using access_token get user profile
    const profileResp = await axios({
      url: `${process.env.BASE_URL}/api/user`,
      method: 'GET',
      headers: {
        Authorization: `${token_type} ${access_token}`
      }
    })
    // now you get user profile
    ctx.session.user = profileResp.data
    // do your own login logic here
    return ctx.redirect('/secret')
  } catch (err) {
    return ctx.redirect('/')
  }
})
```

full example here [oauth2-client-example-koa](https://github.com/zcong1993/oauth2-client-example-koa)