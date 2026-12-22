# udp-vote

Sistema de votação sobre UDP em Go, projeto acadêmico em dupla para observar a perda de pacotes.

[English](README.en.md)

## Problema

Vários clientes votam ao mesmo tempo e precisam ver o placar. Como o UDP não garante entrega nem ordem, um voto pode não chegar e uma parcial pode se perder.

## Como rodar

Go 1.21, a partir da raiz do repositório.

```bash
go run cmd/server/main.go          # porta 9000; a votação começa após 5 s e dura 300 s
go run cmd/client/main.go Alice    # em outro terminal
go run test/loadtest.go            # teste de carga, com o servidor ligado
```

No cliente: `VOTE A`, `VOTE B`, `VOTE C`, `STATS` e `QUIT`. Mais detalhes em [EXECUCAO.md](EXECUCAO.md) e [UDP e TCP](docs/udp-vs-tcp.md).

## Decisões técnicas

- Cada parcial leva um número de sequência, para o cliente medir a perda.
- Parciais saem por uma fila com 200 posições; se encher, a nova é descartada em vez de travar o servidor.
- Os mapas compartilhados são protegidos por `sync.Mutex`.
- Cada identificador vota uma única vez.

## Limites conhecidos

Não há retransmissão nem autenticação: o identificador é escolhido pelo próprio cliente.

## Stack

Go (biblioteca padrão), UDP, JSON.

## Autoria

Projeto em dupla (2025). Juan Henrique Aguiar Paes escreveu a maior parte do servidor, do cliente e do teste de carga; [yLukas077](https://github.com/yLukas077) contribuiu no código e na documentação.
