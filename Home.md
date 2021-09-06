# Welcome to CatBpf

CatBpf is a content-aware tracer implemented in GO that uses eBPF technology to capture applications' requests (_e.g., fork, sock_sendmsg, write_). 
It instruments specific system calls and kernel functions (using tracepoints and kprobes) to gather relevant data. 
It mainly collects events related to socket connections (_connect, accept, send, receive_), storage events (_open, read, write_), and process events (_start, end, fork, join_).

## Features 

* Collection of requests content (e.g., write buffers)
* Summarization of the requests' content for storage space savings purposes
* The use of eBpf technology offers a more acceptable performance overhead (comparing with Strace)

## How it works

CatBpf's architecture has two main components: the _collector_ and the _handler_. The _collector_ module runs at the kernel space and uses the eBPF technology to intercept the application's requests. The _handler_ module polls the events (submitted by the _collector_) from a ring buffer and parses and saves them to a file (_CATlog_).

<p align="center">
  <img width="800" src="https://github.com/taniaesteves/catbpf/blob/119c26288e2f111c6e9bae2277556dc4e88f4b4d/CatBpf-architecture.png?raw=true">
</p>

CatBpf has the option to summarize the contents of the requests' buffers and save only its signatures. This summarization process is done at the SigComp submodule.
