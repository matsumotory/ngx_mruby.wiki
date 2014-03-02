## Writing Hooks by a Directive
### Set file path
```nginx
location /hello {
    mruby_content_handler /path/to/hello.rb;
}
```
### Set file path and code cached
```nginx
location /hello {
    mruby_content_handler /path/to/hello.rb cache;
}
```
### Set inline code and code cached
```nginx
location /hello {
    mruby_content_handler_code '
        Apache.rputs "hello"
        Apache.echo "world!"
    ';
}
```
### mruby_set or mruby_set_code
These directives are only wrote like following:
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
## Directives
Derective                    |Hook Phase               |Description
-----------------------------|----------------------------|---------------------
mruby_init |init main configuration phase|write file path in ngxin.conf 
mruby_init_code|init main configuration phase|write inline Ruby code in nginx.conf
mruby_add_handler|create location configuration phase|
mruby_post_read_handler|NGX_HTTP_POST_READ_PHASE|write file path in ngxin.conf 
mruby_post_read_handler_code|NGX_HTTP_POST_READ_PHASE|write inline Ruby code in nginx.conf
mruby_server_rewrite_handler|NGX_HTTP_SERVER_REWRITE_PHASE|write file path in ngxin.conf 
mruby_server_rewrite_handler_code|NGX_HTTP_SERVER_REWRITE_PHASE|write inline Ruby code in nginx.conf
mruby_rewrite_handler|NGX_HTTP_REWRITE_PHASE|write file path in ngxin.conf 
mruby_rewrite_handler_code|NGX_HTTP_REWRITE_PHASE|write inline Ruby code in nginx.conf
mruby_access_handler|NGX_HTTP_ACCESS_PHASE|write file path in ngxin.conf 
mruby_access_handler_code|NGX_HTTP_ACCESS_PHASE|write inline Ruby code in nginx.conf
mruby_content_handler|NGX_HTTP_CONTENT_PHASE|write file path in ngxin.conf 
mruby_content_handler_code|NGX_HTTP_CONTENT_PHASE|write inline Ruby code in nginx.conf
mruby_log_handler|NGX_HTTP_LOG_PHASE|write file path in ngxin.conf 
mruby_log_handler_code|NGX_HTTP_LOG_PHASE|write inline Ruby code in nginx.conf
mruby_set|NGX_HTTP_{REWRITE,SERVER_REWRITE}_PHASE|write file path in ngxin.conf 
mruby_set_code|NGX_HTTP_{REWRITE,SERVER_REWRITE}_PHASE|write inline Ruby code in nginx.conf
mruby_header_filter|output filter phase|write file path in ngxin.conf 
mruby_header_filter_code|output filter phase|write inline Ruby code in nginx.conf
mruby_body_filter|output filter phase|write file path in ngxin.conf 
mruby_body_filter_code|output filter phase|write inline Ruby code in nginx.conf
