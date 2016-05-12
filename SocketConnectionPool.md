Use the [SocketConnectionPool](https://github.com/darkphoenixs/connection-pool-client/blob/master/src/main/java/org/darkphoenixs/pool/socket/SocketConnectionPool.java) need instantiate `PoolConfig` and `Properties`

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
		props.setProperty("address", "localhost:1234");
		props.setProperty("receiveBufferSize", "3072");
		props.setProperty("sendBufferSize", "3072");
		props.setProperty("connectionTimeout", "2000");
		props.setProperty("soTimeout", "2000");

		/* connection pool */
		SocketConnectionPool pool = new SocketConnectionPool(config, props);

		/* pool getConnection */
		Socket socket = pool.getConnection();

		...

		/* pool returnConnection */
		pool.returnConnection(socket);
```