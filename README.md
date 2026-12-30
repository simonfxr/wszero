# Lightweight WebSocket Library for Go

This is a high-performance, lightweight WebSocket library for Go.

## Features

- High performance, usually several times faster than other tested libraries (see below)
- Zero allocations
- Zero copy [writev](https://pkg.go.dev/net#Buffers) path when writing fragments 
- Support for both client and server implementations
- Customizable buffer pool for efficient memory management
- High level API heavily inspired by the popular [gorilla/websocket](https://github.com/gorilla/websocket)
- Message compression (permessage-deflate, [RFC 7692](https://www.rfc-editor.org/rfc/rfc7692)), without context takeover
- No third party dependencies
- Tested with [autobahn-testsuite](https://github.com/crossbario/autobahn-testsuite)

## Missing features

- UTF-8 validation of text messages, this can be handled at the application layer

## Installation

To install the library, use `go get`:

```bash
go get github.com/simonfxr/wszero
```

## Quick Start

### Server Example

Here's a simple example of how to create a WebSocket server:

```go
package main

import (
	"log"
	"net/http"

	"github.com/simonfxr/wszero"
)

func main() {
	upgrader := &wszero.Upgrader{}

	http.HandleFunc("/ws", func(w http.ResponseWriter, r *http.Request) {
		conn, err := upgrader.Upgrade(w, r, nil)
		if err != nil {
			log.Println("Upgrade error:", err)
			return
		}
		defer conn.Close()

		for {
			messageType, p, err := conn.ReadMessage()
			if err != nil {
				log.Println("Read error:", err)
				return
			}
			if err := conn.WriteMessage(messageType, p); err != nil {
				log.Println("Write error:", err)
				return
			}
			// (optional) return buffer to the pool
			conn.BufferPool().PutBuffer(p)
		}
	})

	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Client Example

Here's how to create a WebSocket client:

```go
package main

import (
	"context"
	"github.com/simonfxr/wszero"
	"log"
)

func main() {
	dialer := wszero.DefaultDialer

	conn, _, err := dialer.DialContext(context.Background(), "ws://localhost:8080/ws", nil)
	if err != nil {
		log.Fatal("Dial error:", err)
	}
	defer conn.Close()

	err = conn.WriteMessageString(wszero.TextMessage, "Hello, WebSocket!")
	if err != nil {
		log.Fatal("Write error:", err)
	}

	_, message, err := conn.ReadMessage()
	if err != nil {
		log.Fatal("Read error:", err)
	}

	log.Printf("Received: %s", message)
}
```

To send JSON as a text message, call `conn.WriteJSON(v)`. To decode the next
JSON message into a value, call `conn.ReadJSON(&v)`.

To negotiate compression with the peer, set `EnableCompression: true` in the
`ConnOpts` of the `Upgrader` or `Dialer`.

When the peer sends a close frame, the connection is closed without a reply by
default. Set `EchoClose: true` in the `ConnOpts` to answer with a close frame as
required by RFC 6455. Without it, browsers report an unclean close (code 1006).

## Documentation

For detailed documentation, please refer to the [GoDoc](https://pkg.go.dev/github.com/simonfxr/wszero) page.

## Autobahn Testsuite

The implementation passes all tests in the [Autobahn Testsuite](https://github.com/crossbario/autobahn-testsuite) including the compression tests, except those for UTF-8 validation of text messages (section 6), which is not implemented. Clean closing handshakes require the `EchoClose` option.

## Benchmarks comparisons with other implementations

Benchmark results on an AMD Ryzen 9 9900X using go 1.27.5, fastest of 8 runs.

### WriteMessage benchmarks

```
BenchmarkWriteMessage/wszero[msgsz=2]-24             513.1 ns/op       3.90 MB/s        0 B/op    0 allocs/op
BenchmarkWriteMessage/websocket[msgsz=2]-24          695.9 ns/op       2.87 MB/s       76 B/op    3 allocs/op
BenchmarkWriteMessage/gobwas[msgsz=2]-24              1073 ns/op       1.86 MB/s       40 B/op    3 allocs/op
BenchmarkWriteMessage/nhooyr[msgsz=2]-24              1297 ns/op       1.54 MB/s        0 B/op    0 allocs/op

BenchmarkWriteMessage/wszero[msgsz=128]-24           564.6 ns/op     226.71 MB/s        0 B/op    0 allocs/op
BenchmarkWriteMessage/websocket[msgsz=128]-24        717.9 ns/op     178.30 MB/s       76 B/op    3 allocs/op
BenchmarkWriteMessage/gobwas[msgsz=128]-24            1083 ns/op     118.19 MB/s       40 B/op    2 allocs/op
BenchmarkWriteMessage/nhooyr[msgsz=128]-24            1309 ns/op      97.81 MB/s        0 B/op    0 allocs/op

BenchmarkWriteMessage/wszero[msgsz=32768]-24          1115 ns/op   29397.39 MB/s        0 B/op    0 allocs/op
BenchmarkWriteMessage/websocket[msgsz=32768]-24       8625 ns/op    3799.00 MB/s      105 B/op   10 allocs/op
BenchmarkWriteMessage/gobwas[msgsz=32768]-24          3725 ns/op    8796.68 MB/s       40 B/op    2 allocs/op
BenchmarkWriteMessage/nhooyr[msgsz=32768]-24          9319 ns/op    3516.14 MB/s        1 B/op    0 allocs/op

BenchmarkWriteMessage/wszero[msgsz=262144]-24         7745 ns/op   33847.48 MB/s        0 B/op    0 allocs/op
BenchmarkWriteMessage/websocket[msgsz=262144]-24     67012 ns/op    3911.90 MB/s      328 B/op   66 allocs/op
BenchmarkWriteMessage/gobwas[msgsz=262144]-24        35657 ns/op    7351.72 MB/s   262184 B/op    3 allocs/op
BenchmarkWriteMessage/nhooyr[msgsz=262144]-24        62390 ns/op    4201.67 MB/s        0 B/op    0 allocs/op
```

### ReadMessage benchmarks

```
BenchmarkReadMessage/client/wszero[msgsz=2]-24                     18.33 ns/op     218.20 MB/s        0 B/op    0 allocs/op
BenchmarkReadMessage/client/websocket[msgsz=2]-24                  75.04 ns/op      53.31 MB/s      520 B/op    2 allocs/op
BenchmarkReadMessage/client/gobwas[msgsz=2]-24                     805.0 ns/op       4.97 MB/s      720 B/op    3 allocs/op
BenchmarkReadMessage/client/nhooyr[msgsz=2]-24                      1204 ns/op       3.32 MB/s      512 B/op    1 allocs/op

BenchmarkReadMessage/client/wszero[msgsz=128]-24                   38.64 ns/op    3415.95 MB/s        0 B/op    0 allocs/op
BenchmarkReadMessage/client/websocket[msgsz=128]-24                94.80 ns/op    1392.48 MB/s      520 B/op    2 allocs/op
BenchmarkReadMessage/client/gobwas[msgsz=128]-24                    1134 ns/op     116.37 MB/s      720 B/op    3 allocs/op
BenchmarkReadMessage/client/nhooyr[msgsz=128]-24                    1227 ns/op     107.59 MB/s      512 B/op    1 allocs/op

BenchmarkReadMessage/client/wszero[msgsz=32768]-24                  1641 ns/op   19966.84 MB/s        0 B/op    0 allocs/op
BenchmarkReadMessage/client/websocket[msgsz=32768]-24               9110 ns/op    3597.50 MB/s    80776 B/op   16 allocs/op
BenchmarkReadMessage/client/gobwas[msgsz=32768]-24                 11675 ns/op    2807.01 MB/s    80976 B/op   17 allocs/op
BenchmarkReadMessage/client/nhooyr[msgsz=32768]-24                 22405 ns/op    1462.73 MB/s    80768 B/op   15 allocs/op

BenchmarkReadMessage/server-randmask/wszero[msgsz=2]-24            20.52 ns/op     389.91 MB/s        0 B/op    0 allocs/op
BenchmarkReadMessage/server-randmask/websocket[msgsz=2]-24         77.64 ns/op     103.05 MB/s      520 B/op    2 allocs/op
BenchmarkReadMessage/server-randmask/gobwas[msgsz=2]-24             1141 ns/op       7.01 MB/s      752 B/op    4 allocs/op
BenchmarkReadMessage/server-randmask/nhooyr[msgsz=2]-24             1222 ns/op       6.55 MB/s      512 B/op    1 allocs/op

BenchmarkReadMessage/server-randmask/wszero[msgsz=128]-24          42.55 ns/op    3196.08 MB/s        0 B/op    0 allocs/op
BenchmarkReadMessage/server-randmask/websocket[msgsz=128]-24       108.9 ns/op    1248.68 MB/s      520 B/op    2 allocs/op
BenchmarkReadMessage/server-randmask/gobwas[msgsz=128]-24           1171 ns/op     116.17 MB/s      752 B/op    4 allocs/op
BenchmarkReadMessage/server-randmask/nhooyr[msgsz=128]-24           1243 ns/op     109.45 MB/s      512 B/op    1 allocs/op

BenchmarkReadMessage/server-randmask/wszero[msgsz=32768]-24         2398 ns/op   13667.04 MB/s        1 B/op    0 allocs/op
BenchmarkReadMessage/server-randmask/websocket[msgsz=32768]-24     10176 ns/op    3221.05 MB/s    80776 B/op   16 allocs/op
BenchmarkReadMessage/server-randmask/gobwas[msgsz=32768]-24        13301 ns/op    2464.13 MB/s    81008 B/op   18 allocs/op
BenchmarkReadMessage/server-randmask/nhooyr[msgsz=32768]-24        22360 ns/op    1465.86 MB/s    80768 B/op   15 allocs/op
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the [MIT License](LICENSE).

# Similar projects

Here is a selection of some existing similar projects

- [gorilla/websocket](https://github.com/gorilla/websocket)
- [gobwas/ws](https://github.com/gobwas/ws)
- [nhooyr/websocket](https://github.com/nhooyr/websocket)
