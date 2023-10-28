# usage 

> connect default server

## install 

```bash
npm install -g gwk
```
## start stcp local peer

> stcp01.json

```json
{
    "serverHost": "gank.75cos.com",
    "serverPort": 4443,
    "tunnels": {
        "stcp01": {
            "protocol": "stcp",
            "localIp":"127.0.0.1",
            "localPort": 22,
            "secretKey": "kk12k321l3213"
        }
    }
}
```

> console info

```             
λ ~/github/gank/ gwk -c stcp01.json
Starting gwk client with config: stcp01.json

tunnel list:
stcp01          ok: stcp_left_kk12k321l3213 <=> tcp://127.0.0.1:22
```

## start stcp bind peer

> stcp02.json

```json
{
    "serverHost": "gank.75cos.com",
    "serverPort": 4443,
    "tunnels": {
        "stcp01": {
            "protocol": "stcp",
            "bindPort": 2222,
            "bindIp": "127.0.0.1",
            "secretKey": "kk12k321l3213"
        }
    }
}
```
> console info

```             
λ ~/github/gank/ gwk -c stcp02.json
Starting gwk client with config: stcp02.json

tunnel list:
stcp02          ok: stcp_right_kk12k321l3213 <=> tcp://127.0.0.1:2222 LISTEN
```

## test bind peer port

```sh
sh root@127.0.0.1 -p 2222
```


