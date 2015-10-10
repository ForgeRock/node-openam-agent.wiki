<a name="logger"></a>
## logger([level], [id]) ⇒ <code>winston~Logger</code>
Creates a new winston Logger

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [level] | <code>string</code> | <code>&quot;error&quot;</code> | Log level |
| [id] | <code>string</code> |  | An optional ID that gets added to the log message |

**Example**  
```js
var logger = require('openam-agent').logger('info', 'myLogger');
logger.info('hello world!');
```
