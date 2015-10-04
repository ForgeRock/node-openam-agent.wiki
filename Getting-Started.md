Install with npm
----------------

```
npm install openam-agent
```
 
How to use in your Express app
------------------------------

* Create an agent profile in OpenAM (a 2.2 agent profile is enough since we only need a username and password, no server side config).

* Set up the express app and the agent:

```javascript
var express = require('express'),
    openam = require('openam-agent');

var app = express(),
    agent = new openam.PolicyAgent({
        serverUrl: 'http://openam.example.com:8080/openam',
        appUrl: 'http://app.example.com:8080',
        notificationRoute: '/',
        notificationsEnabled: true,
        username: 'my-agent',
        password: 'changeit',
        realm: '/'
    });

app.use(agent.shield(new CookieShield()));
```

The agent can use implementations of the `Shield` class to protect resources. A shield can execute any code and then 
call success() or fail(). The abstract Shield class can be extended to introduce new agent features.