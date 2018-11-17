# Using Nginx and /bazarr/ base url:

    location /bazarr/ {
            proxy_pass              http://127.0.0.1:6767/bazarr/;
            proxy_set_header        X-Real-IP               $remote_addr;
            proxy_set_header        Host                    $http_host;
            proxy_set_header        X-Forwarded-For         $proxy_add_x_forwarded_for;
            proxy_set_header        X-Forwarded-Proto       $scheme;
            proxy_redirect off;
    }

# Using Apache 2.3.12 or greater and /bazarr/ base url:
Apache 2.3.12or greater is required to support `AllowEncodedSlashes NoDecode` which is required for Sonarr/Radarr config testing.

    <IfModule mod_ssl.c>
    <VirtualHost *:443>
        ServerName localhost
        ProxyPass "/bazarr/ "http://127.0.0.1:6767/bazarr/"
        ProxyPassReverse "/bazarr/" "http://127.0.0.1:6767/bazarr/"
        AllowEncodedSlashes NoDecode
        ServerAdmin webmaster@localhost