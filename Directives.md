## Writing Hooks by a Directive
### General
hook your ruby script each pahses.
#### Set file path
```nginx
location /hello {
    mruby_content_handler /path/to/hello.rb;
}
```
#### Set file path and code cached
```nginx
location /hello {
    mruby_content_handler /path/to/hello.rb cache;
}
```
#### Set inline code and code cached
```nginx
location /hello {
    mruby_content_handler_code '
        Apache.rputs "hello"
        Apache.echo "world!"
    ';
}
```
### Special
#### mruby_set or mruby_set_code
return value from ruby script into nginx variables. These directives are only wrote like following:
```nginx
location /proxy {
    mruby_set $backend /path/to/proxy.rb;
}
```
or
```nginx
location /proxy {
    mruby_set $backend /path/to/proxy.rb cache;
}
```
or
```nginx
location /proxy {
    mruby_set_code $backend '
        backends = [
          "test1.example.com",
          "test2.example.com",
          "test3.example.com",
        ]
        backends[rand(backends.length)]
   ';
}
```
#### mruby_add_handler
run a request file on mruby VM. This directive is only wrote like following:
```nginx
location ~ \.rb$ {
    mruby_add_handler on;
}
```
## Directives
Derective                    |Hook Phase               |Description
-----------------------------|----------------------------|---------------------
mruby_init |init main configuration phase|__[http conf]__ write file path in ngxin.conf 
mruby_init_code|init main configuration phase|__[http conf]__ write inline Ruby code in nginx.conf
mruby_add_handler|create location configuration phase|__[location conf]__  
mruby_post_read_handler|NGX_HTTP_POST_READ_PHASE|__[location conf]__  write file path in ngxin.conf 
mruby_post_read_handler_code|NGX_HTTP_POST_READ_PHASE|__[location conf]__  write inline Ruby code in nginx.conf
mruby_server_rewrite_handler|NGX_HTTP_SERVER_REWRITE_PHASE|__[location conf]__  write file path in ngxin.conf 
mruby_server_rewrite_handler_code|NGX_HTTP_SERVER_REWRITE_PHASE|__[location conf]__  write inline Ruby code in nginx.conf
mruby_rewrite_handler|NGX_HTTP_REWRITE_PHASE|__[location conf]__ write file path in ngxin.conf 
mruby_rewrite_handler_code|NGX_HTTP_REWRITE_PHASE|__[location conf]__ write inline Ruby code in nginx.conf
mruby_access_handler|NGX_HTTP_ACCESS_PHASE|__[location conf]__ write file path in ngxin.conf 
mruby_access_handler_code|NGX_HTTP_ACCESS_PHASE|__[location conf]__ write inline Ruby code in nginx.conf
mruby_content_handler|NGX_HTTP_CONTENT_PHASE|__[location conf]__ write file path in ngxin.conf 
mruby_content_handler_code|NGX_HTTP_CONTENT_PHASE|__[location conf]__ write inline Ruby code in nginx.conf
mruby_log_handler|NGX_HTTP_LOG_PHASE|__[location conf]__ write file path in ngxin.conf 
mruby_log_handler_code|NGX_HTTP_LOG_PHASE|__[location conf]__ write inline Ruby code in nginx.conf
mruby_set|NGX_HTTP_{REWRITE,SERVER_REWRITE}_PHASE|__[location conf]__ write file path in ngxin.conf 
mruby_set_code|NGX_HTTP_{REWRITE,SERVER_REWRITE}_PHASE|__[location conf]__ write inline Ruby code in nginx.conf
mruby_header_filter|output filter phase|__[location conf]__ write file path in ngxin.conf 
mruby_header_filter_code|output filter phase|__[location conf]__ write inline Ruby code in nginx.conf
mruby_body_filter|output filter phase|__[location conf]__ write file path in ngxin.conf 
mruby_body_filter_code|output filter phase|__[location conf]__ write inline Ruby code in nginx.conf
