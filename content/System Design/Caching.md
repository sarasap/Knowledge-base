Temporary storage that keeps recently used data close by

Disk takes about a millisecond, memory takes only nano seconds

Where to Cache:
1. External Caching - Redis/Memcache (own server/component)
2. In process caching - Inside of the process, the fastest. Cons- each application has its own cache, would cause inconsistency.
3. CDN - Servers near the location. Media delivery 
4. Client side caching - within client 

Cache architecture

1. Cache- aside - Check cache, read from DB as fallback, store it in the cache and return to client
2. Write - through - directly writes to cache then synced to DB. Redis/Mem doesnt default do this. Slower write, might not access may items at cache. Also hard to sync the cache and DB
3. Write behind - Write to cache, async flush to DB. use only when immediate consistency is not required.
4. Read through - on a cache miss, the cache itself requests the database.

Cache Eviction Policies
LRU - Evicts items that havent been used recently
LFU - Evicts items that are used least often 
FIFO - Oldest item first removed
TTL - Each cache has expired after a set time . For data that can go stale like api responses


Common Issue

1. Cache Stampede - example- homepage site with 60 seconds to expire in cache, after that it may happen that all the client request at the same time for the homepage leading to a overwhelming load on the database.
   How to prevent - when multiple request to rebuild the same cache, only the first one is considered, rest should wait
   cache warning- instead of waiting for 60 seconds, refresh it in cache.
2. Cache Consistency - cache and database might have different data.
   Common prevent - invalidate on write to the cache 
   Short TTLs or  Brief delay is acceptable.
3. Hot Keys - One cache is overloaded.
   Prevention - Replicate it.
			 In server cache.



