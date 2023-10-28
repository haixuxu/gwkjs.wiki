1. install

```sh
npm install -g gwk
```

2. vi server.json

```json
{
    "serverHost": "gank.75cos.com",
    "serverPort": 4443,
    "httpAddr": 8000
}
```

3. start gwkd with pm2

```sh
pm2 start gwkd --name gwkapp --  -c server.json
```

4. config nginx proxy_pass to gwk

```nginx
server{
  listen  80;
  server_name  *.gank.75cos.com gank.75cos.com;
  location / {
	return 302 https://$host$request_uri;
  }

}

server {
  listen  443 ssl;
  ssl_certificate    /root/certs/gank.75cos.com/cert.pem;
  ssl_certificate_key    /root/certs/gank.75cos.com/key.pem;

  ssl_protocols         TLSv1.3 TLSv1.2 TLSv1.1;
  ssl_ciphers           HIGH:!aNULL:!MD5;
  server_name           *.gank.75cos.com gank.75cos.com;
  underscores_in_headers on;
  location / {
	proxy_pass http://127.0.0.1:8000;
	proxy_pass_request_headers on;
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $http_host;
        proxy_set_header Origin "";

        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout 60;
        proxy_read_timeout 600;
        proxy_send_timeout 600;
	    client_max_body_size  10m;
  }
  error_page   500 502 503 504  /50x.html;
  location = /50x.html {
        root   /usr/share/nginx/html;
  }


}
```

