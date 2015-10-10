## Classes
<dl>
<dt><a href="#Shield">Shield</a></dt>
<dd></dd>
<dt><a href="#CookieShield">CookieShield</a></dt>
<dd></dd>
<dt><a href="#OAuth2Shield">OAuth2Shield</a></dt>
<dd></dd>
<dt><a href="#BasicAuthShield">BasicAuthShield</a></dt>
<dd></dd>
<dt><a href="#PolicyShield">PolicyShield</a></dt>
<dd></dd>
</dl>
<a name="Shield"></a>
## *Shield*
**Kind**: global abstract class  

* *[Shield](#Shield)*
  * *[new Shield()](#new_Shield_new)*
  * *[.init(agent)](#Shield+init)*
  * *[.evaluate(req, success, fail)](#Shield+evaluate) ⇒ <code>Promise</code>*

<a name="new_Shield_new"></a>
### *new Shield()*
Abstract Shield class

**Example**  
```js
var util = require('util'),
openamAgent = require('openam-agent');

function MyShield(options) {
   this.options = options;
}

util.inherits(MyShield, Shield);

MyShield.prototype.evaluate = function (req, success, fail) {
   var sessionKey, sessionData;
   if (this.options.foo) {
       // do something
       sessionKey = 'foo';
       sessionData = 'bar';
       success(sessionKey, sessionData);
   } else {
       // failure
       fail(401, 'Unauthorized', 'Missing Foo...');
   }
};

// including it in the express app

app.use(agent.shield(new MyShield({foo: 'bar'})));
```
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

<a name="CookieShield"></a>
## CookieShield
**Kind**: global class  

* [CookieShield](#CookieShield)
  * [new CookieShield([options])](#new_CookieShield_new)
  * [.evaluate(req, success, fail)](#CookieShield+evaluate) ⇒ <code>Promise</code>

<a name="new_CookieShield_new"></a>
### new CookieShield([options])
Shield implementation for validating session cookies. This shield checks if the request contains a session cookie
and validates it against OpenAM. The session is cached if notifications are enabled, otherwise it's re-validated for
every request.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.cookieName] | <code>string</code> |  | overrides the cookie name that was retrieved from OpenAM with [PolicyAgent#getServerInfo()](PolicyAgent#getServerInfo()) |
| [options.noRedirect] | <code>boolean</code> |  | if {true}, the agent will not redirect to OpenAM's login page for authentication, only return a 401 response |
| [options.getProfiles] | <code>boolean</code> | <code>false</code> | If {true}, the agent will fetch and cache the user's profile when validating the session |
| [options.passThrough] | <code>boolean</code> | <code>false</code> | If {true}, the shield will not enforce valid sessions. This is useful in conjunction with {getProfiles:true} when a route is public but you want fetch identity information for any logged in users. |

<a name="CookieShield+evaluate"></a>
### cookieShield.evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[CookieShield](#CookieShield)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

<a name="OAuth2Shield"></a>
## OAuth2Shield
**Kind**: global class  

* [OAuth2Shield](#OAuth2Shield)
  * [new OAuth2Shield([realm])](#new_OAuth2Shield_new)
  * [.evaluate(req, success, fail)](#OAuth2Shield+evaluate) ⇒ <code>Promise</code>

<a name="new_OAuth2Shield_new"></a>
### new OAuth2Shield([realm])
Shield implementation for enforcing Oauth2 access_tokens. This Shield implementation validates an OAuth2 access_token
issued by OpenAM, using OpenAM's /oauth2/tokeninfo service. The access_token must be sent in an Authorization header.


| Param | Type | Default |
| --- | --- | --- |
| [realm] | <code>string</code> | <code>&quot;/&quot;</code> | 

**Example**  
```js
curl -H 'Authorization Bearer 2dcaac7a-8ce1-4e62-8b3a-0d0b9949cc98' http://app.example.com:8080/mobile
```
<a name="OAuth2Shield+evaluate"></a>
### oAuth2Shield.evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[OAuth2Shield](#OAuth2Shield)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

<a name="BasicAuthShield"></a>
## BasicAuthShield
**Kind**: global class  

* [BasicAuthShield](#BasicAuthShield)
  * [new BasicAuthShield([options])](#new_BasicAuthShield_new)
  * [.evaluate(req, success, fail)](#BasicAuthShield+evaluate) ⇒ <code>Promise</code>

<a name="new_BasicAuthShield_new"></a>
### new BasicAuthShield([options])
Shield implementation for enforcing a basic auth header. The credentials in the Authorization will be sent to OpenAM.
No session will be created.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.realm] | <code>string</code> | <code>&quot;/&quot;</code> | Name of the realm in OpenAM to which the suer should be authenticated |
| [options.service] | <code>string</code> |  | Name of the service (i.e. chain) used for authentication |
| [options.module] | <code>string</code> |  | Name of the module used for authentication (overrides {service}) |

<a name="BasicAuthShield+evaluate"></a>
### basicAuthShield.evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[BasicAuthShield](#BasicAuthShield)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

<a name="PolicyShield"></a>
## PolicyShield
**Kind**: global class  

* [PolicyShield](#PolicyShield)
  * [new PolicyShield([applicationName])](#new_PolicyShield_new)
  * [.evaluate(req, success, fail)](#PolicyShield+evaluate) ⇒ <code>Promise</code>

<a name="new_PolicyShield_new"></a>
### new PolicyShield([applicationName])
Shield implementation for enforcing policy decisions. This shield fetches policy decisions from OpenAM for the
requested path, specified application name and current user. It requires a valid session cookie. Typically used in a
chain with CookieShield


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
<a name="PolicyShield+evaluate"></a>
### policyShield.evaluate(req, success, fail) ⇒ <code>Promise</code>
Main shield logic; override this method. Calls fail() or success().

**Kind**: instance method of <code>[PolicyShield](#PolicyShield)</code>  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 
| success | <code>function</code> | 
| fail | <code>function</code> | 

