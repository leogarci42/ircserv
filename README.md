# IRC Server

A lightweight Internet Relay Chat (IRC) server implementation written in C++98. This project implements a fully functional IRC server with support for clients, channels, and IRC protocol commands.

## Features

### Core Functionality
- **Multi-client support**: Handle multiple concurrent clients using poll-based I/O multiplexing
- **Channel management**: Create, join, and manage IRC channels
- **Client authentication**: Password-protected server with client registration flow (PASS, NICK, USER)
- **Private messaging**: Direct client-to-client messaging
- **Channel operations**: Topic management, user modes, kick functionality, invitations

### Implemented IRC Commands
- **NICK**: Set or change user nickname
- **USER**: Register user information
- **PASS**: Authenticate with server password
- **PING**: Server keep-alive mechanism
- **PRIVMSG**: Send messages to users or channels
- **JOIN**: Join IRC channels
- **KICK**: Remove users from channels
- **TOPIC**: View or modify channel topic
- **MODE**: Modify user and channel modes
- **INVITE**: Send channel invitations
- **QUIT**: Disconnect from server
- **WHOIS**: Query user information

## Project Structure

```
irc/
├── Makefile                 # Build configuration
├── includes/                # Header files
│   ├── server.hpp          # Server core
│   ├── client.hpp          # Client representation
│   ├── channel.hpp         # Channel management
│   ├── Client_handler.hpp  # Command dispatcher
│   ├── ACommand.hpp        # Command base class
│   └── [Command].hpp       # Individual command headers
└── src/                     # Source files
    ├── main.cpp            # Entry point
    ├── server.cpp          # Server implementation
    ├── client.cpp          # Client implementation
    ├── channel.cpp         # Channel implementation
    ├── Client_handler.cpp  # Command handler
    └── commands/           # Command implementations
        ├── ACommand.cpp
        ├── [Command].cpp   # Individual command implementations
        └── ...
```

## Requirements

- C++98 compatible compiler (g++, clang++)
- Unix-like system (Linux, macOS) with POSIX socket support
- Make

## Building

```bash
cd irc
make        # Build the executable
make clean  # Remove object files
make fclean # Remove all build artifacts
make re     # Rebuild from scratch
```

The build produces an executable named `ircserv`.

## Usage

```bash
./ircserv <port> <password>
```

### Parameters
- `<port>`: The port number for the server to listen on (e.g., 6667 for standard IRC)
- `<password>`: The password required for clients to connect

### Example
```bash
./ircserv 6667 mypassword
```

## Client Connection

Connect using any IRC client:

```bash
# Using nc (netcat) for testing
nc localhost 6667

# Using a standard IRC client
irssi -c localhost -p 6667 -w mypassword
```

## Technical Details

### Architecture
- **Poll-based I/O**: Uses `poll()` for efficient multi-client handling
- **Command pattern**: Abstract base class `ACommand` with specialized implementations for each IRC command
- **Client state management**: Clients progress through registration states (PENDING → AUTHENTICATED → REGISTERED)
- **Channel architecture**: Independent channel objects manage membership and modes

### Security
- Server password authentication required before client registration
- Nickname uniqueness enforcement
- Command validation before execution

### Standards
- Implements core IRC protocol (RFC 1459)
- C++98 standard compliance
- POSIX socket programming

## Compilation Flags

```
-Wall -Wextra -Werror    # Strict warnings as errors
-std=c++98               # C++98 standard
-g                       # Debug symbols
-I includes              # Include path
```

## Signal Handling

The server gracefully handles termination:
- `SIGINT` (Ctrl+C): Graceful shutdown
- `SIGTERM`: Graceful shutdown

## Author

Built as part of the 42 school common-core curriculum (IRC project).

## License

This project is provided as-is for educational purposes.
