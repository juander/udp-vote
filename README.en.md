# udp-vote

Voting system over UDP in Go, a two-person academic project to observe packet loss.

[Português](README.md)

## Problem

Several clients vote at the same time and need to see the tally. Since UDP guarantees neither delivery nor order, a vote may never arrive and a partial result may be lost.

## Running

Go 1.21, from the repository root.

```bash
go run cmd/server/main.go          # port 9000; voting starts after 5 s and lasts 300 s
go run cmd/client/main.go Alice    # in another terminal
go run test/loadtest.go            # load test, with the server running
```

Client commands: `VOTE A`, `VOTE B`, `VOTE C`, `STATS` and `QUIT`. More in [EXECUCAO.md](EXECUCAO.md) and [UDP and TCP](docs/udp-vs-tcp.md) (both in Portuguese).

## Technical decisions

- Each partial result carries a sequence number so the client can measure loss.
- Partial results go through a 200-slot queue; when it is full, the new one is dropped instead of blocking the server.
- Shared maps are protected by `sync.Mutex`.
- Each identifier can vote only once.

## Known limitations

There is no retransmission or authentication: the identifier is chosen by the client.

## Stack

Go (standard library), UDP, JSON.

## Authorship

Two-person project (2025). Juan Henrique Aguiar Paes wrote most of the server, client and load test; [yLukas077](https://github.com/yLukas077) contributed to the code and documentation.
