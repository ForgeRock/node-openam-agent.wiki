## Classes
<dl>
<dt><a href="#Cache">Cache</a></dt>
<dd></dd>
<dt><a href="#SimpleCache">SimpleCache</a></dt>
<dd></dd>
<dt><a href="#MongoCache">MongoCache</a></dt>
<dd></dd>
<dt><a href="#MemcachedCache">MemcachedCache</a></dt>
<dd></dd>
</dl>
<a name="Cache"></a>
## Cache
**Kind**: global class  

* [Cache](#Cache)
  * [new Cache()](#new_Cache_new)
  * [.get(key)](#Cache+get) ⇒ <code>Promise</code>
  * [.put(key, value)](#Cache+put) ⇒ <code>Promise</code>
  * [.remove(key)](#Cache+remove) ⇒ <code>Promise</code>

<a name="new_Cache_new"></a>
### new Cache()
Abstract Cache class

<a name="Cache+get"></a>
### cache.get(key) ⇒ <code>Promise</code>
Get a single cached item
If the entry is not found, reject

**Kind**: instance method of <code>[Cache](#Cache)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="Cache+put"></a>
### cache.put(key, value) ⇒ <code>Promise</code>
Store (upsert) a single cached item

**Kind**: instance method of <code>[Cache](#Cache)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 
| value | <code>string</code> | 

<a name="Cache+remove"></a>
### cache.remove(key) ⇒ <code>Promise</code>
Remove a single cached item

**Kind**: instance method of <code>[Cache](#Cache)</code>  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="SimpleCache"></a>
## SimpleCache
**Kind**: global class  
<a name="new_SimpleCache_new"></a>
### new SimpleCache()
Cache implementation that stores entries in an object in memory (not efficient for large caches)


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options.expireAfterSeconds] | <code>number</code> | <code>60</code> | Expiration time in seconds (set to 0 to never expire) |

<a name="MongoCache"></a>
## MongoCache
**Kind**: global class  
**Todo**

- [ ] move to separate module

<a name="new_MongoCache_new"></a>
### new MongoCache()
Cache implementation for MongoDB


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options.url] | <code>string</code> | <code>&quot;http://localhost/openam-agent&quot;</code> | MongoDB URL |
| [options.expireAfterSeconds] | <code>number</code> | <code>60</code> | Expiration time in seconds |
| [options.collectionName] | <code>string</code> | <code>&quot;agentcache&quot;</code> | MongoDB collection name |

<a name="MemcachedCache"></a>
## MemcachedCache
**Kind**: global class  
**Todo**

- [ ] move to separate module

<a name="new_MemcachedCache_new"></a>
### new MemcachedCache()
Cache implementation for memcached


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options.url] | <code>string</code> | <code>&quot;http://localhost/11211&quot;</code> | memcached URL |
| [options.expireAfterSeconds] | <code>number</code> | <code>60</code> | Expiration time in seconds |
