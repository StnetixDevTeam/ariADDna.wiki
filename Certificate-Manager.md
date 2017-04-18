Certificate Manager is component use on ariADDna client and server for managed certificates in trusted store and helping in authentication clients on server.

**Requirements:**
1. Server use SSL certificate get from Let's Encrypt CA. For automatic get and rotate certificate use [Let's Encrypt ACME Client Library](https://letsencrypt.org/docs/client-options/).
1. AriADDna server can set certificate for Tomcate instance which executed this ariADDna server instance.
1. AriADDna clients use self-signed certificate. This certificates make ariADDna server see: [article #1](http://blog.thilinamb.com/2010/01/how-to-generate-self-signed.html) or [article #2](http://bfo.com/blog/2011/03/08/odds_and_ends_creating_a_new_x_509_certificate/).
1. All certificates saved in Java Key Storage file [see topic](http://stackoverflow.com/questions/18889058/programmatically-import-ca-trust-cert-into-existing-keystore-file-without-using)
1. All SSL connection check on valid certificate
1. All SSL connection check on change certificate and generate notification that "server certificate was changed" and log this event as WARN level.
1. All ariADDna client authentificate use self-signed certificate.

**Use cases #1 - "connect on SSL connection":**
1. AriADDna client connect to ariADDna server on port 443.
1. ariADDna server (Tomcate instance) send on AriADDna client SSL sertificate.
1. AriADDna client check that certificate is valid on CA.
1. AriADDna client check that certificate is contain on trusted store (on first boot use auto accept policy and log it as INFO level to log).
1. SSL connection is up.

**Use cases #2 - "authenticated client connection":**
1. In active SSL connection ariADDna client send his certificate on ariADDna server in URL /auth/client.
1. AriADDna server use Certificate manager component check that this client certificate contain in trusted store.
1. If client certificate is contain in trusted store ariADDna server mark this client session as "authenticated client connection".

**Use cases #3 - "get client certificate":**
1. When working install wizard ariADDna client executing generation RUID (random unique ID) for ariADDna client.
1. When client run in first boot execute auto GET request on ariaADDna server on SSL connection to URL /auth/client/<RUID>
1. AriADDna server make self-signed certificate use Certificate manager component and send certificate on SSL connection to ariADDna client.
1. AriADDna client save this certificate to trusted store use Certificate manager component.

**Use cases #4 - "change server certificate":** 
1. If server certificate was compromised by hackers :) we execute auto renew certificate on Let's Encrypt.
1. Set on Tomcat new server certificate.
1. When ariADDna client execute connecting procedure, client read list of canceled certificates on CA and remove ariADDna server certificate from trusted storage and generate notification that "server certificate was changed" and log this event as WARN level.
1. After remove server's certificate on client, client execute use case connect on SSL connection.

**Use cases #5 - "disable client certificate": **
1. Mark client certificate as "disabled" from trusted storage on server. 

This disable client certificate action can call some other server components. For example: 
* server administrator can delete some client for drop connection for their;
* security system can it if check anomaly activity;
* audit system can it if check this client not used for a long time.
