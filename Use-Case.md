# Use Case
- [Hello World]()

## Hello world
#### /path/to/hello.rb
```ruby
Nginx.echo "Hello World"
```

#### nginx.conf
```nginx
location /hello {
    mruby_content_handler /usr/local/nginx/html/hello.rb;
}
```

#### Access
```bash
$ curl http://127.0.0.1/hello
Hello World
```
