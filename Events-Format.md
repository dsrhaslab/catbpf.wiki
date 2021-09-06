# Events Structs

## Events IDs

| Event          | ID | Event          | ID | Event     | ID |
|----------------|----|----------------|----|-----------|----|
| PROCESS_CREATE | 1  | SOCKET_SEND    | 8  | DSK_WRITE | 21 |
| PROCESS_START  | 2  | SOCKET_RECEIVE | 9  | DSK_READ  | 22 |
| PROCESS_END    | 3  | SOCKET_CONNECT | 11 | DSK_OPEN  | 23 |
| PROCESS_JOIN   | 4  | SOCKET_ACCEPT  | 12 | DSK_CLOSE | 24 |


## Common fields
### EventContext
Gathers all the contextual information of a request.
```
type EventContext struct {
	Ktime     uint64 `json:"timestamp"`                       // Timestamp of the request
	Etype     uint32 `json:"type"`                            // Type of request
	Thread    string `json:"thread"`                          // Thread that issued the request
	Tgid      uint32 `json:"pid,omitempty"`                   // Process ID of the request
	ExtraData `json:"data,omitempty"`                         // Extra data           
}
```

### ExtraData 
Gathers some extra information.
```
type ExtraData struct {
	Host      string   `json:"host,omitempty"`                // Host name
	Comm      string   `json:"comm,omitempty"`                // Command that issued the request
	Msg       string   `json:"msg,omitempty"`                 // Request's content (optional)
	MsgLen    uint64   `json:"msg_len,omitempty"`             // Request's content size (optional)
	Signature []uint64 `json:"signature,omitempty"`           // Signature of the request's content (optional)
}
```

## Disk-related fields
### FileData 
Gathers information related to the file being processed by the request.
```
type FileData struct {
	Filename       string `json:"filename,omitempty"`         // Path of the file being proccessed by the request (optional)
	FileDescriptor uint64 `json:"fd"`                         // Descriptor of the file being proccessed by the request
	Offset         *int64 `json:"offset,omitempty"`           // Offset (optional)
}
```

### EventDisk 
Representation of a **disk event**, containing the contextual information and the file information.
```
type EventDisk struct {
	EventContext                                        
	*FileData `json:",omitempty"`
}
```

### EventDiskWriteRead
Representation of a **disk event with content** (_e.g., write and read_).
```
type EventDiskWriteRead struct {
	EventDisk
	Size           int32 `json:"size"`                        // Size of data being read/written
	Returned_value int32 `json:"returned_value"`              // Return value of the request
}
```

## Socket-related fields
### SocketData
Gathers information related to the socket being used by the request.
```
type SocketData struct {
	Socket     string   `json:"socket,omitempty"`.            // String identifying the socket
	SocketType string   `json:"socket_type"`                  // Socket type (e.g., TCP, UDP)
	Src        string   `json:"src"`                          // Source address
	SrcPort    uint16   `json:"src_port"`.                    // Source port
	Dst        string   `json:"dst"`                          // Destination address
	DstPort    uint16   `json:"dst_port"`                     // Destination port
}
```

### EventSocket
Representation of a **socket event**, containing the contextual information and the socket information.
```
type EventSocket struct {
	EventContext
	SocketData
}
```

### EventSocketSendRecv
Representation of a **socket event with content** (_e.g., send and recv_).
```
type EventSocketSendRecv struct {
	EventSocket
	Size           int32 `json:"size"`                       // Size of data being read/written
	Returned_value int32 `json:"returned_value,omitempty"`   // Return value of the request
}
```

## Process-related fields
### EventProcess
Representation of a **process event**, containing the contextual information and, when applicable, the child process ID.
```
type EventProcess struct {
	EventContext
	Child uint32 `json:"child,omitempty"`                    // Process ID of child process  (optional)
}
```

# Events Examples

## Examples of Socket requests

### EventSocketSendRecv (_**connect event**_)

```
{
    "timestamp": "14438839074645327",
    "type": "CONNECT",
    "thread": "cloud125.cluster.lsd.di.uminho.pt.",
    "pid": 1884449,
    "data":
    {
        "host": "cloud125.cluster.lsd.di.uminho.pt.",
        "comm": "Thread-4"
    },
    "src": "192.168.112.125",
    "src_port": 41366,
    "dst": "192.168.112.127",
    "dst_port": 50010,
    "socket": "192.168.112.125:41366-192.168.112.127:50010",
    "socket_type": "TCP"
}
```

### EventSocketSendRecv (_**send event**_)

```
{
    "timestamp": "8046649941381673",
    "type": 8,
    "thread": "cloud131.cluster.lsd.di.uminho.pt.",
    "pid": 1461837,
    "data":
    {
        "host": "cloud131.cluster.lsd.di.uminho.pt.",
        "comm": "IPC Parameter S",
        "signature":
        [
            85432844668657536,
            65494594075098952,
            9193262858135918,
            12403491808855448,
            3642588077183687,
            139679349391803680,
            30789402176441980,
            27477800797214644,
            15873265147973024,
            349350383801757
        ]
    },
    "src": "192.168.112.131",
    "src_port": 37250,
    "dst": "192.168.112.120",
    "dst_port": 54310,
    "socket": "192.168.112.120:54310-192.168.112.131:37250",
    "socket_type": "TCP",
    "size": 416,
    "returned_value": 416
}
```

## Examples of Disk requests 

### EventDisk (_**open event**_)

```
{
    "timestamp": "14438839006328994",
    "type": 23,
    "thread": "cloud125.cluster.lsd.di.uminho.pt.",
    "pid": 1884449,
    "data":
    {
        "host": "cloud125.cluster.lsd.di.uminho.pt.",
        "comm": "java"
    },
    "filename": "/home/gsd/tania/random4KB.txt",
    "fd": 204
}
```

### EventDiskWriteRead (_**write event**_)

```
{
    "timestamp": "11588993250872344",
    "type": 21,
    "thread": "cloud127.cluster.lsd.di.uminho.pt.",
    "pid": 1811419,
    "data":
    {
        "host": "cloud127.cluster.lsd.di.uminho.pt.",
        "comm": "DataXceiver for",
        "signature":
        [
            3283915838283013,
            44647331546690224,
            13085417917446312,
            11976407148143112,
            24389953056576416,
            2546633300828169,
            7414187064169786,
            16175184604131320,
            1045806829125500,
            5614022032785201
        ]
    },
    "size": 4096,
    "returned_value": 4096,
    "filename": "/local/hadoop_store/hdfs/datanode/current/BP-765895417-192.168.112.120-1608308385567/current/rbw/blk_1073741825",
    "fd": 302,
}
```