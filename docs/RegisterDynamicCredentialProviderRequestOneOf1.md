# RegisterDynamicCredentialProviderRequestOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **ProviderType** |  (enum: redis) | 
**address** | **String** | Redis host and port. Must match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. | 
**username** | **String** | Redis administrative ACL username. | 
**password** | **String** | Redis administrative ACL password; encrypted at rest and never returned. | 
**database** | Option<**i32**> |  | [optional][default to 0]
**tls** | Option<**bool**> |  | [optional][default to true]
**key_prefix** | **String** | Every issued Redis ACL user is restricted to keys beginning with this prefix. | 
**commands** | Option<**HashSet<Commands>**> |  (enum: get, set, del, exists, expire, ttl, incr, decr, hget, hset, hdel, lrange, lpush, rpush, sadd, srem, smembers, zadd, zrange, zrem, mget, mset) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


