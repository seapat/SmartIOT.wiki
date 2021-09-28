To run the backend http(s) server make sure you got atleast Node.js v13.9.0 installed. You can get the latest version from here: [node.js](https://nodejs.org/en/ )

After you cloned the repository navigate to `/backend/http\ server/smartiotbackend/`. Now run `npm install`. All dependencies will now be installed automatically. To start the server you now simply run:

node bin/www` and the backend gets started at [localhost:3000](http://localhost:3000). To make it accessible in production you can e.g. use a NGINX reverse proxy (nginx proxy_pass) like this:

```server
{
  server_name teamprojekt.layerreiss.com;



  location /
  {
    proxy_pass http://localhost:3000/;

  }





    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/teamprojekt.layerreiss.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/teamprojekt.layerreiss.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server
{
    if ($host = teamprojekt.layerreiss.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


  server_name teamprojekt.layerreiss.com;
    listen 80;
    return 404; # managed by Certbot


}```