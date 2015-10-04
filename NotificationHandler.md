Handles notification related features. Used internally by [PolicyAgent](PolicyAgent). 

### router
An instance of `express.Router`. It can be used as a middleware for your express application. It adds a single route:
`/agent/notifications` which can be used to receive notifications from OpenAM. When a notification is received, its
contents will be parsed and handled by one of the handler functions.
 
### sessionNotification()
Notification handler for session notifications. When a session notification is received, it will emit a `session` event.
CookieShield instances listen on this event to delete any destroyed cookies from the agent's session cache. 

```javascript
app.use(agent.notifications.router);
agent.notifications.on('session', function (session) {
    console.log('server - session changed: %s', JSON.stringify(session));
});
```

(more notification handlers are coming soon...)