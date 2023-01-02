# Setting up a Reverse Proxy

### Definitions:
1. Server - The machine running Emby.
2. Group of servers - The destination (Emby, etc...)
3. Client - The person/thing making the request (Alexa, Web User, etc...)

## What is a reverse proxy?

A reverse proxy is a server that sits in front of a group of servers and acts as a single point of contact for clients. It forwards requests from clients to the appropriate server from the group of servers and returns the response provided back to the client.

## How do I setup a Reverse Proxy?
To set up a reverse proxy, you can use a program like Caddy or Nginx. These programs allow you to configure the reverse proxy and specify the servers that it should forward requests to.

## How does the reverse proxy connect to Emby.AlexaController?
To use a reverse proxy with Emby Server, you will need a domain with SSL/TLS pointing to the IP of your Emby Server at the endpoint /emby/alexa (e.g {my ip address}/emby/Alexa. This will allow you to access your Emby Server securely via the reverse proxy.

In the case of Alexa.EmbyController the Reverse Proxy is utilized in the following way.

![image](https://user-images.githubusercontent.com/19337854/210226404-dc8b334f-1749-4023-9146-149eb7d62471.png)

## How do I get a domain?
You can purchase a domain from a registrar (e.g. GoDaddy)

## How do I setup HTTPS (SSL/TLS) secure connection to my domain?
One way to set up HTTPS for your domain free of charge is to use the [Let's Encrypt](https://letsencrypt.org/) service. Let's Encrypt is a certificate authority that provides free SSL/TLS certificates. You can use the certificates issued by Let's Encrypt with your reverse proxy to secure your connection to Emby Server. A secure connection is required, otherwise Amazon will not allow you to use your domain.

## Example Configuration File for Caddy1 
_Please note, setting up your reverse proxy may be outside our scope of support for this plugin._

You can download an example CADDYFILE to modify for your reverse proxy. **Note: This file is only for Caddy V1**

You can download Caddy Version 1 from Caddy's Github Repo [here](https://github.com/caddyserver/caddy/releases/tag/v1.0.4)

_Changes required in Example Caddy File:_
1. YOUR_DOMAIN_NAME = Your domain name without 'https' or 'www' (e.g. "MyDomainName.com")
2. INTERNAL_IP_OF_YOUR_EMBY_SERVER = The IP address and port of your Emby Server (e.g. 192.168.1.2:8096) **DO NOT use 127.0.0.1 or localhost.**
3. YOUR_EMAIL_ADDRESS = Well, your email (e.g. Mymailbox@mailprovider.com) - this is used to register your SSL certificate in this example.

## Conclusion
Once you have set up your reverse proxy, you can use it to access your Emby Server from any device with an internet connection. This can be useful for remote access, or for providing a secure connection to users on a shared network. 

You can put your custom domain as your Secure URL in the Alexa Developer Console or Skill Management Tab of Emby.AlexaController to complete linking Emby.AlexaController to your Amazon Skill.

**Congratulations, you can now access your Emby Server using your custom Amazon Alexa Skill!**