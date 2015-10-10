## Classes
<dl>
<dt><a href="#Shield">Shield</a></dt>
<dd></dd>
<dt><a href="#Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.">Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.</a> ⇐ <code><a href="#Shield">Shield</a></code></dt>
<dd></dd>
<dt><a href="#Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.">Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.</a> ⇐ <code><a href="#Shield">Shield</a></code></dt>
<dd></dd>
<dt><a href="#Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.">Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.</a> ⇐ <code><a href="#Shield">Shield</a></code></dt>
<dd></dd>
<dt><a href="#Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield">Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield</a> ⇐ <code><a href="#Shield">Shield</a></code></dt>
<dd></dd>
</dl>
<a name="Shield"></a>
## *Shield*
**Kind**: global abstract class  

* *[Shield](#Shield)*
  * *[.init(agent)](#Shield+init)*
  * *[.evaluate(req, success, fail)](#Shield+evaluate) ⇒ <code>Promise</code>*

<a name="Shield+init"></a>
### *shield.init(agent)*
Initializes the shield (used by PolicyAgent#shield()

**Kind**: instance method of <code>[Shield](#Shield)</code>  

| Param | Type |
| --- | --- |
| agent | <code>PolicyAgent</code> | 

<a name="Shield+evaluate"></a>
### *shield.evaluate(req, success, fail) ⇒ <code>Promise</code>*
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[Shield](#Shield)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

<a name="Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request."></a>
## Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request. ⇐ <code>[Shield](#Shield)</code>
**Kind**: global class  
**Extends:** <code>[Shield](#Shield)</code>  

* [Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.](#Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.) ⇐ <code>[Shield](#Shield)</code>
  * [new Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.([options])](#new_Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request._new)
  * [.init(agent)](#Shield+init)
  * [.evaluate(req, success, fail)](#Shield+evaluate) ⇒ <code>Promise</code>

<a name="new_Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request._new"></a>
### new Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.([options])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.cookieName] | <code>string</code> |  | overrides the cookie name that was retrieved from OpenAM with [PolicyAgent#getServerInfo()](PolicyAgent#getServerInfo()) |
| [options.noRedirect] | <code>boolean</code> |  | if {true}, the agent will not redirect to OpenAM's login page for authentication, only return a 401 response |
| [options.getProfiles] | <code>boolean</code> | <code>false</code> | If {true}, the agent will fetch and cache the user's profile when validating the session |
| [options.passThrough] | <code>boolean</code> | <code>false</code> | If {true}, the shield will not enforce valid sessions. This is useful in conjunction with {getProfiles:true} when a route is public but you want fetch identity information for any logged in users. |

<a name="Shield+init"></a>
### shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it&#x27;s re-validated for
every request..init(agent)
Initializes the shield (used by PolicyAgent#shield()

**Kind**: instance method of <code>[Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it&#x27;s re-validated for
every request.](#Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.)</code>  

| Param | Type |
| --- | --- |
| agent | <code>PolicyAgent</code> | 

<a name="Shield+evaluate"></a>
### shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it&#x27;s re-validated for
every request..evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it&#x27;s re-validated for
every request.](#Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

<a name="Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header."></a>
## Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header. ⇐ <code>[Shield](#Shield)</code>
**Kind**: global class  
**Extends:** <code>[Shield](#Shield)</code>  

* [Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.](#Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.) ⇐ <code>[Shield](#Shield)</code>
  * [new Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.([realm])](#new_Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header._new)
  * [.init(agent)](#Shield+init)
  * [.evaluate(req, success, fail)](#Shield+evaluate) ⇒ <code>Promise</code>

<a name="new_Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header._new"></a>
### new Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.([realm])

| Param | Type | Default |
| --- | --- | --- |
| [realm] | <code>string</code> | <code>&quot;/&quot;</code> | 

**Example**  
```js
curl -H 'Authorization Bearer 2dcaac7a-8ce1-4e62-8b3a-0d0b9949cc98' http://app.example.com:8080/mobile
```
<a name="Shield+init"></a>
### shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM&#x27;s /oauth2/tokeninfo service. The access_token must be sent in an Authorization header..init(agent)
Initializes the shield (used by PolicyAgent#shield()

**Kind**: instance method of <code>[Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM&#x27;s /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.](#Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.)</code>  

| Param | Type |
| --- | --- |
| agent | <code>PolicyAgent</code> | 

<a name="Shield+evaluate"></a>
### shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM&#x27;s /oauth2/tokeninfo service. The access_token must be sent in an Authorization header..evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM&#x27;s /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.](#Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

<a name="Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created."></a>
## Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created. ⇐ <code>[Shield](#Shield)</code>
**Kind**: global class  
**Extends:** <code>[Shield](#Shield)</code>  

* [Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.](#Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.) ⇐ <code>[Shield](#Shield)</code>
  * [new Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.([options])](#new_Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created._new)
  * [.init(agent)](#Shield+init)
  * [.evaluate(req, success, fail)](#Shield+evaluate) ⇒ <code>Promise</code>

<a name="new_Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created._new"></a>
### new Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.([options])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.realm] | <code>string</code> | <code>&quot;/&quot;</code> | Name of the realm in OpenAM to which the suer should be authenticated |
| [options.service] | <code>string</code> |  | Name of the service (i.e. chain) used for authentication |
| [options.module] | <code>string</code> |  | Name of the module used for authentication (overrides {service}) |

<a name="Shield+init"></a>
### shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created..init(agent)
Initializes the shield (used by PolicyAgent#shield()

**Kind**: instance method of <code>[Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.](#Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.)</code>  

| Param | Type |
| --- | --- |
| agent | <code>PolicyAgent</code> | 

<a name="Shield+evaluate"></a>
### shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created..evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.](#Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

<a name="Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield"></a>
## Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield ⇐ <code>[Shield](#Shield)</code>
**Kind**: global class  
**Extends:** <code>[Shield](#Shield)</code>  

* [Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield](#Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield) ⇐ <code>[Shield](#Shield)</code>
  * [new Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield([applicationName])](#new_Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield_new)
  * [.init(agent)](#Shield+init)
  * [.evaluate(req, success, fail)](#Shield+evaluate) ⇒ <code>Promise</code>

<a name="new_Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield_new"></a>
### new Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield([applicationName])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [applicationName] | <code>string</code> | <code>&quot;iPlanetAMWebAgentService&quot;</code> | Name of the entitlement application in OpenAM |

**Example**  
```js
var cookieShield = new openam.CookieShield();
var policyShield = new openam.PolicyShield('my-app');

app.use('/some/protected/route', agent.shield(cookieShield), agent.shield(policyShield), function (req, res, next) {
   // your route handler code here
});
```
<a name="Shield+init"></a>
### shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield.init(agent)
Initializes the shield (used by PolicyAgent#shield()

**Kind**: instance method of <code>[Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield](#Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield)</code>  

| Param | Type |
| --- | --- |
| agent | <code>PolicyAgent</code> | 

<a name="Shield+evaluate"></a>
### shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield.evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield](#Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

