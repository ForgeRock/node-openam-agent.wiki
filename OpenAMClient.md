<a name="OpenAMClient"></a>

## OpenAMClient
**Kind**: global class  

* [OpenAMClient](#OpenAMClient)
    * [new OpenAMClient(serverUrl)](#new_OpenAMClient_new)
    * [.getServerInfo()](#OpenAMClient+getServerInfo) ⇒ <code>Promise</code>
    * [.authenticate(username, password, [realm], [service], [module], [noSession])](#OpenAMClient+authenticate) ⇒ <code>Promise</code>
    * [.logout(sessionId)](#OpenAMClient+logout) ⇒ <code>Promise</code>
    * [.validateSession(sessionId)](#OpenAMClient+validateSession) ⇒ <code>Promise</code>
    * [.getLoginUrl(goto)](#OpenAMClient+getLoginUrl) ⇒ <code>string</code>
    * [.getCDSSOUrl(target, provider)](#OpenAMClient+getCDSSOUrl) ⇒ <code>string</code>
    * [.getPolicyDecision(params, sessionId, cookieName)](#OpenAMClient+getPolicyDecision) ⇒ <code>Promise</code>
    * [.sessionServiceRequest(requestSet)](#OpenAMClient+sessionServiceRequest) ⇒ <code>Promise</code>
    * [.validateAccessToken(accessToken, [realm])](#OpenAMClient+validateAccessToken) ⇒ <code>Promise</code>
    * [.getProfile(userId, realm, sessionId, cookieName)](#OpenAMClient+getProfile) ⇒ <code>Promise</code>

<a name="new_OpenAMClient_new"></a>

### new OpenAMClient(serverUrl)
This class is used to access OpenAM APIs.


| Param | Type | Description |
| --- | --- | --- |
| serverUrl | <code>string</code> | OpenAM server URL |

<a name="OpenAMClient+getServerInfo"></a>

### openAMClient.getServerInfo() ⇒ <code>Promise</code>
Gets the results of /json/serverinfo/*

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - Server info  
<a name="OpenAMClient+authenticate"></a>

### openAMClient.authenticate(username, password, [realm], [service], [module], [noSession]) ⇒ <code>Promise</code>
Sends an authentication request to OpenAM. Returns Promise. The module argument overrides service. The default
realm is /. If noSession is true, the credentials will be validated but no session will be created.

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - Authentication response  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| username | <code>string</code> |  | User name |
| password | <code>string</code> |  | Password |
| [realm] | <code>string</code> | <code>&quot;/&quot;</code> | Realm |
| [service] | <code>string</code> |  | Authentication service (i.e. chain) |
| [module] | <code>string</code> |  | Authentication module |
| [noSession] | <code>boolean</code> |  | If true, no session will be created |

<a name="OpenAMClient+logout"></a>

### openAMClient.logout(sessionId) ⇒ <code>Promise</code>
Sends a logout request to OpenAM to to destroy the session identified by sessionId

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - Logout response  

| Param | Type | Description |
| --- | --- | --- |
| sessionId | <code>string</code> | OpenAM dession ID |

<a name="OpenAMClient+validateSession"></a>

### openAMClient.validateSession(sessionId) ⇒ <code>Promise</code>
Validates a given sessionId against OpenAM.

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - Session validation response  

| Param |
| --- |
| sessionId | 

<a name="OpenAMClient+getLoginUrl"></a>

### openAMClient.getLoginUrl(goto) ⇒ <code>string</code>
Returns an OpenAM login URL with the goto query parameter set to the original URL in req.

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  

| Param | Type | Description |
| --- | --- | --- |
| goto | <code>string</code> | Target URL |

<a name="OpenAMClient+getCDSSOUrl"></a>

### openAMClient.getCDSSOUrl(target, provider) ⇒ <code>string</code>
Constructs a CDSSO login URL

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>string</code> | Target URL |
| provider | <code>string</code> | ProviderId (app URL) |

<a name="OpenAMClient+getPolicyDecision"></a>

### openAMClient.getPolicyDecision(params, sessionId, cookieName) ⇒ <code>Promise</code>
Gets policy decisions from OpenAM for params. params must be a well formatted OpenAM policy request object.
It needs a valid sessionId and cookieName in order to make the request. (The user to whom the session belongs needs
to have the REST calls for policy evaluation privilege in OpenAM.

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - Policy decision response  

| Param | Type | Description |
| --- | --- | --- |
| params | <code>object</code> | Policy request params {@see https://backstage.forgerock.com/#!/docs/openam/current/dev-guide#rest-api-authz-policy-decisions} |
| sessionId | <code>string</code> | OpenAM session ID |
| cookieName | <code>string</code> | OpenAM session cookie name |

<a name="OpenAMClient+sessionServiceRequest"></a>

### openAMClient.sessionServiceRequest(requestSet) ⇒ <code>Promise</code>
Sends requestSet to the SessionService. requestSet must be a properly formatted XML document.

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - Session service response  

| Param | Type | Description |
| --- | --- | --- |
| requestSet | <code>object</code> | Session service request set |

<a name="OpenAMClient+validateAccessToken"></a>

### openAMClient.validateAccessToken(accessToken, [realm]) ⇒ <code>Promise</code>
Validates the OAuth2 access_token in the specified realm.

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - Token info response  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| accessToken | <code>string</code> |  | OAuth2 access_token |
| [realm] | <code>string</code> | <code>&quot;/&quot;</code> |  |

<a name="OpenAMClient+getProfile"></a>

### openAMClient.getProfile(userId, realm, sessionId, cookieName) ⇒ <code>Promise</code>
Gets a user's profile (requires an agent or admin session).

**Kind**: instance method of <code>[OpenAMClient](#OpenAMClient)</code>  
**Returns**: <code>Promise</code> - User profile response  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>string</code> | User name |
| realm | <code>string</code> | OpenAM realm name |
| sessionId | <code>string</code> | a valid session ID with permissions to read user identities from the specified realm |
| cookieName | <code>string</code> | OpenAM session cookie name |

