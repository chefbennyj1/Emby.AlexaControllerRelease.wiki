# Setting up a Reverse Proxy

### Definitions:
1. Server - The machine running Emby.
2. Group of servers - The destination (Emby, etc...)
3. Client - The person/thing making the request (Alexa, Web User, etc...)

## What is a reverse proxy?

A reverse proxy is a server that sits in front of a group of servers and acts as a single point of contact for clients. It forwards requests from clients to the appropriate server from the group of servers and returns the response provided back to the client.

## How do I setup a Reverse Proxy?
To set up a reverse proxy, you can use a program like Caddy or Nginx. These programs allow you to configure the reverse proxy and specify the servers that it should forward requests to.

Here is our tutorial video on the setup for CaddyV2:
https://youtu.be/AUGhes1Wdnc

## How does the reverse proxy connect to Emby.AlexaController?
To use a reverse proxy with Emby Server, you will need a domain with SSL/TLS pointing to the IP of your Emby Server at the endpoint /emby/alexa (e.g {my ip address}/emby/Alexa. This will allow you to access your Emby Server securely via the reverse proxy.

In the case of Alexa.EmbyController the Reverse Proxy is utilized in the following way.

![image](https://user-images.githubusercontent.com/19337854/210226404-dc8b334f-1749-4023-9146-149eb7d62471.png)

## How do I get a domain?
You can purchase a domain from a registrar (e.g. GoDaddy)

## How do I setup HTTPS (SSL/TLS) secure connection to my domain?
One way to set up HTTPS for your domain free of charge is to use the [Let's Encrypt](https://letsencrypt.org/) service. Let's Encrypt is a certificate authority that provides free SSL/TLS certificates. You can use the certificates issued by Let's Encrypt with your reverse proxy to secure your connection to Emby Server. A secure connection is required, otherwise Amazon will not allow you to use your domain.

## Create a reverse Proxy using Caddy Server
<img width="548" src="https://user-images.githubusercontent.com/6015358/211389403-ab7e4d72-6c1b-4cff-a78a-6114bba68430.svg">

We suggest using Caddy Server because it is the easiest to get running, and very powerful.

1. Download Caddy for your operating system here: [Caddy Server Download](https://caddyserver.com/download)
2. Place Caddy in a folder.
3. Create a file in the folder named: "Caddyfile" with no extension.
4. Open the file in your favorite text editor

```


your.domain.name.com {
	route /*
        #your emby server url
	reverse_proxy 192.168.x.xxx:8096

header {
	# disable FLoC tracking
	Permissions-Policy interest-cohort=()

	# enable HSTS
	Strict-Transport-Security max-age=31536000;

	# disable clients from sniffing the media type
	X-Content-Type-Options nosniff

	# clickjacking protection
	X-Frame-Options DENY

	# keep referrer data off of HTTP connections
	Referrer-Policy no-referrer-when-downgrade
      }
}


```
5. Make the appropriate changes the code above (your domain name, and emby server address) Save the Caddyfile
6. Open CMD prompt/Terminal
7. Navigate to the Caddy folder
8. Use the command "Caddy run"

That's it! you're done! let Caddy do it's thing creating a custom SSL certificate for your Emby server.

Next, please see Emby network settings wiki page  [Here](https://github.com/chefbennyj1/Emby.AlexaControllerRelease/wiki/Changes-Required-to-Network-Settings-in-Emby)

## Conclusion
Once you have set up your reverse proxy, you can use it to access your Emby Server from any device with an internet connection. This can be useful for remote access, or for providing a secure connection to users on a shared network. 

You can put your custom domain as your Secure URL in the Alexa Developer Console or Skill Management Tab of Emby.AlexaController to complete linking Emby.AlexaController to your Amazon Skill.

**Congratulations, you can now access your Emby Server using your custom Amazon Alexa Skill!**