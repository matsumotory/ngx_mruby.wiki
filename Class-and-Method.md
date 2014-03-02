# Class for ngx_mruby
## Kernel Class
### Method
#### server_name
get server software name
```ruby
if server_name == "NGINX"
  Server = Nginx
elsif server_name == "Apache" 
  Server = Apache
end
```
## Nginx Class
### Method
#### Nginx.rputs
create response text
```ruby
Nginx.rputs "hello ngx_mruby world!"
```
#### Nginx.echo
create response text which is terminated with a newline
```ruby
Nginx.echo "hello ngx_mruby world!"
```
is equal to
```ruby
Nginx.rputs "hello ngx_mruby world!¥n"
```
#### Nginx.return
return [nginx status code](https://github.com/matsumoto-r/ngx_mruby/wiki/Class-and-Method#wiki-const-for-http-status)
```ruby
return Nginx::HTTP_SERVICE_UNAVAILABLE
```
#### Nginx.send_header
alias ``Nginx.return``
#### Nginx.errlogger
logging to error.log with [log priority](https://github.com/matsumoto-r/ngx_mruby/wiki/Class-and-Method#wiki-const-for-log)
```ruby
Nginx.errlogger Nginx::LOG_ERR, "ngx_mruby error!"
```
error.log example
```
2014/03/03 00:07:09 [error] 37667#0: *2 ngx_mruby error!, client: 192.168.12.9, server: localhost, request: "GET /log-test HTTP/1.1", host: "192.168.12.9:8001"
```
#### Nginx.module_name
```ruby
Nginx.echo Nginx.module_name #=> ngx_mruby
```
#### Nginx.module_version
```ruby
Nginx.echo Nginx.module_version #=> 0.0.1
```
#### Nginx.nginx_version
```ruby
Nginx.echo Nginx.nginx_version #=> 1.4.4
```
#### Nginx.configure
```ruby
Nginx.echo Nginx.configure #=>  --add-module=/home/matsumoto_r/DEV/ngx_mruby --add-module=/home/matsumoto_r/DEV/ngx_mruby/dependence/ngx_devel_kit --prefix=/usr/local/nginx-1.4.4
```
#### Nginx.redirect
normal redirect on mruby_rewrite_handler{,_code} phase
```ruby
Nginx.redirect "http://ngx.mruby.org/", 301
```
internal redirect on mruby_rewrite_handler{,_code} phase
```ruby
Nginx.redirect "/inter-redirect/"
```
#### Nginx.remove_global_variable
```ruby
$a = 1
Nginx.echo global_variables #=> [:$stdout, :$$, :$/, :$stdin, :$?, :$a, :$stderr, :$1, :$2, :$3, :$4, :$5, :$6, :$7, :$8, :$9]
Nginx.remove_global_variable :$a
Nginx.echo global_variables #=> [:$stdout, :$$, :$/, :$stdin, :$?, :$stderr, :$1, :$2, :$3, :$4, :$5, :$6, :$7, :$8, :$9]
```
### Const
#### Const for log
Const|Description
-----|-----------
Nginx::LOG_STDERR|logging stderr
Nginx::LOG_EMERG|logging emergency priority
Nginx::LOG_ALERT|logging alert priority
Nginx::LOG_CRIT|logging critical priority
Nginx::LOG_ERR|logging error priority
Nginx::LOG_WARN|logging warning priority
Nginx::LOG_NOTICE|logging notice priority
Nginx::LOG_INFO|information log
Nginx::LOG_DEBUG|debug log
#### Const for HTTP status
Const|Description
-----|-----------
Nginx::OK|
Nginx::ERROR|
Nginx::AGAIN|
Nginx::BUSY|
Nginx::DONE|
Nginx::DECLINED|
Nginx::ABORT|
Nginx::HTTP_OK|
Nginx::HTTP_CREATED|
Nginx::HTTP_ACCEPTED|
Nginx::HTTP_NO_CONTENT|
Nginx::HTTP_SPECIAL_RESPONSE|
Nginx::HTTP_MOVED_PERMANENTLY|
Nginx::HTTP_MOVED_TEMPORARILY|
Nginx::HTTP_SEE_OTHER|
Nginx::HTTP_NOT_MODIFIED|
Nginx::HTTP_TEMPORARY_REDIRECT|
Nginx::HTTP_BAD_REQUEST|
Nginx::HTTP_UNAUTHORIZED|
Nginx::HTTP_FORBIDDEN|
Nginx::HTTP_NOT_FOUND|
Nginx::HTTP_NOT_ALLOWED|
Nginx::HTTP_REQUEST_TIME_OUT|
Nginx::HTTP_CONFLICT|
Nginx::HTTP_LENGTH_REQUIRED|
Nginx::HTTP_PRECONDITION_FAILED|
Nginx::HTTP_REQUEST_ENTITY_TOO_LARGE|
Nginx::HTTP_REQUEST_URI_TOO_LARGE|
Nginx::HTTP_UNSUPPORTED_MEDIA_TYPE|
Nginx::HTTP_RANGE_NOT_SATISFIABLE|
Nginx::HTTP_CLOSE|
Nginx::HTTP_NGINX_CODES|
Nginx::HTTP_REQUEST_HEADER_TOO_LARGE|
Nginx::HTTPS_CERT_ERROR|
Nginx::HTTPS_NO_CERT|
Nginx::HTTP_TO_HTTPS|
Nginx::HTTP_CLIENT_CLOSED_REQUEST|
Nginx::HTTP_INTERNAL_SERVER_ERROR|
Nginx::HTTP_NOT_IMPLEMENTED|
Nginx::HTTP_BAD_GATEWAY|
Nginx::HTTP_SERVICE_UNAVAILABLE|
Nginx::HTTP_GATEWAY_TIME_OUT|
Nginx::HTTP_INSUFFICIENT_STORAGE|

## Nginx::Request Class
### Method
#### Nginx::Request#content_type=
#### Nginx::Request#content_type
#### Nginx::Request#request_line
#### Nginx::Request#request_line=
#### Nginx::Request#uri
#### Nginx::Request#uri=
#### Nginx::Request#unparsed_uri
#### Nginx::Request#unparsed_uri=
#### Nginx::Request#method
#### Nginx::Request#method=
#### Nginx::Request#protocol
#### Nginx::Request#protocol=
#### Nginx::Request#args
#### Nginx::Request#args=
#### Nginx::Request#var
#### Nginx::Request#headers_in[]
#### Nginx::Request#headers_in[]=
#### Nginx::Request#headers_in.all
#### Nginx::Request#headers_out[]
#### Nginx::Request#headers_out[]=
#### Nginx::Request#headers_out.all
#### Nginx::Request#hostname
#### Nginx::Request#filename
#### Nginx::Request#user
## Nginx::Server Class
### Method
#### Nginx::Server#document_root
#### Nginx::Server#path
#### Nginx::Server#realpath_root
## Nginx::Connection Class
### Method
#### Nginx::Connection#remote_ip
#### Nginx::Connection#remote_port
#### Nginx::Connection#local_ip
#### Nginx::Connection#local_port
## Nginx::Var Class
### Method
#### Nginx::Var#method_missing
get nginx variables
```ruby
v = Nginx::Var
Apache.echo "$http_host core variable is #{v.http_host}"
```
#### Nginx::Var#set
set nginx variables
```ruby
# in nginx.conf
# location /proxy {
#     proxy_pass http://$backend;
# }

v = Nginx::Var
v.set "backend", "http://192.168.0.9/"
```
##### refs: nginx core variables
variables| | | |
---------|---------------|------------|--------
http_host|http_user_agent|http_referer|http_via
http_x_forwarded_for|http_cookie|content_length|content_type
host|binary_remote_addr|remote_addr|remote_port
server_addr|server_port|server_protocol|scheme
https|request_uri|uri|document_uri
request|document_root|realpath_root|query_string
args|is_args|request_filename|server_name
request_method|remote_user|bytes_sent|body_bytes_sent
pipe|request_completion|request_body|request_body_file
request_length|request_time|status|sent_http_content_type
sent_http_content_length|sent_http_location|sent_http_last_modified|sent_http_connection
sent_http_keep_alive|sent_http_transfer_encoding|sent_http_cache_control|limit_rate
connection|connection_requests|nginx_version|hostname
pid|msec|time_iso8601|time_local
tcpinfo_rtt|tcpinfo_rttvar|tcpinfo_snd_cwnd|tcpinfo_rcv_space

## Nginx::Headers_in Class
### Method
#### Nginx::Headers_in#[]
#### Nginx::Headers_in#[]=
#### Nginx::Headers_in#all
## Nginx::Headers_out Class
### Method
#### Nginx::Headers_out#[]
#### Nginx::Headers_out#[]=
#### Nginx::Headers_out#all