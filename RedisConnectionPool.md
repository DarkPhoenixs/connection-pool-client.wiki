Use the [RedisConnectionPool](https://github.com/darkphoenixs/connection-pool-client/blob/master/src/main/java/org/darkphoenixs/pool/redis/RedisConnectionPool.java) need instantiate `PoolConfig` and `Properties`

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