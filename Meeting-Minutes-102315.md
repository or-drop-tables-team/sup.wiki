### Team 2: ' or drop tables; team 
  
October 23, 2015  
3:00 - 4:45  
George Sherman Union Lounge  

### Attending:  
* Steve - Facilitator  
* Colin - Notestaker  
* Daniel  
* Ismail  
* Ye  
* Jane  
  
### Topics Discussed:  
Following the advice received after the presentation (and for general sanity and efficiency), the group is looking to split up the roles.  For this particular iteration, there is documentation to do (both for future code as well as cleaning up previous code), general refactoring of code (probably not a full role in and of itself, but a responsibility for someone), and user interface design and development.  After learning about many of these topics in class, the group can start doing some design documents and model the code (even if this is backwards in order, but to make sure the process is there and understood for future projects).  
In discussing the project goals, it seems like most, if not all, of the stretch goals will be outside the scope of the project.  The group will focus on making the core features (Chatting, UI, Security) robust and well designed/documented.    
For the next iteration (UI design) some preliminary discussion was initiated.  First, how to actually implement the UI.  There is software available that works with eclipse to make UIs simply, and then drag methods onto the UI elements to link the functionality.  The next is discussion about how the program should be designed.  There are single window and multi-window options.  In the end of the day, both methods have very similar backend code (even in a single window, the client side needs to keep separate messages from different people), and a multiwindow approach was preferred due to ease of user understanding.  
Some new tools to look at include a window builder for Eclipse to design/implement the UI (might be called Window Builder) and  slack to communicate outside of email and to link up github/travis.  The next iteration is due November 16, with roughly 3 weeks to accomplish tasks.  
The contacts list is currently everyone who is online.  A created contacts list (with requests and removal options) was discussed, but implementation will require some changes.  First, the client side would have to be able to store the list (which will likely be in a text file) and secondly, the client side will have to periodically ask the server about the online status of its contacts (as opposed to the server updating all clients with all other online clients every time someone logs on/off).  The first adds security concerns, the second adds server load (more messages to assess online statuses).  For this reason a personalizeable contacts list will take a lower priority than the UI itself and even probably the security features.  
If/when a contacts list is implemented, it will be a list of people who accept a contacts request (another message for the server to handle).  The other user can choose to accept/reject the contact request, and messages cannot be sent to users not on a contacts list.  Side note: From a security standpoint, saving the contacts lists locally means a user could find and edit that list (especially if it is plaintext).  For this reason, the receiving client will reject any messages from users not on their contacts list (which doubles as a spam filter feature).  
In mentioning security, given that it is the 3rd iteration's task, it is important to look ahead at the options/libraries available.  Also worth keeping code open ended for when the security has to be integrated.  
Tasks are beginning to go up onto trello for the next iteration, in addition to finishing/cleaning up tasks from the previous iterations.  
**Documentation to write**  
* All protocol documentation  
* Error codes  
* Documenting the code itself -> might be able to do this by commenting the code in such a way that a autodocumentation parser can be applied.  
* Architectural Design  
* Class documentation and other modeling using UML  
* "Requirements" documentation that may end up being more of Capabilities documentation  
**Code to write**  
* GUI  
* Finishing/cleaning first sprints code  
* Put error codes into the common library, so errors can be returned as numbers only and not necessarily a string  
* Have the contact list update procedure be called from the client side instead of initiated server side.  

**What went well/poorly from the first sprint:**  
The coding itself generally went well.  There was a lot of difficulty both using github in general as well as the large number of merge conflicts that arose from having 6 people code simultaneously.  This should hopefully be fixed with the diversification of roles.  People liked the tasks being split into easily digestable bites, but there was a lot of overlap in the first phase.  This was also the case because there was intially 0 code, so everyone was writing from scratch.  From now own, people can work on more specific parts of the code leading to hopefully fewer merge conflicts.  
Communication is another sticking point.  Hopefully using slack and simply having people be more responsive will help.  Phone numbers will go into slack chat for quicker communication.  More descriptiveness in github pull requests to allow people to evaluate the changers more easily.  Pull requests will also be enforced, so that people cannot accidently change the master code without a code review.  
Mockup UIs were designed.  These were drawn on paper, but a wire version was made shortly following the meeting and attached online.  There are both multiwindow and single window versions, with the multiwindowed version prefered.  People took a task at the end of the meeting, with some tasks left untaken (to be taken over the next few weeks instead of assigning all tasks at the start).    




