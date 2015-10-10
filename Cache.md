## Classes
<dl>
<dt><a href="#Cache">Cache</a></dt>
<dd></dd>
<dt><a href="#SimpleCache">SimpleCache</a> ⇐ <code><a href="#Cache">Cache</a></code></dt>
<dd></dd>
<dt><a href="#MongoCache">MongoCache</a> ⇐ <code><a href="#Cache">Cache</a></code></dt>
<dd></dd>
<dt><a href="#MemcachedCache">MemcachedCache</a> ⇐ <code><a href="#Cache">Cache</a></code></dt>
<dd></dd>
<dt><a href="#CouchDBCache">CouchDBCache</a> ⇐ <code><a href="#Cache">Cache</a></code></dt>
<dd></dd>
</dl>
<a name="Cache"></a>
## *Cache*
**Kind**: global abstract class  

* *[Cache](#Cache)*
  * *[new Cache()](#new_Cache_new)*
  * *[.get(key)](#Cache+get) ⇒ <code>Promise</code>*
  * *[.put(key, value)](#Cache+put) ⇒ <code>Promise</code>*
  * *[.remove(key)](#Cache+remove) ⇒ <code>Promise</code>*

<a name="new_Cache_new"></a>
### *new Cache()*
Abstract Cache class

<a name="Cache+get"></a>
### *cache.get(key) ⇒ <code>Promise</code>*
Get a single cached item
If the entry is not found, reject

**Kind**: instance method of <code>[Cache](#Cache)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="Cache+put"></a>
### *cache.put(key, value) ⇒ <code>Promise</code>*
Store a single cached item (overwrites existing)

**Kind**: instance method of <code>[Cache](#Cache)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 
| value | <code>\*</code> | 

<a name="Cache+remove"></a>
### *cache.remove(key) ⇒ <code>Promise</code>*
Remove a single cached item

**Kind**: instance method of <code>[Cache](#Cache)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="SimpleCache"></a>
## SimpleCache ⇐ <code>[Cache](#Cache)</code>
**Kind**: global class  
**Extends:** <code>[Cache](#Cache)</code>  

* [SimpleCache](#SimpleCache) ⇐ <code>[Cache](#Cache)</code>
  * [new SimpleCache([options])](#new_SimpleCache_new)
  * [.get(key)](#SimpleCache+get) ⇒ <code>Promise</code>
  * [.put(key, value)](#SimpleCache+put)
  * [.remove(key)](#SimpleCache+remove) ⇒ <code>Promise</code>

<a name="new_SimpleCache_new"></a>
### new SimpleCache([options])
Cache implementation that stores entries in an object in memory (not efficient for large caches)


| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> | Options |
| [options.expireAfterSeconds] | <code>number</code> | Expiration time in seconds (if undefined, entries won't expire) |

**Example**  
```js
var agent = new PolicyAgent({
  cache: new SimpleCache({expireAfterSeconds: 600}) // cached entries expire after 10 minutes
  ...
})
```
<a name="SimpleCache+get"></a>
### simpleCache.get(key) ⇒ <code>Promise</code>
Get a single cached item
If the entry is not found, reject

**Kind**: instance method of <code>[SimpleCache](#SimpleCache)</code>  
**Overrides:** <code>[get](#Cache+get)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="SimpleCache+put"></a>
### simpleCache.put(key, value)
Store a single cached item (overwrites existing)

**Kind**: instance method of <code>[SimpleCache](#SimpleCache)</code>  
**Overrides:** <code>[put](#Cache+put)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 
| value | <code>\*</code> | 

<a name="SimpleCache+remove"></a>
### simpleCache.remove(key) ⇒ <code>Promise</code>
Remove a single cached item

**Kind**: instance method of <code>[SimpleCache](#SimpleCache)</code>  
**Overrides:** <code>[remove](#Cache+remove)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="MongoCache"></a>
## MongoCache ⇐ <code>[Cache](#Cache)</code>
**Kind**: global class  
**Extends:** <code>[Cache](#Cache)</code>  
**Todo**

- [ ] move to separate module


* [MongoCache](#MongoCache) ⇐ <code>[Cache](#Cache)</code>
  * [new MongoCache([options])](#new_MongoCache_new)
  * [.get(key)](#MongoCache+get) ⇒ <code>Promise</code>
  * [.put(key, value)](#MongoCache+put) ⇒ <code>Promise</code>
  * [.remove(key)](#MongoCache+remove) ⇒ <code>Promise</code>
  * [.close()](#MongoCache+close) ⇒ <code>Promise</code>

<a name="new_MongoCache_new"></a>
### new MongoCache([options])
Cache implementation for MongoDB


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.url] | <code>string</code> | <code>&quot;http://localhost/openam-agent&quot;</code> | MongoDB URL |
| [options.expireAfterSeconds] | <code>number</code> | <code>60</code> | Expiration time in seconds |
| [options.collectionName] | <code>string</code> | <code>&quot;agentcache&quot;</code> | MongoDB collection name |

**Example**  
```js
var mongoCache = new MongoCache({
  url: 'mongodb://db.example.com/mydb',
  expireAfterSeconds: 600,
  collectionName: 'sessions'
});
```
<a name="MongoCache+get"></a>
### mongoCache.get(key) ⇒ <code>Promise</code>
Get a single cached item
If the entry is not found, reject

**Kind**: instance method of <code>[MongoCache](#MongoCache)</code>  
**Overrides:** <code>[get](#Cache+get)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

**Example**  
```js
mongoCache.get('foo').then(function (cached) {
  console.log(cached);
}).catch(function (err) {
  console.error(err);
});
```
<a name="MongoCache+put"></a>
### mongoCache.put(key, value) ⇒ <code>Promise</code>
Store a single cached item (overwrites existing)

**Kind**: instance method of <code>[MongoCache](#MongoCache)</code>  
**Overrides:** <code>[put](#Cache+put)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 
| value | <code>\*</code> | 

**Example**  
```js
mongoCache.put('foo', {bar: 'baz'}).then(function () {
  console.log('foo saved to cache');
}).catch(function (err) {
  console.error(err);
});
```
<a name="MongoCache+remove"></a>
### mongoCache.remove(key) ⇒ <code>Promise</code>
Remove a single cached item

**Kind**: instance method of <code>[MongoCache](#MongoCache)</code>  
**Overrides:** <code>[remove](#Cache+remove)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

**Example**  
```js
mongoCache.remove('foo').then(function () {
  console.log('foo removed from cache');
}).catch(function (err) {
  console.error(err);
});
```
<a name="MongoCache+close"></a>
### mongoCache.close() ⇒ <code>Promise</code>
Closes the database connection

**Kind**: instance method of <code>[MongoCache](#MongoCache)</code>  
**Example**  
```js
mongoCache.close().then(function () {
  console.log('cache closed');
});
```
<a name="MemcachedCache"></a>
## MemcachedCache ⇐ <code>[Cache](#Cache)</code>
**Kind**: global class  
**Extends:** <code>[Cache](#Cache)</code>  
**Todo**

- [ ] move to separate module


* [MemcachedCache](#MemcachedCache) ⇐ <code>[Cache](#Cache)</code>
  * [new MemcachedCache([options])](#new_MemcachedCache_new)
  * [.get(key)](#MemcachedCache+get) ⇒ <code>Promise</code>
  * [.put(key, value)](#MemcachedCache+put) ⇒ <code>Promise</code>
  * [.remove(key)](#MemcachedCache+remove) ⇒ <code>Promise</code>

<a name="new_MemcachedCache_new"></a>
### new MemcachedCache([options])
Cache implementation for memcached


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.url] | <code>string</code> | <code>&quot;http://localhost/11211&quot;</code> | memcached URL |
| [options.expireAfterSeconds] | <code>number</code> | <code>60</code> | Expiration time in seconds |

**Example**  
```js
var memcachedCache = new MemcachedCache({
  url: 'cache.example.com:11211',
  expireAfterSeconds: 600
});
```
<a name="MemcachedCache+get"></a>
### memcachedCache.get(key) ⇒ <code>Promise</code>
Get a single cached item
If the entry is not found, reject

**Kind**: instance method of <code>[MemcachedCache](#MemcachedCache)</code>  
**Overrides:** <code>[get](#Cache+get)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

**Example**  
```js
memcachedCache.get('foo').then(function (cached) {
  console.log(cached);
}).catch(function (err) {
  console.error(err);
});
```
<a name="MemcachedCache+put"></a>
### memcachedCache.put(key, value) ⇒ <code>Promise</code>
Store a single cached item (overwrites existing)

**Kind**: instance method of <code>[MemcachedCache](#MemcachedCache)</code>  
**Overrides:** <code>[put](#Cache+put)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 
| value | <code>\*</code> | 

**Example**  
```js
memcachedCache.put('foo', {bar: 'baz'}).then(function () {
  console.log('foo saved to cache');
}).catch(function (err) {
  console.error(err);
});
```
<a name="MemcachedCache+remove"></a>
### memcachedCache.remove(key) ⇒ <code>Promise</code>
Remove a single cached item

**Kind**: instance method of <code>[MemcachedCache](#MemcachedCache)</code>  
**Overrides:** <code>[remove](#Cache+remove)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

**Example**  
```js
memcachedCache.remove('foo').then(function () {
  console.log('foo removed from cache');
}).catch(function (err) {
  console.error(err);
});
```
<a name="CouchDBCache"></a>
## CouchDBCache ⇐ <code>[Cache](#Cache)</code>
**Kind**: global class  
**Extends:** <code>[Cache](#Cache)</code>  
**Todo**

- [ ] move to separate module


* [CouchDBCache](#CouchDBCache) ⇐ <code>[Cache](#Cache)</code>
  * [new CouchDBCache([options])](#new_CouchDBCache_new)
  * [.get(key)](#CouchDBCache+get) ⇒ <code>Promise</code>
  * [.put(key, value)](#CouchDBCache+put) ⇒ <code>Promise</code>
  * [.remove(key)](#CouchDBCache+remove) ⇒ <code>Promise</code>

<a name="new_CouchDBCache_new"></a>
### new CouchDBCache([options])
Cache implementation for CouchDB


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> |  | Options |
| [options.protocol] | <code>string</code> | <code>&quot;http&quot;</code> | CouchDB protocol (http|https) |
| [options.host] | <code>string</code> | <code>&quot;http://localhost&quot;</code> | CouchDB host |
| [options.port] | <code>string</code> | <code>5984</code> | CouchDB port |
| [options.db] | <code>string</code> | <code>&quot;openamagent&quot;</code> | CouchDB database name |
| [options.auth] | <code>object</code> |  | CouchDB auth credentials |
| [options.auth.username] | <code>string</code> |  | CouchDB user name |
| [options.auth.password] | <code>string</code> |  | CouchDB password |
| [options.expireAfterSeconds] | <code>number</code> | <code>60</code> | Expiration time in seconds |

**Example**  
```js
var couchDBCache = new CouchDBCache({
  host: 'db.example.com',
  port: 5984,
  auth: {
    username: 'admin',
    password: 'secret123'
  },
  expireAfterSeconds: 600
});
```
<a name="CouchDBCache+get"></a>
### couchDBCache.get(key) ⇒ <code>Promise</code>
Get a single cached item
If the entry is not found, reject

**Kind**: instance method of <code>[CouchDBCache](#CouchDBCache)</code>  
**Overrides:** <code>[get](#Cache+get)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

**Example**  
```js
couchDBCache.get('foo').then(function (cached) {
  console.log(cached);
}).catch(function (err) {
  console.error(err);
});
```
<a name="CouchDBCache+put"></a>
### couchDBCache.put(key, value) ⇒ <code>Promise</code>
Store a single cached item (overwrites existing)

**Kind**: instance method of <code>[CouchDBCache](#CouchDBCache)</code>  
**Overrides:** <code>[put](#Cache+put)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 
| value | <code>\*</code> | 

**Example**  
```js
couchDBCache.put('foo', {bar: 'baz'}).then(function () {
  console.log('foo saved to cache');
}).catch(function (err) {
  console.error(err);
});
```
<a name="CouchDBCache+remove"></a>
### couchDBCache.remove(key) ⇒ <code>Promise</code>
Remove a single cached item

**Kind**: instance method of <code>[CouchDBCache](#CouchDBCache)</code>  
**Overrides:** <code>[remove](#Cache+remove)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

**Example**  
```js
couchDBCache.remove('foo').then(function () {
  console.log('foo removed from cache');
}).catch(function (err) {
  console.error(err);
});
```
