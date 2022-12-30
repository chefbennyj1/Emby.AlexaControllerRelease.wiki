# Adding a Domain Name to the "Network" Settings in Emby Server

In order to use the Amazon Alexa Plugin with Emby Server, you will need to add your domain name to the "Network" settings. This will allow the plugin to reach your Emby Server using the domain name.

To add your domain name to the "Network" settings:

1. Open the Emby Server dashboard and navigate to the "Server" section.

2. Under "Server", select the "Network" option.

3. In the "External Domain" field, enter your domain name.


![network_setup](https://user-images.githubusercontent.com/6015358/210023168-6c0ad50e-df10-4931-8a64-66da03a9056d.png)


# Setting the "Secure Connection Mode" Properly

The "Secure Connection Mode" in Emby Server determines whether or not the connection between the server and clients is encrypted. It is important to set this properly based on your setup to ensure that your connection is secure.

If you are using a reverse proxy to handle connections to your Emby Server, you should set the "Secure Connection Mode" to "Handled by reverse proxy". This will allow the reverse proxy to handle the encryption of the connection.

If you are not using a reverse proxy, you should set the "Secure Connection Mode" to one of the other selections that meets the needs of your network setup. 


To set the "Secure Connection Mode":

4. Under "Network", select the "Secure Connection Mode" option.

5. Select either "Handled by reverse proxy" or "Standard" based on your setup.

6. Click "Save" to apply the changes.

It is important to note that setting the "Secure Connection Mode" to "Behind Reverse Proxy" requires that you have a valid SSL certificate installed on your reverse proxy. If you do not have a valid SSL certificate, clients will not be able to connect to the server.
