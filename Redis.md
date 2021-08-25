# (under constuction)
### Redis란?

Redis는 Remote의 in-memory data sotre 이다.

key-value기반의 noSQL이며, DB cache, Publish/Subscribe messaging system 의 목적으로 많이 사용된다.

In-memory여서 사용되는 예는 매우 많은데 랭킹, 세션 스토어, 스트리밍, Machine Learning 등 다양한 곳에 사용된다.

### Data type
redis 는 key-value 형태의 데이터를 저장소이지만 비단 string뿐 아니라 다양한 데이터를 사용할 수 있다.

문자열(string)

해시(hashes)

리스트(list)

집합(sets)

정렬된 집합(sorted sets)

비트맵(bitmap)

하이퍼로그 로그(hyperloglog)

지리공간 인덱스(geospatial indexes)

스트림(streams)

### Commands
redis에서는 각 data type에 맞는 command를 이용하여 데이터를 저장하거나 갖고 온다.

### Temporary store

```
import redis
import pandas as pd
import pickle
import time

r = redis.StrictRedis(host='localhost', port=6379, db=0)

@app.get("/redis")
async def test_redis():
    my_dict = {"a": ['1', '3'], "b": ['1', '2'], "c": ['2', '4']}
    p_mydict = pickle.dumps(my_dict)
    r.set('mydict',p_mydict,ex=5)

    if r.exists("mydict"):
        read_dict = r.get('mydict')
        get_dic = pickle.loads(read_dict)
        logger.info("get dictionary from redis %s" % str(get_dic))
    else:
        #Add different behavior to do something instead of using redis
        logger.warn("there is no mydict in redis")
        
    time.sleep(10)

    if r.exists("mydict"):
        read_dict = r.get('mydict')
        get_dic = pickle.loads(read_dict)
    else:
        #Add different behavior to do something instead of using redis
        logger.warn("there is no mydict in redis")
    
    return get_dic
```