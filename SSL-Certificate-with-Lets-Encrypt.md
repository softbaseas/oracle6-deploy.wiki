## Important notice

This script automatically sets up and configures the server. It also generates valid SSL certificates using Let's Encrypt. That means that the server needs access to the internet, and port 443 has to be open to the server to authorize the certificate. The SSL certificate will automatically be renewed using a cronjob every 3 months.

In short: it is important that port 443 is open from the outside internet to the server, and there must be a public DNS-record pointing to that server in order to get the valid certificate.

### What if I do want to open the server to the internet?

There are a few solutions. Either you can just use HTTP (no encryption), or use a self generated SSL certificate. Another solution would be to generate the SSL certificate from another server with access to the internet and port 443 forwarded to it with public DNS pointing to it; it would just take a bit more work to automate. It would be a possibility though.

The script does not support any of these solutions yet. As of now, it only supports Let's Encrypt, so if another solution is wanted, for now, you have to configure it manually.

If it is decided not to use SSL, there might arise a few problems with some of the Oracle services because it is expecting a secure connection. It is possible not to use SSL, however it is highly disadvised. 