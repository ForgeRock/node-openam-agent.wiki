# OpenAMClient class
This class is used to access OpenAM APIs.

#### getServerInfo()
Gets the results of `/json/serverinfo/*` and mixes them in to `PolicyAgent.serverInfo`

#### authenticate(username, password, realm, service, module, noSession)
Sends an authentication request to OpenAM. Returns `Promise`. The `module` argument overrides `service`. The default 
realm is `/`. If noSession is `true`, the credentials will be validated but no session will be created. 

#### logout(sessionId)
Sends a logout request to OpenAM to to destroy the session identified by `sessionId`. Returns `Promise`.

#### validateSession(sessionId)
Validates a given sessionId against OpenAM. Returns `Promise`.

#### getLoginUrl(req)
Returns an OpenAM login URL with the `goto` query parameter set to the original URL in `req` (`req` must be an instance 
of `IncomingRequest`). Returns `String`.

#### getPolicyDecision(params, sessionId, cookieName)
Gets policy decisions from OpenAM for `params`. `params` must be a well formatted OpenAM policy request object:

```javascript
params = {
    resources: [
        '/foo',
        '/bar'
    ],
    application: 'my-app',
    subject: {
        ssoToken: '...'
    },
    environment: {}
}
```
It needs a valid `sessionId` and `cookieName` in order to make the request. (The user to whom the session belongs needs
to have the `REST calls for policy evaluation` privilege in OpenAM. Returns `Promise`.

#### sessionServiceRequest(requestSet)
Sends `requestSet` to the SessionService. `requestSet` must be a properly formatted XML document. Returns `Promise`.

#### validateAccessToken(accessToken, realm)
Validates the OAuth2 access_token in the specified realm. Returns `Promise`.

#### getProfile(userId, realm, agentSessionId, cookieName)
Gets a user's profile (requires an agent or admin session).

Params:
* **userId**: the uid of the user whose profile to get
* **realm**: the realm of the user
* **agentSessionId**: a valid session ID with permissions to read user identities from the specified realm
* **cookieName**: name of the OpenAM session cookie
