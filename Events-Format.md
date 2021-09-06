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

