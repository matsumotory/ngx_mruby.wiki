# Class for ngx_mruby
## Kernel Class
### Method
#### server_name
## Nginx Class
### Method
#### Nginx.rputs
#### Nginx.echo
#### Nginx.send_header
#### Nginx.return
#### Nginx.errlogger
#### Nginx.module_name
#### Nginx.module_version
#### Nginx.nginx_version
#### Nginx.configure
#### Nginx.redirect
#### Nginx.remove_global_variable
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
#### Nginx::Var#set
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