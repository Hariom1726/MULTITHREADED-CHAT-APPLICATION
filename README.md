# MULTITHREADED-CHAT-APPLICATION

*NAME* : HARIOM SANJAY MATLANE

*INTERN ID* : CTIS6020

*DOMAIN* : JAVA PROGRAMMING

*DURATION* : 12 WEEKS

*MENTOR* : NEELA SANTOSH

##DESCRIPTION
A Multithreaded Chat Application is a real-time communication system that allows multiple users to send and receive messages simultaneously over a network. This project is developed using the Java programming language and is based on the concept of client-server architecture.

In this application, there are two main components: the Chat Server and the Chat Client. The server acts as the central system that manages all the connections, while clients are the users who connect to the server to communicate with each other.

1)How the System Works
--------------------

When the server program is started, it begins listening on a specific port (for example, port 5000). It continuously waits for new clients to connect. Whenever a new user starts the client program, it tries to connect to the server using the server’s IP address and port number.

Once the connection is established, the server asks the user to enter a username. This username helps identify the user in the chat system. After joining, the server notifies all connected users that a new participant has entered the chat.

The most important feature of this application is multithreading. Each client is handled by a separate thread on the server side. This means multiple users can chat at the same time without interrupting each other. Even if one user is sending or receiving messages, others can continue chatting smoothly.

 2) Message Communication
    ---------------------

When a user types a message in the client application, it is sent to the server. The server then broadcasts this message to all connected clients. Every message is displayed with the username and a timestamp, making the chat more readable and organized.

For example:

[12:30:10] Hari: Hello everyone

This shows the time, sender’s name, and the message content.

 i) Join and Exit Notifications
 ------------------------------

The application also provides system messages when a user joins or leaves the chat. For example:

>>> Hari joined the chat
<<< Hari left the chat

These notifications help users understand who is currently active in the chat room.

Additionally, users can exit the chat by typing a command like "exit", which safely disconnects them from the server.

3) Thread Safety and Stability
   ---------------------------

To manage multiple clients safely, the server uses a synchronized collection (like a thread-safe set). This ensures that multiple threads can access the list of clients without causing errors or conflicts. This makes the system stable and efficient even when many users are connected.

4) Key Features
   ------------
Real-time messaging between multiple users
Multithreaded server for handling multiple clients
Unique username for each user
Broadcast messaging system
Join and leave notifications
Timestamp for each message
Simple and user-friendly console interface
📚 Learning Outcomes

This project helps in understanding important concepts such as:

Socket Programming
Multithreading in Java
Client-Server Architecture
Network Communication
Input/Output Streams

 5) Conclusion
    ----------

The Multithreaded Chat Application is a simple yet powerful project that demonstrates how real-time communication systems work. It is a great example of how multiple users can interact over a network using Java. This project can be further enhanced by adding features like a graphical user interface (GUI), private messaging, file sharing, and database integration.

Overall, this application provides a strong foundation for building advanced communication systems like messaging apps and online collaboration tools.

## OUTPUT
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/b36f6f6c-06f6-4170-a755-d3b75990f40a" />

