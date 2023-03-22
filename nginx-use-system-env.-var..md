<https://www.baeldung.com/linux/nginx-config-environment-variables>

![image](https://user-images.githubusercontent.com/1638594/226745798-7e64595e-5455-45e0-aa47-454f8e41c97e.png)

```sh
CMD ["/bin/sh" , "-c" , "envsubst '$USER_NAME $PASSWORD $KEY' < /nginx.conf.template > /etc/nginx/nginx.conf && exec nginx -g 'daemon off;'"]
```

`start.sh`

```sh
#!/usr/bin/env bash
export DOLLAR='$'
envsubst < nginx.conf.template > /etc/nginx/nginx.conf
nginx -g "daemon off;"
```

```
proxy_set_header        X-Forwarded-Host ${DOLLAR}host;
```