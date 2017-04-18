Certificate Manager is component use on ariADDna client and server for managed certificates in trusted store and helping in  
authentication clients on server.

Requirements:
1. Server use SSL certificate get from Let's Encrypt CA. For automatic get and rotate certificate use [Let's Encrypt ACME Client Library](https://letsencrypt.org/docs/client-options/).
1. AriADDna server can set certificate for Tomcate instance which executed this ariADDna server instance.
1. AriADDna clients use self-signed certificate. This certificates make ariADDna server see: [article #1](http://blog.thilinamb.com/2010/01/how-to-generate-self-signed.html) or [article #2](http://bfo.com/blog/2011/03/08/odds_and_ends_creating_a_new_x_509_certificate/).
1. All certificates saved in Java Key Storage file [see topic](http://stackoverflow.com/questions/18889058/programmatically-import-ca-trust-cert-into-existing-keystore-file-without-using)
1. All SSL connection check on valid certificate
1. All SSL connection check on change certificate and generate notification that "server certificate was changed" and log this event as WARN level.
1. All ariADDna client authentificate use self-signed certificate.

Use cases #1 - "set SSL connection":
1. Client 
