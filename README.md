# ft_irc — Non-Blocking C++98 IRC Server

[![C++98](https://img.shields.io/badge/C%2B%2B-98-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Linux epoll](https://img.shields.io/badge/I%2FO-epoll()%20Multiplexing-FCC624?logo=linux&logoColor=black)](https://man7.org/linux/man-pages/man7/epoll.7.html)
[![42 Network](https://img.shields.io/badge/42%20Network-1337%20School-00BABC)](https://1337.ma/)
[![License: MIT](https://img.shields.io/badge/License-MIT-00BABC.svg)](LICENSE)

An **RFC 1459-inspired Internet Relay Chat (IRC) server** built from scratch in **strict C++98** (`-Wall -Wextra -Werror`) using POSIX TCP sockets, non-blocking I/O (`fcntl` + `O_NONBLOCK`), and Linux **`epoll()`** event multiplexing. Engineered to handle multiple concurrent clients, partial TCP buffers, channel operators, and real-time message broadcasting in a single-threaded event loop without blocking.

---

## Architecture

```mermaid
flowchart LR
    Clients["Concurrent IRC Clients\n(irssi / WeeChat / netcat)"] -->|"TCP Stream (Non-Blocking)"| Socket["Listening Socket\n(AF_INET / SO_REUSEADDR)"]
    Socket --> Epoll["Linux epoll() Event Loop\n(epoll_create1 / epoll_wait)"]
    Epoll --> Server["server::handle_request()"]
    Server --> Manager["ClientManager\n(FD -> Client State & Buffers)"]
    Manager --> Parser["Command Dispatch Map\n(PASS, NICK, USER, JOIN, PRIVMSG...)"]
    Parser --> Channels["Channel Registry\n(Operators, Topics, Modes, Invite Lists)"]
    Channels -->|"Broadcast / Direct Reply"| Clients
```

---

## Core Engineering Highlights

- **Single-Threaded Non-Blocking Multiplexing:** Uses `epoll_create1()`, `epoll_ctl()`, and `epoll_wait()` with `O_NONBLOCK` client/server file descriptors to serve concurrent connections with zero busy-waiting and zero threading overhead.
- **Command Dispatch Architecture:** Maps incoming RFC 1459 commands directly to handler methods via an internal command dispatch map (`PASS`, `NICK`, `USER`, `JOIN`, `PART`, `PRIVMSG`, `KICK`, `INVITE`, `TOPIC`, `MODE`, `QUIT`).
- **Channel & Operator Controls:** Supports multi-user channels, channel operator privileges (`+o`), invite-only rooms (`+i`), topic lock (`+t`), channel key/password (`+k`), and user limits (`+l`).
- **Graceful Signal Handling:** Catches termination signals cleanly (`SIGINT` / `SIGQUIT`) to close sockets and release resources without leaks.
- **Strict C++98 Compliance:** Compiles cleanly with `-Wall -Wextra -Werror -std=c++98` and zero external dependencies.

---

## Supported IRC Commands

| Command | Usage | Description |
| :--- | :--- | :--- |
| `PASS` | `PASS <password>` | Authenticate connection against the server password |
| `NICK` | `NICK <nickname>` | Set or change client nickname with collision checks |
| `USER` | `USER <user> <mode> <unused> :<realname>` | Complete client registration |
| `JOIN` | `JOIN <#channel> [key]` | Join or create a channel |
| `PART` | `PART <#channel> [:reason]` | Leave a channel |
| `PRIVMSG` | `PRIVMSG <target> :<message>` | Send a direct message to a user or broadcast to a channel |
| `KICK` | `KICK <#channel> <user> [:comment]` | Eject a client from a channel (operator only) |
| `INVITE` | `INVITE <nickname> <#channel>` | Invite a user to an invite-only channel (operator only) |
| `TOPIC` | `TOPIC <#channel> [:new topic]` | View or update channel topic |
| `MODE` | `MODE <#channel> <+|-i|t|k|o|l> [arg]` | Manage channel modes and operator status |
| `QUIT` | `QUIT [:message]` | Disconnect cleanly and notify peers |

---

## Build & Run

```bash
# Compile with strict C++98 flags
make

# Launch the IRC server on a chosen port with a connection password
./ircserv 6667 mypassword
```

### Quick Test with `nc` (Netcat) or `irssi`

```bash
# Connect via netcat
nc 127.0.0.1 6667
PASS mypassword
NICK nabil
USER nabil 0 * :Nabil Baghoughi
JOIN #general
PRIVMSG #general :Hello from ft_irc!
```

```bash
# Or connect using irssi
irssi -c 127.0.0.1 -p 6667 -w mypassword -n nabil
```

---

## Repository Layout

```text
.
├── Makefile
├── IRC/
│   ├── ircserv.cpp       # Entry point & argument validation
│   ├── server.hpp/.cpp   # TCP socket setup & epoll() event loop
│   └── channel.hpp/.cpp  # Channel state, modes & member management
├── client.hpp/.cpp       # Client registration & RFC command handlers
├── clientM.hpp/.cpp      # Active client registry & FD lifecycle manager
└── utils.cpp             # Parsing & string utilities
```

---

## License

MIT © [Nabil Baghoughi](https://github.com/Nabil-777)
