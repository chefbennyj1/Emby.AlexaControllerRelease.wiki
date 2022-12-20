# Setting up a Reverse Proxy

## What is a reverse proxy?

### Definitions:
1. Server - The reverse proxy itself (NGINX/Caddy/etc...)
2. Group of servers - The destination (Emby, etc...)
3. Client - The person/thing making the request (Alexa, etc...)


A reverse proxy is a server that sits in front of a group of servers and acts as a single point of contact for clients. It forwards requests from clients to the appropriate server from the group of servers and returns the response provided back to the client.

## How do I setup a Reverse Proxy?
To set up a reverse proxy, you can use a program like Caddy or Nginx. These programs allow you to configure the reverse proxy and specify the servers that it should forward requests to.

## How does the reverse proxy connect to Emby.AlexaController?
To use a reverse proxy with Emby Server, you will need a domain with SSL/TLS pointing to the IP of your Emby Server at the endpoint /emby/alexa (e.g {my ip address}/emby/Alexa. This will allow you to access your Emby Server securely via the reverse proxy.

In the case of Alexa.EmbyController the Reverse Proxy is utilized in the following way.

![image](https://user-images.githubusercontent.com/19337854/208691988-c908dc4b-77b4-4ae8-afb7-dc42428de9d9.png)

## How do I get a domain?
You can purchase a domain from a registrar (e.g. GoDaddy)

## How do I setup HTTPS (SSL/TLS) secure connection to my domain?
One way to set up HTTPS for your domain free of charge is to use the [Let's Encrypt](https://letsencrypt.org/) service. Let's Encrypt is a certificate authority that provides free SSL/TLS certificates. You can use the certificates issued by Let's Encrypt with your reverse proxy to secure your connection to Emby Server. A secure connection is required, otherwise Amazon will not allow you to use your domain.

## Conclusion
Once you have set up your reverse proxy, you can use it to access your Emby Server from any device with an internet connection. This can be useful for remote access, or for providing a secure connection to users on a shared network. 

You can put your custom domain as your Secure URL in the Alexa Developer Console or Skill Management Tab of Emby.AlexaController to complete linking Emby.AlexaController to your Amazon Skill.

**Congratulations, you can now access your Emby Server using your custom Amazon Alexa Skill!**