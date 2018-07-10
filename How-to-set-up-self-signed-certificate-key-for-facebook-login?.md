## Change localhost to another domain

We have to change our localhost to another domain.

Because FB doesn't allow it.

On Mac, you can change the configuration with below command.
```
sudo vi /etc/hosts
```
And then add this line.
```
127.0.0.1    example.domain.com
```

## Create self-signed certificate key

See and follow this posting.

link: https://medium.freecodecamp.org/how-to-get-https-working-on-your-local-development-environment-in-5-minutes-7af615770eec

git: https://github.com/dakshshah96/local-cert-generator/


```
[req]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn

[dn]
C=US
ST=RandomState
L=RandomCity
O=RandomOrganization
OU=RandomOrganizationUnit
emailAddress=hello@example.com
CN = localhost
```

In the above configuration,

CN = ~~localhost~~ <- We cannot use localhost. Change it to example.domain.com.


```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = localhost
```

In the above configuration,

DNS.1 = ~~localhost~~ <- We cannot use localhost. Change it to example.domain.com.

## Register your key to KeyChain(for Mac)

We have to register your key to KeyChain Tool.
Also, We have to change key's settings so that can always be allowed.

## Register your callback url to FB app configurations.

If above processes are done, you can access to your service with https in your local.

For FB login, we have to register a callback url to FB app configurations.

In the above image, you have to write the callback url down on the box named Valid OAuth Redirect URIs.