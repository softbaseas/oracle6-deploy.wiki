## Important notice

This script automatically sets up and configures the server. It also generates valid SSL certificates using Let's Encrypt. That means that the server needs access to the internet, and port 443 has to be open to the server to authorize the certificate. The SSL certificate will automatically be renewed using a cronjob every 3 months.

In short: it is important that port 443 is open from the outside internet to the server, and there must be a public DNS-record pointing to that server in order to get the valid certificate.