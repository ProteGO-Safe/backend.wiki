As we mentioned in [Use-Case](#Use-Case) section you need Infermedica's credentials to authenticate to their API server. We also use TLSv1.2 certificates with cloudflare as our CA and suggest everyone to do the same thing using for example [certbot-dns-cloudflare](https://certbot-dns-cloudflare.readthedocs.io/en/stable/) for security by default approach. There is also an official [docker image](https://hub.docker.com/r/certbot/dns-cloudflare) for simplyfing this even further and we'll use it in this process. So after obtaining Infermedica's `App-Id` and `App-Key` by registring at https://developer.infermedica.com, only thing you need is cloudflare's API credentials which you can gather from your [account page](https://dash.cloudflare.com/profile/api-tokens).

After obtaining appropriate credentials pass them to your secret env files (disabling history for the time being - again for the sake of security):

```sh
set +o history
sudo mkdir -p \
/etc/letsencrypt \
/var/lib/letsencrypt \
$(pwd)/.env

# You can extend this using Lua for variable interpolation in nginx config files but it'll do for tests.
sed -i 's/server_name api.example.domain/server_name api."<your domain>"/g' $(pwd)/nginx/conf.d/api.safesafe.app.conf
sed -i 's/App-Id  "secret"/App-Id  "<your app id>"/g' $(pwd)/nginx/conf.d/api.safesafe.app.conf
sed -i 's/App-Key "secret"/App-Key "<your app key>"/g' $(pwd)/nginx/conf.d/api.safesafe.app.conf
chmod 0600 $(pwd)nginx/conf.d/api.safesafe.app.conf
echo 'dns_cloudflare_email = <your_dns_cloudflare_email>' > $(pwd)/.env/.cf-env
echo 'dns_cloudflare_api_key = <your_dns_cloudflare_api_key>' >> $(pwd)/.env/.cf-env
```

Then create certificates using docker and provided mount paths:

```sh
docker run --rm -it --name certbot \
--mount type=bind,source=/etc/letsencrypt,target=/etc/letsencrypt \
--mount type=bind,source=/var/lib/letsencrypt,target=/var/lib/letsencrypt \
--mount type=bind,source=$(pwd)/.env,target=/etc/.env \
certbot/dns-cloudflare certbotonly \
--dns-cloudflare-credentials=/etc/.env/.cf-env

# this might take a while but what is time compared to security
openssl dhparam -out `$(pwd)/.certs/dhparam.pem` 4096

# cleanup and re-enable history
mv /etc/letsencrypt/* $(pwd)/.certs/
chmod 0600 $(pwd)/.env/.*
chmod 0600 $(pwd)/.certs/*
rm -rf /etc/letsencrypt /var/lib/letsencrypt
set -o history
```

All sensitive files should be stored under `.certs` or `.env` directories each of which are ofcourse excluded from versioning in `.gitignore` and from passing to the build context in `.dockerignore` for obviuos reasons.