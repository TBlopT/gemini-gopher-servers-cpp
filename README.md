# Gemini & Gopher Protocol Servers (C++)

![C++](https://img.shields.io/badge/C%2B%2B-14-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-sockets-FCC624?style=flat-square&logo=linux&logoColor=black)
![OpenSSL](https://img.shields.io/badge/TLS-OpenSSL-721412?style=flat-square&logo=openssl&logoColor=white)
![CMake](https://img.shields.io/badge/build-CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

Two small-internet protocol servers written in C++ on top of raw POSIX TCP sockets:

- **Gopher** ([RFC 1436](https://www.rfc-editor.org/rfc/rfc1436)): selector-based requests, tab-delimited menus generated from the filesystem, file transfer.
- **Gemini**: `gemini://` URL requests, status codes, MIME types and gemtext, with **optional TLS** through OpenSSL.

## Features

- TCP listener with OS-assigned or fixed port (`socket` / `bind` / `listen` / `getsockname`)
- One thread per connection
- Path sanitisation to block directory traversal
- Automatic Gopher menus from directory listings
- Gemini responses with status line and MIME type
- `--tls` flag for encrypted Gemini connections

## Build

Requires a C++14 compiler, CMake 3.13+ and OpenSSL development headers (`libssl-dev`).

```bash
cd protocol_server_cpp
cmake -S . -B build
cmake --build build
```

## Run

```bash
./build/protocol_server gopher 7070          # Gopher on port 7070
./build/protocol_server gemini 1965          # Gemini, plain TCP
./build/protocol_server gemini 1965 --tls    # Gemini over TLS (needs cert.pem / key.pem)
```

Quick test:

```bash
printf "/\r\n" | nc localhost 7070
printf "gemini://localhost/index.gmi\r\n" | openssl s_client -quiet -connect localhost:1965
```

See [`TLS_SETUP.md`](TLS_SETUP.md) to generate a self-signed certificate, [`PROTOCOLS.md`](PROTOCOLS.md) for protocol notes and [`TESTING.md`](TESTING.md) for test scenarios. Sample content to serve lives in [`demo/`](demo).

## Project structure

```
protocol_server_cpp/
├── protocol_server.cpp     # entry point and CLI
├── ProtocolServer.*        # base TCP server
├── GopherServer.*          # Gopher server
├── GopherConnection.*      # Gopher request handling
├── GeminiServer.*          # Gemini server
├── GeminiConnection.*      # Gemini request handling + TLS
└── common.h                # shared helpers
```

## Context

Built for the *Redes y Sistemas Distribuidos* course (B.Sc. Computer Engineering, Universidad de La Laguna). The course provided the project skeleton, specification and helper code; I implemented the socket layer and the Gopher and Gemini request handlers, including TLS support.
