This document is to define the protocol to be used between the client and server processes for the Sup chat application. It is divided into sections based on a standard flow of action. It includes the proper formatting of supported messages, and status codes are systematic and comprehensive.  
  
  
### Status Codes:  
Status codes are 3 digit numbers encompasing a variety of necessary messages. Statuses beginning with a 0 are good messages.  The vast majority of status messages will use status:  
000: Everything okay  
  
Statuses beginning with a 1 indicate client problems.  Statuses beginning with a 2 indicate a server side problem.  
The second digit indicates the scope of the problem.  The last digit is used to differentiate the status codes.  
* x00: Issues relating to protocol  
* x10: Issues relating to login  
* x20: Issues relating to contact queries  
* x30: Issues relating to the chat messages  
* x40: Issues relating to connection status  

The major current status codes include:  
* 000: Everything Okay  
  
* 101: Protocol incorrect [This is server message to client]  
* 201: Protocol incorrect [This is client message to server]  

* 011: Login Successful
* 111: Username taken (Login failed)  
* 112: Username invalid (Login failed)
* 211: Server Full (Login failed)  

* 031: To-user received message
* 131: User offline (Message not delivered)  
* 132: User not a contact (Message not delivered) [Sent from server back to client if: ]
* 232: From-user not a contact (Message not received) [Sent from client to server to reject message]  


### General Protocols:  
All messages are sent in ASCII text. Variable (e.g. actual chat messages) or unprintable ASCII (e.g. EOT) are enclosed in brackets, \<\>, to denote appropriate substitutions. All messages are terminated with an end of transmission character, denoted “\<EOT\>”, ASCII value 0x04.  
Both the server and the client will respond to other messages with a status messages, detailing the success or failure of the original message.  These statuses take the form of codes, with the code definitions being in a shared library in the common code.  The format of the messages is as follows:  
status \<Status Code\>\<EOT\>  
  
  
### Login Protocols:  
After successful establishment of a TCP connection, client shall send a login message to the server of the form:  
  
login \<Username\>\<EOT\>  
  
If the login is successful, the server shall respond with the universal success message.  If it fails, there are status codes defining why the login failed.  
  
  
### Contacts Query Protocols:  
Clients can query a list of all online contacts. The message format is:  
  
get contacts\<EOT\>  
  
The server shall respond with a status message, and if successful, a subsequent message including a list of space-separated contact names. The format for the contact list message is:  
  
return contacts \<username1\> \<username2\> \<...\>\<EOT\>  
  
The client can also query the status of a particular contact (or several). The message to do so has the form:  
  
get contacts \<username1\> \<username2\> \<...\>\<EOT\>  
  
with the same return message as with getting all contacts.  If more statuses were to be implemented than simply online or offline, a return of the form \<username1\>,\<status1\> \<username2\>,\<status2\>... would be used.  
  
  
### Sending and Receiving Messages Protocols:  
Once logged on, a client can send chat messages to other clients. These messages are routed to the destination user by the server application. A chat message from one client to another shall have the format:  
  
send \<to username\> \<message\>\<EOT\>  
  
The server will then forward the message to the destination contact, and the forwarded message shall have the format:  
  
recv \<from username\> \<message\>\<EOT\>  
  
  
### Logging Off Protocols:  
When the user wishes to exit the client application, the client shall notify the server of the log off. This message shall have the format:  
  
quit \<username\>\<EOT\>  
  
The user should also wait to receive the status message from the server before ending the process.  

