# Socket Chat Application

A simple client-server chat application using TCP socket programming in C. The server listens for incoming client connections and enables bidirectional message exchange between a client and server.

## Overview

This project demonstrates socket programming fundamentals using:
- **Transport Protocol**: TCP (Transmission Control Protocol)
- **Communication Model**: Connection-oriented, bidirectional
- **Architecture**: Single client-single server (sequential model)

---

## Detailed Explanation of server.c

### Headers and Macros

- `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`: Standard C libraries for I/O, memory, string operations, and system calls
- `arpa/inet.h`: Required for `sockaddr_in`, `htons()`, `inet_pton()` and internet address manipulation

- `PORT`: Defines the TCP port the server listens on (8080)
- `BUFFER_SIZE`: Maximum size of messages exchanged (1024 bytes)

### Step-by-Step Process

1. **Create Socket** (`socket()`)
   - Creates an AF_INET (IPv4) socket with SOCK_STREAM (TCP)
   - Returns a file descriptor used for subsequent operations

2. **Configure Server Address** (`sockaddr_in`)
   - Sets address family to AF_INET
   - Binds to INADDR_ANY (listens on all available interfaces)
   - Converts port number to network byte order using `htons()`

3. **Bind Socket** (`bind()`)
   - Associates the socket with the specified address and port
   - Allows the server to receive connections on that port

4. **Listen for Connections** (`listen()`)
   - Marks socket as passive (listening mode)
   - Queues up to 1 incoming connection request

5. **Accept Client Connection** (`accept()`)
   - Blocks until a client connects
   - Returns a new socket descriptor for communicating with the client
   - Stores client address information

6. **Chat Loop**
   - Receives messages from client using `recv()`
   - Displays received message
   - Prompts for server input and sends to client using `send()`
   - Loop terminates when client disconnects (recv returns ≤ 0)

7. **Cleanup**
   - Closes both client and server sockets

---

## Detailed Explanation of client.c

### Headers and Macros

Same headers as server, with same `PORT` and `BUFFER_SIZE` definitions

### Step-by-Step Process

1. **Create Socket** (`socket()`)
   - Creates an AF_INET (IPv4) socket with SOCK_STREAM (TCP)
   - Same socket type as server for connection compatibility

2. **Configure Server Address** (`sockaddr_in`)
   - Sets address family to AF_INET
   - Specifies server IP address as "127.0.0.1" (localhost)
   - Converts server port number to network byte order using `htons()`

3. **Connect to Server** (`connect()`)
   - Initiates a TCP connection to the server
   - Blocks until connection is established or fails
   - On success, client is ready to send/receive data

4. **Chat Loop**
   - Prompts user for input using `fgets()`
   - Sends message to server using `send()`
   - Receives server response using `recv()`
   - Displays received message
   - Loop terminates when server closes connection

5. **Cleanup**
   - Closes the socket

---

## Compilation and Execution

### On Linux/Unix/WSL:
```bash
gcc -o server server.c
gcc -o client client.c
```

### Run in separate terminals:
```bash
# Terminal 1 - Start server
./server

# Terminal 2 - Connect client
./client
```

## Key Functions Used

| Function | Purpose |
|----------|---------|
| `socket()` | Create a socket descriptor |
| `bind()` | Bind socket to address and port (server only) |
| `listen()` | Mark socket as listening for connections (server only) |
| `accept()` | Accept incoming client connection (server only) |
| `connect()` | Connect to server (client only) |
| `send()` | Send data over socket |
| `recv()` | Receive data from socket |
| `close()` | Close socket descriptor |

## Notes

- This implementation uses a **blocking I/O model** (operations block until complete)
- Supports **only one client** at a time; server must be restarted for each new client
- All addresses use **localhost (127.0.0.1)** for testing on the same machine
- Message boundaries are preserved with newline characters from user input