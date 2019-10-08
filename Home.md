**TCP chat client**

Your task in this part is to program a Chat client that uses TCP socket communication. The client connects to a chat server, can send and receive chat messages.
The chat protocol is described in the section “Chat protocol” - it describes protocol for both the server and the client. To get points in this part, implement the client side of the chat. 
For testing, we provide a chat server. It is available at host datakomm.work, TCP port 1300. You can connect your client to it for testing.

The provided template (available in this GIT repository, ChatClient folder) uses code with loose coupling.
The logic is provided by Socket, InputStream, OutputStream and some other classes. 
Class TextMessage is used for data storage. To abstract the complexity, a facade class is provided: TcpClient. Is uses the facade pattern.  It hides the complexity of the chat protocol and provides a generic interface with methods such as connect(host, port), tryLogin(username) etc. Presentation-layer classes should only call facade object methods, no socket functions directly. 

The chat protocol is asynchronous - sometimes messages from the server can come without a message from the client. I.e., it does not follow a strict pattern of “client sends, server sends, client sends, server sends, … “. It can also happen that ”client sends, server sends, server sends, server sends, client sends”, etc. The reason - it is not determined when other users will send a chat message. Therefore, the Observer pattern is used here as well. To make the TCPClient independent from the GUI class, upon reception of a message from the server, the TCPClient sends a notification to all listeners. GUI can be one listener, so can any other class who wants to receive updates, such as “login successful”, “incoming message received”, etc.

Because the message reception is non-determined and should not block the GUI, messages are received from the server on another thread. When the GUI receives messages, we make sure that updates to the GUI (such as adding a message to the chat window, etc) happen in the JavaFX GUI thread: we call the UI updating code within Platform.runLater() method. 
Read the provided template carefully before writing any code on your own! There are many pieces of code which can save you time and avoid writing things from scratch. This approach is typical in real industrial projects as well. You rarely write something from scratch. Reading existing code is an important skill. 
Architecture of the application is shown in the following figure:

This architecture should be familiar to you from the Object-Oriented programming course:
The data model layer contains data structures stored and exchanged by system components. Here we have only one structure: TextMessage. It represents one chat message.
Business logic layer provides functions of the logic: connection, sending messages, receiving messages etc.
Presentation layer provides user interface. In the template you have GUI using JavaFX. One can replace this part with any other interface: textual commands (textual menu that you used in the OOP course), chatbots etc. The presentation layer depends on both data model and business logic components. But there are no dependencies in the opposite direction: you could delete the GUI classes and the rest of the project would still work.

Here are some rules to make sure you keep the loose coupling:
- The GUI should not call any methods on sockets directly. GUI will hold a reference to a facade object: TcpClient. 
- GUI is allowed to call methods on the facade object, but no socket or stream stuff directly! 
- GUI class must also implement the ChatListener methods. These methods will be called when messages from the server are received. 
- GUI must react on events received from the server: login success, incoming message etc.
- The TCPClient should not call any methods on GUI. It can call methods on ChatListener objects that subscribe to it. 

Essentially - no class or interface should depend on the GUIController class (except the main app, which is also part of the presentation layer)! I.e., you should be able to delete the GUIController.java and App.java files from the project and all other classes should still compile without errors.
Socket, BufferedReader, PrintWriter, InputStream, and OutputStream are already implemented in the Java core libraries, we just use them in our projects.

While the GUI part of the project is already implemented,  you should understand the workings of the GUI as well. In the demo to the teacher you should be able to also explain what happens in the GUI class. An example question from the teacher may be “Show me what happens when you press on “Login” button!” You should be able to explain how GUI reacts on the click (where the ActionListener is), how it calls method(s) from the TcpClient and what TcpClient does.
Setup

You should continue to work on the template code you got from the GIT repository. Open project “ChatClient” in Netbeans. You will see a runnable application that has a GUI. It is written using JavaFX which you should be familiar with. Explore the code first before you start writing anything on your own. Try to understand the meaning of the different methods. Look at the TcpClient class. You will fill in your code here.

It is suggested to make a commit in the GIT after each implemented step. Whether you create a separate feature branch for every step, or it is enough to have one branch per group member - up to you.

[Here is the full document with the task](https://docs.google.com/document/d/1BphHxfR2j6ksbR_N2d9yArZ-7-dICXh812O6Wd--3fw/edit#)