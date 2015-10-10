## Classes
<dl>
<dt><a href="#NotificationHandler">NotificationHandler</a></dt>
<dd></dd>
</dl>
## Events
<dl>
<dt><a href="#event_session A session was updated">"session A session was updated" (notificationSet)</a></dt>
<dd><p>Parses notifications in a notification set and emits a &#39;session&#39; event for each. CookieShield instances listen
on this event to delete any destroyed cookies from the agent&#39;s session cache.</p>
</dd>
</dl>
<a name="NotificationHandler"></a>
## NotificationHandler
**Kind**: global class  

* [NotificationHandler](#NotificationHandler)
  * [new NotificationHandler([options])](#new_NotificationHandler_new)
  * [.router](#NotificationHandler+router) : <code>express~Router</code>
  * [.logger](#NotificationHandler+logger) : <code>winston~Logger</code> &#124; <code>Logger</code>

<a name="new_NotificationHandler_new"></a>
### new NotificationHandler([options])
Handles notifications


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.logger] | <code>winston~Logger</code> &#124; <code>Logger</code> | <code>new Logger()</code> | Logger |

<a name="NotificationHandler+router"></a>
### notificationHandler.router : <code>express~Router</code>
A express router for the notification receiver endpoint. It can be used as a middleware for your express
application. It adds a single route: /agent/notifications which can be used to receive notifications from OpenAM.
When a notification is received, its contents will be parsed and handled by one of the handler functions.

**Kind**: instance property of <code>[NotificationHandler](#NotificationHandler)</code>  
**Example**  
```js
var app = require('express')(),
    agent = new (require('openam-agent').PolicyAgent)({...});
    
app.use(agent.notifications)
```
<a name="NotificationHandler+logger"></a>
### notificationHandler.logger : <code>winston~Logger</code> &#124; <code>Logger</code>
Logger

**Kind**: instance property of <code>[NotificationHandler](#NotificationHandler)</code>  
<a name="event_session A session was updated"></a>
## "session A session was updated" (notificationSet)
Parses notifications in a notification set and emits a 'session' event for each. CookieShield instances listen
on this event to delete any destroyed cookies from the agent's session cache.

**Kind**: event emitted  

| Param | Type | Description |
| --- | --- | --- |
| notificationSet | <code>object</code> | OpenAM notification set (parsed XML document) |

**Example**  
```js
app.use(agent.notifications.router);
  agent.notifications.on('session', function (session) {
  console.log('server - session changed: %s', JSON.stringify(session));
});
```
