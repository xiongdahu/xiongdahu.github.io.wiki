---
title: 'jedis-access-redis-server-in-virtualbox'
date: 2016-10-10
tags: 
  - java
  - code
--- 

####笔记本没法使用linux，垃圾显卡问题一直解决不了，在虚拟机中安装了redis，在windows中使用jedis获取redis server。
1. Find `redis.conf` file and comment out the line that reads `bind127.0.0.1`,change to `bind 0.0.0.0`;
2. restart the redis server:  `$./bin/redis-server  ./redis.conf `
3. test in vm local: `$./redis-cli `and then `ping`,if get response "PONG"。success；
4. set the Virtualbox network NAT: Host PORT : 6379,  SubSystem(linux) PORT: 7379;
5. create a maven project and put the redis and junit dependency;
6. code:

```
package angus.jedis;

import org.junit.Before;
import org.junit.Test;
import redis.clients.jedis.Jedis;

public class TestClient {

	private Jedis jedis;

	@Before
	public void setup() {
		 jedis = new Jedis("localhost");
	}

	@Test
	public void testString() {
		jedis.set("kname", "valueeee");
		System.out.println(jedis.get("kname"));
		jedis.mset("name", "angus", "age", "23", "qq", "476777XXX");
		jedis.incr("age"); 
		System.out.println(jedis.get("name") + "-" + jedis.get("age") + "-" + jedis.get("qq"));
	}

}

```

output:

```
valueeee
angus-24-476777XXX
```
7. test in VM local:
```
127.0.0.1:6379> get kname
"valueeee"

```
