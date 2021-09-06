# Getting Started

## Requirements

* Kernel 5.4+
* Go 1.14+
* [BCC tools](https://github.com/iovisor/bcc.git) (#e41f7a3)

## Installation

1. [Install BCC tools](https://github.com/iovisor/bcc/blob/master/INSTALL.md)
2. Run `go build .` or `go install` to build the CatBpf binary. _(When using the latter, the binary is placed at `$GOPATH/bin`)._
