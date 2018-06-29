### PoolConfig ###
 
The `PoolConfig` is extends `GenericObjectPoolConfig`, more configs please see the [Apidoc](http://darkphoenixs.org/connection-pool-client/doc/latest/index.html?org/darkphoenixs/pool/PoolConfig.html).

#### HbaseConfig ###

The `HbaseConfig` is Hbase properties helper as follow, other configs please see the [Hbase doc](http://hbase.apache.org/book.html#hbase_default_configurations).
```java

	String ZOOKEEPER_QUORUM_PROPERTY = "hbase.zookeeper.quorum";

	String ZOOKEEPER_CLIENTPORT_PROPERTY = "hbase.zookeeper.property.clientPort";

	String MASTER_PROPERTY = "hbase.master";

	String ROOTDIR_PROPERTY = "hbase.rootdir";
```

#### KafkaConfig ###

The `KafkaConfig` is Kafka properties helper as follow, other configs please see the [Kafka doc](http://kafka.apache.org/082/documentation.html#producerconfigs).
```java

	String BROKERS_LIST_PROPERTY = "metadata.broker.list";

	String PRODUCER_TYPE_PROPERTY = "producer.type";

	String REQUEST_ACKS_PROPERTY = "request.required.acks";

	String COMPRESSION_CODEC_PROPERTY = "compression.codec";

	String BATCH_NUMBER_PROPERTY = "batch.num.messages";
```

#### RedisConfig ###

The `RedisConfig` is Redis properties helper as follow.
```java

	String ADDRESS_PROPERTY = "address";

	String CONN_TIMEOUT_PROPERTY = "connectionTimeout";

	String SO_TIMEOUT_PROPERTY = "soTimeout";

	String DATABASE_PROPERTY = "database";

	String PASSWORD_PROPERTY = "password";

	String CLIENTNAME_PROPERTY = "clientName";
```

#### JdbcConfig ###

The `JdbcConfig` is Jdbc properties helper as follow.
```java

	String DRIVER_CLASS_PROPERTY = "driverClass";

	String JDBC_URL_PROPERTY = "jdbcUrl";

	String JDBC_USERNAME_PROPERTY = "username";

	String JDBC_PASSWORD_PROPERTY = "password";
```

#### SocketConfig ###

The `SocketConfig` is Socket properties helper as follow.
```java

	String ADDRESS_PROPERTY = "address";

	String RECE_BUFFERSIZE_PROPERTY = "receiveBufferSize";

	String SEND_BUFFERSIZE_PROPERTY = "sendBufferSize";

	String CONN_TIMEOUT_PROPERTY = "connectionTimeout";

	String SO_TIMEOUT_PROPERTY = "soTimeout";

	String LINGER_PROPERTY = "linger";

	String KEEPALIVE_PROPERTY = "keepAlive";

	String TCPNODELAY_PROPERTY = "tcpNoDelay";

	String PERFORMANCE_PROPERTY = "performance";
```

#### HttpConfig ###

The `HttpConfig` is Http properties helper as follow.
```java

    String PROXY_HOST_PROPERTY = "proxyHost";

    String PROXY_PORT_PROPERTY = "proxyPort";

    String HTTP_URL_PROPERTY = "httpUrl";

    String HTTP_METHOD_PROPERTY = "httpMethod";

    String CONNECT_TIMEOUT_PROPERTY = "connectTimeout";

    String READ_TIMEOUT_PROPERTY = "readTimeout";

    String HTTP_HEADER_PROPERTY = "httpHeader";
```
