# Use Case
- [Hello World](https://github.com/matsumoto-r/ngx_mruby/wiki/Use-Case#wiki-hello-world)

## Hello world
#### /path/to/hello.rb
```ruby
Nginx.echo "Hello World"
```

#### nginx.conf
```nginx
location /hello {
    mruby_content_handler /path/to/hello.rb;
}
```

#### Access
```bash
$ curl http://127.0.0.1/hello
Hello World
```
