``# Reverse proxy config for app server``
``# Based partially on: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-14-04``

``# Civic Seed (port 8000)``
``server {``

    ``listen 80;``

    ``server_name www.civicseed.org civicseed.org;``

    ``# enable gzip``
    ``gzip on;``
    ``gzip_comp_level 6;``
    ``gzip_vary on;``
    ``gzip_min_length  1000;``
    ``gzip_proxied any;``
    ``gzip_buffers 16 8k;``

    ``# we only gzip these mime-types (since there's no use to gzip jpegs)``
    ``gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript;``

    ``location / {``
       ``proxy_pass http://127.0.0.1:8000;``
       ``proxy_http_version 1.1;``

       ``proxy_set_header Upgrade $http_upgrade;``
       ``proxy_set_header Connection 'upgrade';``
       ``proxy_set_header Host $host;``

       ``proxy_cache_bypass $http_upgrade;``
    ``}``

``}``

``# HTTP server at port 80 (elab)``
``server {``

      ``listen 80;``
      ``server_name elab.emerson.edu engagementlab.emerson.edu www.elab.emerson.edu;``
      ``## redirect http to https ##``
     ``rewrite ^ https://$server_name$request_uri? permanent;``

``}``

``# Risk Horizon (port 3000/riskhorizon)``
``server {``

    ``listen 80;``

    ``server_name www.riskhorizon.org riskhorizon.org;``

    ``location / {``
       ``proxy_pass http://127.0.0.1:3000/riskhorizon;``
       ``proxy_http_version 1.1;``

       ``proxy_set_header Upgrade $http_upgrade;``
       ``proxy_set_header Connection 'upgrade';``
       ``proxy_set_header Host elab.emerson.edu;``

       ``proxy_cache_bypass $http_upgrade;``
    ``}``
``}``

``# Civic Media Project (port 3000/projects/civic-media/civic-media-project)``
``server {``

    ``listen 80;``

    ``server_name www.civicmediaproject.com civicmediaproject.com www.civicmediaproject.net civicmediaproject.net;``

    ``location / {``
       ``access_log /var/log/nginx/cmp.access.log;``
       ``proxy_pass http://127.0.0.1:3000/projects/civic-media/civic-media-project;``
       ``proxy_http_version 1.1;``

       ``proxy_set_header Upgrade $http_upgrade;``
       ``proxy_set_header Connection 'upgrade';``
       ``proxy_set_header Host elab.emerson.edu;``

       ``proxy_cache_bypass $http_upgrade;``

    ``}``

    ``# Redirect all asset urls to correct domain``
    ``location ~ ^/(.+) {``
       ``return 301 https://elab.emerson.edu/;``
    ``}``

``}``


``# Engage Lab website (port 3000)``
``server {``

    ``listen 443 ssl;``

    ``# enable gzip``
    ``gzip on;``
    ``gzip_comp_level 6;``
    ``gzip_vary on;``
    ``gzip_min_length  1000;``
    ``gzip_proxied any;``
    ``gzip_buffers 16 8k;``

    ``# we only gzip these mime-types (since there's no use to gzip jpegs)``
    ``gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript;``

    ``ssl_certificate /etc/letsencrypt/live/elab.emerson.edu/fullchain.pem;``
    ``ssl_certificate_key /etc/letsencrypt/live/elab.emerson.edu/privkey.pem;``

    ``ssl_protocols TLSv1 TLSv1.1 TLSv1.2;``
    ``ssl_prefer_server_ciphers on;``
    ``ssl_ciphers 'EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH';``

    ``server_name apps.elab.emerson.edu;``
``location / {``
        ``proxy_pass http://127.0.0.1:3000;``
        ``proxy_http_version 1.1;``

        ``proxy_set_header Upgrade $http_upgrade;``
        ``proxy_set_header Connection 'upgrade';``
        ``proxy_set_header Host $host;``

        ``proxy_cache_bypass $http_upgrade;``

        ``client_max_body_size 500M;``
    ``}``

``}``