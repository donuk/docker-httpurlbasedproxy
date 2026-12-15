Also on dockerhub:

https://hub.docker.com/r/donuk/httpurlbasedproxy

Show dockerhub on http://localhost/docker and duckduckgo on http://localhost/duck

```
docker run -p 80:80 -e PROXY_BACKEND_1=/docker:https://hub.docker.com -e PROXY_BACKEND_2=/duck:https://duckduckgo.com --rm donuk/httpurlbasedproxy
```

WebSockets are forwarded by default. To disable, set `WEBSOCKETS=false` (or `0`/`no`).

## License

The scripts and documentation in this repository are released under the [MIT License](LICENSE). The image also contains software from the [`nginx` base image](https://hub.docker.com/_/nginx) (BSD-2-Clause) and `apache2-utils` (Apache-2.0), which remain under their own licenses.
