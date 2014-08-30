When you're ready to access your MythTV content from outside your home network,
you'll want to set up external access according to the steps outlined here.

###Security
It goes without saying that security is paramount when exposing your media
services to the outside world.  You'll want to set up access controls before
you open any holes in your firewall.

###Apache HTTP Proxy
The preferred method for securing access to the backend services is to set up
digest authentication on your Apache web server and then configure proxying for
the MythTV Services.  This way you can access MythTV, Mythling and MythWeb 
through the same host:port, and although your credentials are passed securely
you avoid the overhead of encrypting all HTTP traffic.

The steps for setting up digest authentication and proxying are as follows:

1. Install Apache according to the instructions for your distribution.
2. Add a user in the httpd-passwords file:
   - If the httpd-passwords file already exists:<br/>
   `sudo htdigest /etc/httpd/conf/httpd-passwords MythTV <user>`
   - Otherwise:<br/>
   `sudo htdigest -c /etc/httpd/conf/httpd-passwords MythTV <user>`
3. Configure Apache proxying with digest authentication for the desired MythTV services. [*](#user-content-disclaimer)
   In Apache 2.4 this can be accomplished by adding a proxy.conf file in the
   directory /etc/httpd/conf.modules.d with the following content:
    ```
    <IfModule mod_proxy.c>
    ProxyRequests Off
    ProxyTimeout 60
    ProxyStatus On
    ProxyPreserveHost On

    <Proxy *>
      Order allow,deny
      Allow from 192.168.0
      AuthType Digest
      AuthName "MythTV"
      AuthUserFile /etc/httpd/conf/httpd-passwords
      Require valid-user
      Satisfy All
    </Proxy>

    ProxyPass /Content http://localhost:6544/Content
    ProxyPass /Dvr http://localhost:6544/Dvr
    ProxyPass /Guide http://localhost:6544/Guide
    ProxyPass /Myth http://localhost:6544/Myth
    ProxyPass /Status http://localhost:6544/Status
    ProxyPass /Video http://localhost:6544/Video
    ProxyPass /StorageGroup http://localhost:6544/StorageGroup
    ```
    
    Test proxy access and authentication in your browser:
    `http://<server_ip>/Status/GetStatus`
    Currently the MythTV services must be proxied at the root path, but there's
    an upcoming enhancement to support proxying to a subpath:
    https://github.com/oakesville/mythling/issues/11
4. Specify digest authentication in Apache:
   - Edit the Apache web server configuration file (usually 
     /etc/httpd/conf/httpd.conf).  Here's an example directive: [*](#user-content-disclaimer)
    ```
    <Directory "/var/www/html">
        Order          allow,deny
        Allow          from 192.168.0
        AuthType       Digest
        AuthName       "MythTV"
        AuthUserFile   /etc/httpd/conf/httpd-passwords
        Require        valid-user
        AllowOverride  None
        Satisfy        All
    </Directory>
    ```

###SSH Tunneling
SSH Tunneling is another option for allowing Mythling to connect to the 
service endpoints from outside your firewall.  The main reason to consider
SSH tunneling would be if you don't have Apache installed.  The steps for
setting up SSH tunneling between your device and your backend host are
straightforward.

1. Make sure SSH is installed and enabled on your backend server.
2. Configure port forwarding on your router to allow traffic on port 22 
from outside. [*](#user-content-disclaimer)
3. Install ConnectBot or another SSH client on your device.
4. Set up a tunneling connection (called port forwarding in ConnectBot) through
the SSH client.
5. Test access to the MythTV services from a browser on your device:
   - http://localhost:<specified_port>/Status/GetStatus
6. Set the Mythling External Backend Host to "localhost", and the MythTV 
Service Port under Connections to <specified_port>.

####Disclaimer
[*](#user-content-disclaimer) Use extreme caution and make sure you know what
you're doing when configuring Apache and allowing public internet traffic 
through your router/firewall.  The examples posted here are for illustration only.
You assume full responsibility for any changes affecting the security of your
personal network.  If you have doubts about the meaning of the directives in
the examples, refer to the [Apache documentation]
(http://httpd.apache.org/docs/2.4/mod/core.html), and/or the documentation for
your router. 
