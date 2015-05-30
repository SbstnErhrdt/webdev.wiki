## Remove Cache

````
sudo rm -rf /var/ngx_pagespeed_cache/*
````

## Varnish & ngx_pagespeed pagespeed & Wordpress
For running ngx_pagespeed on nginx and varnish use the following configurations.

### Varnish 
```
/* SET THE HOST AND PORT OF WORDPRESS
 * *********************************************************/
backend default {
  .host = "127.0.0.1";
  .port = "8080";
}
 
# SET THE ALLOWED IP OF PURGE REQUESTS
# ##########################################################
acl purge {
  "localhost";
  "162.243.20.190";
}
 
# THE RECV FUNCTION
# ##########################################################
sub vcl_recv {

  set req.http.X-PSA-Blocking-Rewrite = "XXX";

  # For Testing: If you want to test with Varnish passing (not caching) uncomment
  # return( pass );
 
  # FORWARD THE IP OF THE REQUEST
  if (req.restarts == 0) {
    if (req.http.x-forwarded-for) {
      set req.http.X-Forwarded-For =
      req.http.X-Forwarded-For + ", " + client.ip;
    } else {
      set req.http.X-Forwarded-For = client.ip;
    }
  }
 
  # CLEAN UP THE ENCODING HEADER.  
  # SET TO GZIP, DEFLATE, OR REMOVE ENTIRELY.  WITH VARY ACCEPT-ENCODING
  # VARNISH WILL CREATE SEPARATE CACHES FOR EACH
  # DO NOT ACCEPT-ENCODING IMAGES, ZIPPED FILES, AUDIO, ETC.
  # ##########################################################
  if (req.http.Accept-Encoding) {
    if (req.url ~ "\.(jpg|png|gif|gz|tgz|bz2|tbz|mp3|ogg)$") {
      # No point in compressing these
      remove req.http.Accept-Encoding;
    } elsif (req.http.Accept-Encoding ~ "gzip") {
      set req.http.Accept-Encoding = "gzip";
    } elsif (req.http.Accept-Encoding ~ "deflate") {
      set req.http.Accept-Encoding = "deflate";
    } else {
      # unknown algorithm
      remove req.http.Accept-Encoding;
    }
  }
 
  # IF THIS IS A PURGE REQUEST, THEN CHECK THE IPS SET ABOVE
  # BLOCK IF NOT ONE OF THOSE IPS
  # ##########################################################
  if (req.request == "PURGE") {
    if ( !client.ip ~ purge ) {
      error 405 "Not allowed.";
    }
    return (lookup);
  }
 
  # PIPE ALL NON-STANDARD REQUESTS
  # ##########################################################
  if (req.request != "GET" &&
    req.request != "HEAD" &&
    req.request != "PUT" && 
    req.request != "POST" &&
    req.request != "TRACE" &&
    req.request != "OPTIONS" &&
    req.request != "DELETE") {
      return (pipe);
  }
   
  # ONLY CACHE GET AND HEAD REQUESTS
  # ##########################################################
  if (req.request != "GET" && req.request != "HEAD") {
    return (pass);
  }
  
  # OPTIONAL: DO NOT CACHE LOGGED IN USERS (THIS OCCURS IN FETCH TO, EITHER
  # COMMENT OR UNCOMMENT BOTH
  # ##########################################################
  if ( req.http.cookie ~ "wordpress_logged_in" ) {
    return( pass );
  }
  
  # IF THE REQUEST IS NOT FOR A PREVIEW, WP-ADMIN OR WP-LOGIN
  # THEN UNSET THE COOKIES
  # ##########################################################
  if (
    !(req.url ~ "wp-(login|admin)") 
    && !(req.url ~ "&preview=true" ) 
  ){
    unset req.http.cookie;
  }
 
  # IF BASIC AUTH IS ON THEN DO NOT CACHE
  # ##########################################################
  if (req.http.Authorization || req.http.Cookie) {
    return (pass);
  }
 
  # LIST URLS NOT TO BE CACHED
  # USUALLY THIS INCLUDES THE PREVIEW QUERY STRING, A NOCACHE
  # QUERY STRING, AND FILES THAT WILL BE SERVED BY THE CDN
  # SUCH AS IMAGES, CSS, AND JS.  IF YOU ARE NOT USING A CDN 
  # YOU CAN CACHE YOUR STATIC RESOURCES TOO
  # ##########################################################
  if ( 
    req.url ~ "preview" 
    || req.url ~ "nocache"
    || req.url ~ "\.css$"
    || req.url ~ "\.js$"
    || req.url ~ "\.jpg$"
    || req.url ~ "\.jpeg$"
    || req.url ~ "\.gif$"
    || req.url ~ "\.png$" 
  ) {
    return (pass);
  }
  
  # IF YOU GET HERE THEN THIS REQUEST SHOULD BE CACHED
  # ##########################################################
  return (lookup);
}
 
# HIT FUNCTION
# ##########################################################
sub vcl_hit {
  # IF THIS IS A PURGE REQUEST THEN DO THE PURGE
  # ##########################################################
  if (req.request == "PURGE") {
    purge;
    error 200 "Purged.";
  }
  return (deliver);
}
 
# MISS FUNCTION
# ##########################################################
sub vcl_miss {
  if (req.request == "PURGE") {
    purge;
    error 200 "Purged.";
  }
  return (fetch);
}
 
# FETCH FUNCTION
# ##########################################################
sub vcl_fetch {
  # I SET THE VARY TO ACCEPT-ENCODING, THIS OVERRIDES W3TC 
  # TENDANCY TO SET VARY USER-AGENT.  YOU MAY OR MAY NOT WANT
  # TO DO THIS
  # ##########################################################
  set beresp.http.Vary = "Accept-Encoding";
 
  # IF NOT WP-ADMIN THEN UNSET COOKIES AND SET THE AMOUNT OF 
  # TIME THIS PAGE WILL STAY CACHED (TTL)
  # ##########################################################
  if (!(req.url ~ "wp-(login|admin)") && !req.http.cookie ~ "wordpress_logged_in" ) {
    unset beresp.http.set-cookie;
    set beresp.ttl = 1h;
  }
 
  if (beresp.ttl <= 0s ||
    beresp.http.Set-Cookie ||
    beresp.http.Vary == "*") {
      set beresp.ttl = 120 s;
      return (hit_for_pass);
  }
 
  return (deliver);
}
 
# DELIVER FUNCTION
# ##########################################################
sub vcl_deliver {
  # IF THIS PAGE IS ALREADY CACHED THEN RETURN A 'HIT' TEXT 
  # IN THE HEADER (GREAT FOR DEBUGGING)
  # ##########################################################
  if (obj.hits > 0) {
    set resp.http.X-Cache = "HIT";
  # IF THIS IS A MISS RETURN THAT IN THE HEADER
  # ##########################################################
  } else {
    set resp.http.X-Cache = "MISS";
  }
}
```

### Nginx with ngx_pagespeed
```
user  www-data;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    ##
    #ngx_pagespeed module settings
    ##

    pagespeed on;
    pagespeed FileCachePath "/var/cache/ngx_pagespeed/";
    pagespeed EnableFilters combine_css,combine_javascript,collapse_whitespace,inline_css;
    pagespeed BlockingRewriteKey "XXX";

    # Needs to exist and be writable by nginx.  Use tmpfs for best performance.


    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;


	upstream php {
    		server unix:/var/run/php5-fpm.sock;
	}


    server {
        listen       8080;
        server_name  localhost;

        #charset koi8-r;
        #access_log  /var/log/nginx/log/host.access.log  main;


        root   /home/www-data/httpdocs;
        index index.html index.php;

        pagespeed on;
        # Ensure requests for pagespeed optimized resources go to the pagespeed handler
        # and no extraneous headers get set.
        location ~ "\.pagespeed\.([a-z]\.)?[a-z]{2}\.[^.]{10}\.[^.]+" {
                add_header "" "";
        }
        location ~ "^/pagespeed_static/" { }
        location ~ "^/ngx_pagespeed_beacon$" { }

        location ~* \.(?:ico|css|js|gif|jpe?g|woff|png)$ {
        		expires 30d;
        		add_header Pragma public;
        		add_header Cache-Control "public";
    	}    


        # Set TTL to 5min 
   	location / {
	    expires 5m;
            try_files $uri $uri/ /index.php?q=$uri&$args;
        }

        # BEGIN W3TC Page Cache core
        if ($request_method = POST) {
            set $w3tc_rewrite 0;
        }
        if ($query_string != "") {
            set $w3tc_rewrite 0;
        }
        if ($http_cookie ~* "(comment_author|wp\-postpass|w3tc_logged_out|wordpress_logged_in|wptouch_switch_toggle)") {
            set $w3tc_rewrite 0;
        }
        if ($http_cookie ~* "(w3tc_preview)") {
            set $w3tc_rewrite _preview;
        }
        set $w3tc_ssl "";
        if ($scheme = https) {
            set $w3tc_ssl _ssl;
        }
        set $w3tc_enc "";
        if ($http_accept_encoding ~ gzip) {
            set $w3tc_enc _gzip;
        }
        if (!-f "$document_root/wp-content/cache/page_enhanced/$http_host/$request_uri/_index$w3tc_ssl$w3tc_rewrite.html$w3tc_enc") {
          set $w3tc_rewrite 0;
        }
        if ($w3tc_rewrite = 1) {
            rewrite .* "/wp-content/cache/page_enhanced/$http_host/$request_uri/_index$w3tc_ssl$w3tc_rewrite.html$w3tc_enc" last;
        }
        # END W3TC Page Cache core

        # BEGIN W3TC Page Cache cache
        location ~ /wp-content/cache/page_enhanced.*html$ {
            add_header Vary "Accept-Encoding, Cookie";
        }
        location ~ /wp-content/cache/page_enhanced.*gzip$ {
            gzip off;
            types {}
            default_type text/html;
            add_header Vary "Accept-Encoding, Cookie";
            add_header Content-Encoding gzip;
        }
        # END W3TC Page Cache cache        

        # BEGIN W3TC Browser Cache
        gzip on;
        gzip_types text/css text/x-component application/x-javascript application/javascript text/javascript text/x-js text/richtext image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
        # END W3TC Browser Cache

        # PHP
     	location ~* \.php$ {
    	include fastcgi.conf;
            fastcgi_pass php;
            fastcgi_index index.php;
        }


     }

}
``` 