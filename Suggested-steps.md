**Step 1: Connect to chat server**  
The first step is to wire the GUI together with the connection handler. 
Implement connect() method for TcpClient. It should establish a connection to a specified IP address and TCP port. It should return true on success, false otherwise.
Remember to set up the Input and output streams that you will need later to send and receive the messages.

Test your solution: connect to the server with your chat client. Then open the reference client app and see if you appear there as an anonymous user.
Explore the following methods in GUIController:
setKeyAndClickListeners()
setupConnection()

**Step 2:  Send a public message to server**  
Implement the following methods in TcpClient:
- sendCommand(). It should send one command to the server (msg, login, etc) - a command word followed by optional arguments.
- sendPublicMessage() - sends a public chat message to the server. It should reuse the sendCommand() method.

Things that should happen.
Reaction on mouse click on the "Submit" button.
Reading the text that is entered in the chat text field.
Send it to the server according to the chat protocol described above.
Cleaning the text field so that the user can enter another message
Showing the sent message in the chat window.

Test your solution – open the provided reference chat client application, connect to the server, send message from your app and see in the reference client if your message appears in the public chat.
Explore the following methods:
GUIController:
submitMessage()
addMsgToGui()
TCPClient:
isConnectionActive()

**Step 3: Login**  
In this step you implement the login procedure, see chat protocol described above to find out what messages you have to send and receive.
You will need to implement the following methods in TcpClient class:
- tryLogin() - it will send a login command to the server (no response handled here)
- waitServerResponse() - this method waits for server’s response and returns it.
- parseIncomingCommands() - this method has a while loop. Inside it it waits for one server’s response and reacts on it. Currently it is enough to react only on the responses related to login procedure: loginok and loginerr - these should call onLoginResult() method.

In addition to writing new code, explore how things happen:
- When the user presses “Authorize” button, GUI calls TcpClient.tryLogin with the chosen username (in the loginInput field).
- What happens when server sends loginok or loginerr to the client? 
- What happens in the TcpClient class? 
- What does the TcpClient.onLoginResult() method do?
- How is the event passed to the GUIController class?     
- What happens in the GUIController class?
Test it. Use the reference Chat client to see if your login appears in the active user list.

**Step 4: Handling connection**  
Opening and closing connections takes time. It is important to update the GUI so that it does not allow to perform commands while an operation is in progress. Otherwise we can flood the network with  useless traffic and get to undesired system states.

Implement the following methods in TcpClient class:
- disconnect() - it should close the socket and call onDisconnect()
- onDisconnect() - notify the listeners that connection is closed.
- update waitServerResponse() - it should react on socket error (remote socket closed) and handle it properly (call disconnect() or onDisconnected()), update TcpClient state variables, if necessary)

Explore how these things happen:
- When the user has pressed the "Connect button":
Button is disabled.
- It’s text is changed to “Connecting…”.
When the connection is established successfully:
- The text of the connect button is changed to "Disconnect". 
Button is enabled.
- If there was an error in connection attempt, the Connect button is enabled again and its text is set back to “Connect”.
- When "Disconnect" button is pressed (the same connect button, just in a different system state), the socket is closed. 
- When the socket is closed:
Status text changed to “Not connected”. 
Button text changed back to “Connect”. 
- “Submit”, “Help” and “Login” buttons are enabled and disabled according to connection state.
To test what happens when you try to connect to a wrong host, type in “ntnu.no” in the host field, and “1300” in the port field. You should see a long pause while TCP tries to connect, but meanwhile the GUI should not freeze.

GUIController:
setKeyAndClickListeners()
setupConnection()
updateButtons()
onDisconnect()

**Step 5: List users - undocumented feature**  
In this step you will develop a support for an undocumented feature. From the reference client app you see that there is a possibility to find out currently active users of the chat. Use Wireshark or other tools and do some reverse engineering - find out what is the protocol to get the list of users! What does the client send to the server to poll for active users? What does the server respond?

Implement the following methods in TcpClient class:
- refreshUserList() - send a command to the server asking for currently connected user list.
- update parseIncomingCommands() - when we receive a list of users, notify the listeners (call onUserList() for each listener)
- onUserList()

In addition, explore, how the following things happen:
Right after the connection is established, the client asks the server for a list of active users. 
GUIController.onUserList() - when the server reports currently active users, show them in the GUI.
A background thread polls for active users once every X seconds, and refreshes the user list in GUI. Find out, how and where in the code it happens. 

setupConnection()
startUserPolling()
onUserList()

**Step 6: Send a private message**  
Once you see the list of users, you can also send a private message. 
Implement the following methods in TcpClientClass:
- sendPrivateMessage() - send a message for one particular user.

Test your solution with the reference chat application: run the app twice, log in to the public server as two different users. Try to send both public and private messages. Check if only the necessary recipients receive it.
In addition, explore how these things happen:
- The GUI lets the user know that they can type “/privmsg username message” to send a private message to a specific user (for example, print a hint message in the chat window, or add a label saying that).
- If the user clicks on any username in the currently active user list, the chat text field value is set to “/privmsg username”. I.e., if someone clicks on user “Girts” in the active user list, the chat text field value should become “/privmsg Girts”.
- When the user sends message, GUI checks the message text before sending it. If it contains /privmsg at the start, a private message is sent. Otherwise, a public message is sent.

GUIController:
submitMessage()
addMsgToGui()
onUserList()

**Step 7: Receive incoming messages**  
In this step you will show messages that arrive from other users through the server. 
Implement the following in TcpClient class:
Update parseIncomingCommands() method to support:
- Public messages from another user: msg.
- Private messages from another user: privmsg.
- Message errors: msgerr (Something went wrong with the last private message sent from this client).
- Command errors: cmderr (The server did not understand the last command from this client), error.

Implement event forwarding methods (notify all listeners):
- onMsgReceived
- onMsgError
- onCmdError

In addition, explore the code and find out how the following happens:
How does the TcpClient pass the message to the GUIController class?
How does the GUIController class display the message?

onMessageReceived()
onMessageError()
addMsgToGui()

**Step 8: Find out supported server commands**  
In this step you will check the commands supported by the server, present that list to the user. Implement the following in TcpClient:
- askSupportedCommands() - it should send “help” command to the server.
- Update parseIncomingCommands() to include the “supported” command - response from the server, listing all the supported commands
- onSupported() - notify the listeners

In addition, explore the following in the code:
When list of supported command arrives from the server, how do they get to the GUIController class?
How does GUI display an error when it arrives from the server?

onSupportedCommands()
onMessageError()
addMsgToGui()