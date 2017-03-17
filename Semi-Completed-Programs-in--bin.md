The JMail programs have their own section below. Here are all the semi-completed files  
in /bin/.

jCAH - Buggy Cards Against Humanity thing.  
jWiretap - An old program that reads incoming messages to the computer of your choice.  
JWebServer.jzip - A server that sends Lua files masquerading as webpages.  
jKahoot - Quiz game. Works, but doesn't give points or generate reports.

The JMail Programs

I wrote the first versions of the JMail programs in 2014.  
The client is still available in /SimOSStore/StorePackage/JMail.dat, but  
the server is so crappy I won't release it.  The rest of the article will talk about the newest version/
  
The client-server communications are modified SMTP commands. The server also  
has an administrator console with the following commands:  
exit - Stops accepting new client connections and waits for all current clients to DC.  
lock - Makes the console request a configurable password before proceeding. Run automatically on start.  
cps <user> <new password> - Changes the password of any existing user.  
acps <current admin password> <new admin password> - Changes the console lock password temporarily (will be lost on exit).  
dc <id> - Disconnects the specified client id from the server.

You can also delete your own account from the client by deleting the root mail folder.