When you're ready to access your MythTV content from outside your home network,
you'll want to set up external access according to the steps outlined here.

###Security
It goes without saying that security is paramount when exposing your media
services to the outside world.  You'll want to set up access controls before
you open any holes in your firewall.

###Apache HTTP Proxy
The preferred
<SSL>

###SSH Tunneling
SSH Tunneling is another option for allowing mythling to connect to the 
service endpoints from outside your firewall.  The main reason to consider
SSH tunneling would be if you don't have Apache installed.  The steps for
setting up SSH tunneling between your device and your backend host are
straightforward.

1. Make sure SSH is installed and enabled on your backend server.
2. Configure port forwarding on your router to allow SSH traffic from outside.
3. Install ConnectBot or another SSH client on your device.
4. Set up a tunneling connection (called port forwarding in ConnectBot) in the SSH client.
5. Test access to the MythTV services from a browser on your device:
   - http://localhost:<specified_port>/Status/GetStatus
6. Set the Mythling External Backend Host to "localhost", and the MythTV Service Port under Connections to <specified_port>.

 
