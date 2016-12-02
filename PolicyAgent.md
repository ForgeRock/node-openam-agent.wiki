<a name="PolicyAgent"></a>

## PolicyAgent
**Kind**: global class  
**Mixes**: <code>{events~EventEmitter}</code>  

* [PolicyAgent](#PolicyAgent)
    * [new PolicyAgent(options)](#new_PolicyAgent_new)
    * [.options](#PolicyAgent+options) : <code>object</code>
    * [.id](#PolicyAgent+id) : <code>string</code>
    * [.paths](#PolicyAgent+paths) : <code>object</code>
    * [.openAMClient](#PolicyAgent+openAMClient) : <code>\*</code> &#124; <code>OpenAMClient</code>
    * [.logger](#PolicyAgent+logger) : <code>winston~Logger</code> &#124; <code>\*</code>
    * [.sessionCache](#PolicyAgent+sessionCache) : <code>\*</code> &#124; <code>SimpleCache</code>
    * [.serverInfo](#PolicyAgent+serverInfo) : <code>Promise</code>
    * [.agentSession](#PolicyAgent+agentSession) : <code>Promise</code>
    * [.errorTemplate](#PolicyAgent+errorTemplate) : <code>function</code>
    * [.init()](#PolicyAgent+init)
    * [.reRequest(reqFn, attempts, [name])](#PolicyAgent+reRequest) ⇒ <code>Promise</code>
    * [.authenticateAgent()](#PolicyAgent+authenticateAgent) ⇒ <code>Promise</code>
    * [.validateSession(sessionId)](#PolicyAgent+validateSession) ⇒ <code>Promise</code>
    * [.setSessionCookie(res, sessionId)](#PolicyAgent+setSessionCookie)
    * [.getSessionIdFromRequest(req)](#PolicyAgent+getSessionIdFromRequest) ⇒ <code>Promise</code>
    * [.getUserProfile(userId, realm, sessionId)](#PolicyAgent+getUserProfile) ⇒ <code>Promise</code>
    * [.getPolicyDecision(params)](#PolicyAgent+getPolicyDecision) ⇒ <code>Promise</code>
    * [.registerSessionListener(sessionId)](#PolicyAgent+registerSessionListener) ⇒ <code>Promise</code>
    * [.shield(shield)](#PolicyAgent+shield) ⇒ <code>function</code>
    * [.cdsso([path])](#PolicyAgent+cdsso) ⇒ <code>expess~Router</code>
    * [.getSessionIdFromLARES(lares)](#PolicyAgent+getSessionIdFromLARES) ⇒ <code>Promise</code>
    * [.getLoginUrl(req)](#PolicyAgent+getLoginUrl) ⇒ <code>string</code>
    * [.getCDSSOUrl(req)](#PolicyAgent+getCDSSOUrl) ⇒ <code>string</code>
    * [.sessionNotification(notificationSet)](#PolicyAgent+sessionNotification)
    * [.notifications([path])](#PolicyAgent+notifications) ⇒ <code>express~Router</code>

<a name="new_PolicyAgent_new"></a>

### new PolicyAgent(options)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| options | <code>object</code> |  |  |
| options.serverUrl | <code>string</code> |  | The deployment URI of the OpenAM server, e.g. http://openam.example.com:8080/openam |
| options.username | <code>string</code> |  | Agent username (needed for certain operations, e.g. policy decision requests) |
| options.password | <code>string</code> |  | Agent password (needed for certain operations, e.g. policy decision requests) |
| options.realm | <code>string</code> | <code>&quot;/&quot;</code> | Agent realm (needed for certain operations, e.g. policy decision requests) |
| [options.appUrl] | <code>string</code> |  | The root URL of the application, e.g. http://app.example.com:8080 (required for notifications) |
| options.errorPage | <code>function</code> |  | Callback function; If present, the function's return value will be sent as an error page, otherwise the default error template will be used. The function will be called with a context object as the argument. |
| [options.logger] | <code>winston~Logger</code> | <code>new Logger()</code> | A winstonjs logger instance. If undefined, a new Console logger is created. |
| [options.logLevel] | <code>string</code> | <code>&quot;error&quot;</code> | logging level: see winston's documentation; only used when logger is undefined. |
| [options.sessionCache] | <code>Cache</code> |  | Custom session cache object (if undefined, a SimpleCache instance will be created with an expiry time of 5 minutes) |
| [options.openAMClient] | <code>OpenAMClient</code> &#124; <code>\*</code> | <code>new OpenAMClient()</code> | Custom OpenAMClient object (mostly for testing purposes) |

**Example**  
```js
var express = require('express'),
    openamAgent = require('openam-agent')
    MemcachedCache = require('openam-agent-cache-memcached'),
    PolicyAgent = openamAgent.PolicyAgent,
    CookieShield = openamAgent.CookieShield;

var config = {
   serverUrl: 'http://openam.example.com:8080/openam',
   appUrl: 'http://app.example.com:8080',
   notificationRoute: '/',
   notificationsEnabled: true,
   username: 'my-agent',
   password: 'changeit',
   realm: '/',
   logLevel: 'info',
   cache: new MemcachedCache({url: 'localhost:11211', expiresAfterSeconds: 600}),
   errorPage: function (status, message, details) {
       return '<html><body><h1>' + status + ' - '  + message + '</h1></body></html>'
   }
};

var agent = new PolicyAgent(config);
var app = express();

app.use(agent.shield(new CookieShield()));
app.use('/foo/bar/baz', agent.notifications);

app.listen(8080);
```
<a name="PolicyAgent+options"></a>

### policyAgent.options : <code>object</code>
Config options

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+id"></a>

### policyAgent.id : <code>string</code>
Short random ID that lets you differentiate agents in logs, etc.

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+paths"></a>

### policyAgent.paths : <code>object</code>
Built in routes (cdsso, notifications)

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+openAMClient"></a>

### policyAgent.openAMClient : <code>\*</code> &#124; <code>OpenAMClient</code>
OpenAM client used by the agent and its shields

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+logger"></a>

### policyAgent.logger : <code>winston~Logger</code> &#124; <code>\*</code>
Logger

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+sessionCache"></a>

### policyAgent.sessionCache : <code>\*</code> &#124; <code>SimpleCache</code>
Session cache

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+serverInfo"></a>

### policyAgent.serverInfo : <code>Promise</code>
Empty Promise (Server info is loaded when init() is called)

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+agentSession"></a>

### policyAgent.agentSession : <code>Promise</code>
The agent's own OpenAM session. It will only get created when it is needed by some request.

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+errorTemplate"></a>

### policyAgent.errorTemplate : <code>function</code>
Compiled Handlebars error page template

**Kind**: instance property of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+init"></a>

### policyAgent.init()
Initializes the agent (gets server info)

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+reRequest"></a>

### policyAgent.reRequest(reqFn, attempts, [name]) ⇒ <code>Promise</code>
Runs a request-promise type function several times if it fails with a 401 status code;
creates a new agent session before sending the request again

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| reqFn | <code>function</code> | Function that returns a Promise |
| attempts | <code>number</code> | Number of attempts to retry the function; default: 0 (no retries) |
| [name] | <code>string</code> | Name |

<a name="PolicyAgent+authenticateAgent"></a>

### policyAgent.authenticateAgent() ⇒ <code>Promise</code>
Authenticates the policy agent using the credentials in the config object.

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  
<a name="PolicyAgent+validateSession"></a>

### policyAgent.validateSession(sessionId) ⇒ <code>Promise</code>
Validates a given sessionId against OpenAM and adds a session listener if valid.

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| sessionId | <code>string</code> | The client's OpenAM session ID |

<a name="PolicyAgent+setSessionCookie"></a>

### policyAgent.setSessionCookie(res, sessionId)
Sets the session cookie on the response

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| res | <code>http~ServerResponse</code> | Express Response |
| sessionId | <code>string</code> | OpenAM Session ID |

<a name="PolicyAgent+getSessionIdFromRequest"></a>

### policyAgent.getSessionIdFromRequest(req) ⇒ <code>Promise</code>
Gets the session ID from the session cookie in the request

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  
**Returns**: <code>Promise</code> - Session ID  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>http~IncomingMessage</code> | Express Request |

<a name="PolicyAgent+getUserProfile"></a>

### policyAgent.getUserProfile(userId, realm, sessionId) ⇒ <code>Promise</code>
Fetches the user profile for a given username (uid) and saves it to the sessionCache.

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>string</code> | The user's uid |
| realm | <code>string</code> | The user's realm |
| sessionId | <code>string</code> | The user's session ID |

<a name="PolicyAgent+getPolicyDecision"></a>

### policyAgent.getPolicyDecision(params) ⇒ <code>Promise</code>
Gets policy decisions from OpenAM for the req.originalUrl resource and the application name specified in the
agent config (req must be an instance of IncomingRequest).

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| params | <code>object</code> | OpenAM policy request params object |

<a name="PolicyAgent+registerSessionListener"></a>

### policyAgent.registerSessionListener(sessionId) ⇒ <code>Promise</code>
Constructs a RequestSet document containing a AddSessionListener node for sessionId, and sends it to the
SessionService.

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| sessionId | <code>string</code> | The user's session ID |

<a name="PolicyAgent+shield"></a>

### policyAgent.shield(shield) ⇒ <code>function</code>
Initializes the shield and returns an express middleware function that evaluates the shield.

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| shield | <code>Shield</code> | Shield implementation |

**Example**  
```js
var agent = new PolicyAgent(config);
var cookieShield = new CookieShield({getProfiles: true});

// Express
var app = express();
app.use(agent.shield(cookieShield));
app.listen(3000);

// Vanilla Node.js
var server = http.createServer(function (req, res) {
     var middleware = agent.shield(shield);

     if (req.url.match(/some\/path$/) {
         middleware(req, res, function () {
             res.writeHead(200);
             res.write('Hello ' + req.session.data.username);
             res.end();
         });
     }
});
server.listen(3000);
```
<a name="PolicyAgent+cdsso"></a>

### policyAgent.cdsso([path]) ⇒ <code>expess~Router</code>
Expressjs Router factory which handles CDSSO (parses the LARES data and sets the session cookie)

Note that in order for CDSSO to work, you must have the following:
- An agent profile in OpenAM of type "WebAgent" with all alternative app URLs listed in the "Agent Root URL for
CDSSO" (agentRootURL) property
- The cdsso middleware mounted to the express application
- A CookieShield mounted to a path with the cdsso option set to true

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  
**Returns**: <code>expess~Router</code> - Express middleware  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [path] | <code>string</code> | <code>&quot;/agent/cdsso&quot;</code> | The path of the CDSSO endpoint |

**Example**  
```js
var openamAgent = require('openam-agent'),
    agent = new openamAgent.PolicyAgent({...}),
    app = require('express')();

app.use(agent.cdsso('/my/cdsso/path'));
app.get('/', new openamAgent.CookieShield(cdsso: true));
```
<a name="PolicyAgent+getSessionIdFromLARES"></a>

### policyAgent.getSessionIdFromLARES(lares) ⇒ <code>Promise</code>
Parses the LARES response (CDSSO Assertion) and returns the Session ID if valid

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  
**Returns**: <code>Promise</code> - Session ID  

| Param | Type | Description |
| --- | --- | --- |
| lares | <code>string</code> | LARES form parameter |

<a name="PolicyAgent+getLoginUrl"></a>

### policyAgent.getLoginUrl(req) ⇒ <code>string</code>
Returns a regular login URL

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>http~IncomingMessage</code> | Request |

<a name="PolicyAgent+getCDSSOUrl"></a>

### policyAgent.getCDSSOUrl(req) ⇒ <code>string</code>
Returns a CDSSO login URL

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>http~IncomingMessage</code> | Request |

<a name="PolicyAgent+sessionNotification"></a>

### policyAgent.sessionNotification(notificationSet)
Parses notifications in a notification set and emits a 'session' event for each. CookieShield instances listen
on this event to delete any destroyed cookies from the agent's session cache.

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  
**Emits**: <code>event:session</code>  

| Param | Type | Description |
| --- | --- | --- |
| notificationSet | <code>object</code> | OpenAM notification set (parsed XML document) |

<a name="PolicyAgent+notifications"></a>

### policyAgent.notifications([path]) ⇒ <code>express~Router</code>
A express router factory for the notification receiver endpoint. It can be used as a middleware for your express
application. It adds a single route: /agent/notifications which can be used to receive notifications from OpenAM.
When a notification is received, its contents will be parsed and handled by one of the handler functions.

**Kind**: instance method of <code>[PolicyAgent](#PolicyAgent)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [path] | <code>string</code> | <code>&quot;/agent/notifications&quot;</code> | The path of the notification endpoint |

**Example**  
```js
var app = require('express')(),
    agent = require('openam-agent').policyAgent(options);

app.use(agent.notifications('/my/notification/path'));
```
