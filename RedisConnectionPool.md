Use the [RedisConnectionPool](http://darkphoenixs.org/connection-pool-client/doc/latest/index.html?org/darkphoenixs/pool/redis/RedisConnectionPool.html) need instantiate `PoolConfig` and `Properties`

For example, the following 
```java
		/* poolConfig */
		PoolConfig config = new PoolConfig();
		config.setMaxTotal(20);
		config.setMaxIdle(5);
		config.setMaxWaitMillis(1000);
		config.setTestOnBorrow(true);

		/* properties */
		Properties props = new Properties();
		props.setProperty("address", "localhost:6379");
		props.setProperty("connectionTimeout", "2000");
		props.setProperty("soTimeout", "2000");
		props.setProperty("clientName", "Your client name");
		
		/* connection pool */
		RedisConnectionPool pool = new RedisConnectionPool(config, props);
		
		/* pool getConnection */
		Jedis jedis = pool.getConnection();
			
		...
		
		/* pool returnConnection */
		pool.returnConnection(jedis);
```

_Also provides Master-Slave pool see [RedisSentinelConnPool](http://darkphoenixs.org/connection-pool-client/doc/latest/index.html?org/darkphoenixs/pool/redis/RedisSentinelConnPool.html), Sharded pool see [RedisShardedConnPool](http://darkphoenixs.org/connection-pool-client/doc/latest/index.html?org/darkphoenixs/pool/redis/RedisShardedConnPool.html), Cluster pool see [RedisClusterConnPool](http://www.darkphoenixs.org/connection-pool-client/doc/latest/index.html?org/darkphoenixs/pool/redis/RedisClusterConnPool.html), more configs see the [Configuration wiki](https://github.com/DarkPhoenixs/connection-pool-client/wiki/Configuration#redisconfig)._