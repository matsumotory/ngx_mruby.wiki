## Writing Hooks by a Directive
### General
Hook your ruby script each pahses. See [directives](https://github.com/matsumoto-r/ngx_mruby/wiki/Directives#wiki-directives).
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
        Nginx.rputs "hello"
        Nginx.echo "world!"
    ';
}
```
### Others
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
#### mruby_init, mruby_init_code, mruby_init_worker, mruby_exit_worker
write those directives on __http{}__ config
```nginx
http {
  mruby_init /path/to/init.rb;
  mruby_init_worker /path/to/init_worker.rb;
  mruby_exit_worker /path/to/exit_worker.rb;
  server {
    location / {
      mruby_content_handler /path/to/handler.rb;
    }
  }
}
```
## Directives
Derective                    |Hook Phase               |Description
-----------------------------|----------------------------|---------------------
mruby_init |init main configuration phase|__[http conf]__ write file path in ngxin.conf 
mruby_init_code|init main configuration phase|__[http conf]__ write inline Ruby code in nginx.conf
mruby_init_worker |init worker process phase|__[http conf]__ write file path in ngxin.conf 
mruby_init_worker_cpde |init worker process phase|__[http conf]__ write inline Ruby code in ngxin.conf 
mruby_exit_worker |exit worker process phase|__[http conf]__ write file path in ngxin.conf 
mruby_exit_worker_cpde |exit worker process phase|__[http conf]__ write inline Ruby code in ngxin.conf 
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
mruby_output_filter|output filter phase|__[location conf]__ write file path in ngxin.conf 
mruby_output_filter_code|output filter phase|__[location conf]__ write inline Ruby code in nginx.conf