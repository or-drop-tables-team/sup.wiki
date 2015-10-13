Team 2: or-drop-tables-team  
October 2, 2015  
3:45-6:45  
Mugar Library  

### Attending:  
* Steve - Facilitator  
* Colin - Minutes taker  
* Zhen  
* Daniel  
* Ismail  
  
### Absent  
* Ye - Had a lab to attend  

### Objective:  
Early Organizational meeting.  Hash out software to be used by the group to accomplish this project, and go over high level architectural design.  
  
### Status: 
(Unclear what goes here other than...) Project appears to be on pace with what was effectively set today.  
  
### Discussion:  
The group plans on using Trello to coordinate the tasks needed for this project.  Because of the inability to do frequent face to face meetings (it is difficult even to get all but 1 group member together each week), a full Agile method is difficult/undesirable.  Agile techniques can/will be used to better understand them as well as when effective, but the goal is to create a more plan-driven iterative design.  Trello will be one of the pieces of software used, however, to make sure everyone can take tasks without overlapping their efforts.  

Git will continue to be the source code repository.  Testing will be automated: a piece of software will run all git code labeled test*** each time new code is added, ensuring the code will always be in compliance.  Branches will be created from the master code, which will be as "shippable product" as it can be at all times, and every time a pull request is made to merge the branch back to the master code, a code review will be triggered, making sure at least one other set of eyes looks at the code and gives it a stamp of approval before that code becomes the master code.  

**Planning**  
Each version will be planned for and tasked separately (as opposed to planning for entire project, and splitting up the tasks into theoretical iterations).  When coding, however, programmers must keep in mind the potential and, in certain cases, expectation of software expansion.  Code should be written for as simple as possible for evolution between iterations and into the final product.  

The first iteration is due October 19.  Therefore the first iteration has a little over 2 weeks to be fully implemented.  Software and tests need to start being written for the first iteration.  

**Architecting**  
Two major overviews discussed: a full client server architecture, where all the messages go through the server, and a peer to peer architecture, where the server is used as a address book, but once the address is received, the clients communicate directly with each other.  Possible security concerns of each was discussed (and namely implementation details) even though security will not become a concern until the last iteration.  It was deemed important to consider the problem from the beginning of the project, however.  Using the C/S model, the server has to facilitate every active conversation, which might cause scaling issues.  However, the P2P model requires some firewall hackery to ensure the messages can be sent appropriately.  The scaling issue is much less of an issue on this project, and so the C/S model was chosen for the chat application.  

How to establish and maintain a connection for messaging was then discussed.  It was decided that the server would have a port dedicated to listening for connection requests.  Once a request was obtained, it would create a TCP connection to the client where all messages would be sent/received from.  Communicating offline/online status to the server, and to other clients who might want to contact an individual was also a consideration.  Using these connections, the server can make sure the TCP connection is running, and if it disconnects, alert other users that a contact has gone offline.  

The group then created the use story for both the client and the server, and broke everything down into tasks to be accomplished over the next few weeks.  

A client-server protocol was discussed.  Each message would begin with what the message was (login, status, get, send, quit, etc), use spaces as delineators, and use x04 (End of Transmission in ASCII) to mark where the message ends.  A series of error codes was also discussed, with 000 being OK, 100+ being server inabilities (username taken, server full) and 200+ being client problems (such as incorrect protocol used).  These codes will need to be more fully developed and organized.  

Coding guidelines were briefly discussed.  When coding, be cognizant of future code additions, and leave the software open to expansion/evolution.  Sanitizing inputs to prevent client side hackery will be important (so the client cannot send their own end of transmission signal followed by malicious code, for example).  Documenting things is very important.  Agile methods assuming minimal documentation work better when the group can look at each other's code and meet as a group daily, so everyone understands the whole as well as their part.  Since the group does not have that luxury, solid documentation is preferred for being able to understand all the code.  In a similar vein, formatting guidelines will be created (not super stringent, but existent) to keep the code readable.  

### Actions:  
Everyone needs to be on Trello and Git, and should use the Eclipse IDE for their Java environment.  
Everyone should grab a task and begin working on it.  Can start with documentation and test writing, but having code begun by Monday is a bonus.  
Finalize the presentation and make sure it is clean, and be ready to present on Monday.  
Create coding conventions for everyone to follow.  
Write up decided upon Client/Server Protocols.  