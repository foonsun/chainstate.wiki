1、余额排行榜命令，如下为top 1001地址：
```
zrevrange bitcoin_address_balances_chainstate 0 1000 withscores
```
2、如下为查询总余额命令：
```
redis-cli eval "local sum=0 local z=redis.call('ZRANGE', 'bitcoin_address_balances_chainstate', 0, -1, 'WITHSCORES') for i=2, #z, 2 do sum=sum+z[i] end return sum" 1 z
```