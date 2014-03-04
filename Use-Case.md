# Use Case
- [Hello World](https://github.com/matsumoto-r/ngx_mruby/wiki/Use-Case#wiki-hello-world)
- [Reverse Proxy](https://github.com/matsumoto-r/ngx_mruby/wiki/Use-Case#wiki-reverse-proxy)

## Hello world
#### /path/to/hello.rb
```ruby
Nginx.echo "Hello World"
```

#### nginx.conf
```nginx
server {
  location /hello {
    mruby_content_handler /path/to/hello.rb;
  }
}
```

#### Access
```bash
$ curl http://127.0.0.1/hello
Hello World
```

## Reverse Proxy
#### /path/to/proxy.rb
```ruby
backends = [
  "127.0.0.1:8001",
  "127.0.0.1:8002",
  "127.0.0.1:8003",
]
# write algorism for selecting backend
backends[rand(backends.length)]
```
#### nginx.conf
```nginx
server {
  location /proxy {
    mruby_set $backend /path/to/proxy.rb;
  }
  proxy_pass  http://$backend;
}
```
