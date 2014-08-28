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
   `htdigest /etc/httpd/conf/httpd-passwords <user> <password>`
   - Otherwise:<br/>
   `htdigest -c /etc/httpd/conf/httpd-passwords <user> <password>`
3. Specify digest authentication in Apache:
   - Edit /etc/httpd/conf/httpd.conf.  Here's an example directive[*](#disclaimer):
    ```
    <Directory "/var/www/html">
      Order          deny,allow
      Allow          from 192.168.0
      AuthType       Digest
      AuthName       "MythTV"
      AuthUserFile   /etc/httpd/conf/httpd-passwords
      Require        valid-user
      AllowOverride None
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
from outside[*](#disclaimer).
3. Install ConnectBot or another SSH client on your device.
4. Set up a tunneling connection (called port forwarding in ConnectBot) through
the SSH client.
5. Test access to the MythTV services from a browser on your device:
   - http://localhost:<specified_port>/Status/GetStatus
6. Set the Mythling External Backend Host to "localhost", and the MythTV 
Service Port under Connections to <specified_port>.

### <a name="disclaimer"></a> Disclaimer
Use extreme caution and make sure you know what you're doing when configuring
Apache and allowing public internet traffic through your router/firewall.  The
examples posted here are for illustration only.  You assume full responsibility 
for any changes affecting the security of your personal network.

### <a name="notRelated"></a> Not Related
This is not related.
