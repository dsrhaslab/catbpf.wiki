## Examples of Socket requests

<details open>
<summary>Connect event</summary>

Example of a `connect` (ID = 11) event issued by command `wget` on host `cloud126.cluster.lsd.di.uminho.pt.`. The connect request was issued from IP address `192.168.112.126` with port number `51551` to IP address `142.250.200.132` with port number `0`.

```
{
    "timestamp": 705184068071884,
    "type": 11,
    "thread": "19429@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19429,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "wget"
    },
    "socket": "192.168.112.126:51551-142.250.200.132:0",
    "socket_type": "UDP",
    "src": "192.168.112.126",
    "src_port": 51551,
    "dst": "142.250.200.132",
    "dst_port": 0
}
```
</details>

<details open>
<summary>Accept event</summary>

Example of a `accept` (ID = 12) event issued by command `nc` on host `cloud126.cluster.lsd.di.uminho.pt.`. The accept request was issued from IP address `192.168.112.128` with port number `49640` to IP address `192.168.112.126` with port number `5000`.

```
{
    "timestamp": 705587015922134,
    "type": 12,
    "thread": "19483@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19483,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "nc"
    },
    "socket": "192.168.112.126:5000-192.168.112.128:49640",
    "socket_type": "TCP",
    "src": "192.168.112.128",
    "src_port": 49640,
    "dst": "192.168.112.126",
    "dst_port": 5000
}
```
</details>

<details open>
<summary>Send event</summary>

Example of a `send` (ID = 8) event issued by command `wget` on host `cloud126.cluster.lsd.di.uminho.pt.`. A message with `141` bytes was sent from IP address `192.168.112.126` with port number `57766` to IP address `142.250.200.132` with port number `80`. The field `data.signature` contains the signature of the message sent.

```
{
    "timestamp": 705184083097755,
    "type": 8,
    "thread": "19429@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19429,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "wget",
        "signature":
        [
            83640762789970899,
            32767833718635469,
            235865622958638875,
            93221454205816753,
            649150210134682200,
            273834051366865449,
            361705322521266637,
            6743855267936223,
            47206123953505613,
            106976313654725929
        ]
    },
    "socket": "192.168.112.126:57766-142.250.200.132:80",
    "socket_type": "TCP",
    "src": "192.168.112.126",
    "src_port": 57766,
    "dst": "142.250.200.132",
    "dst_port": 80,
    "size": 141,
    "returned_value": 141
}
```
</details open>

<details open>
<summary>Receive event</summary>

Example of a `receive` (ID = 9) event issued by command `nc` on host `cloud126.cluster.lsd.di.uminho.pt.`. A message with the content `"ola\n"` was sent from IP address `192.168.112.128`with port number `49642` to IP address `192.168.112.126` with port number `5000`.

```
{
    "timestamp": 705744483587430,
    "type": 9,
    "thread": "19525@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19525,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "nc",
        "msg": "ola\n",
        "msg_len": 4
    },
    "socket": "192.168.112.126:5000-192.168.112.128:49642",
    "socket_type": "TCP",
    "src": "192.168.112.128",
    "src_port": 49642,
    "dst": "192.168.112.126",
    "dst_port": 5000,
    "size": 16384,
    "returned_value": 4
}
```
</details>

## Examples of Disk requests 

<details open>
<summary>Open event</summary>

Example of a `open` (ID = 23) event issued by command `wget` on host `cloud126.cluster.lsd.di.uminho.pt.`. The request openned a file with the descriptor `3` and path `/usr/lib/x86_64-linux-gnu/libc-2.31.so`.

```
{
    "timestamp": 705184298045300,
    "type": 23,
    "thread": "19429@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19429,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "wget"
    },
    "filename": "/tmp/index.html",
    "fd": 4
}
```
</details>

<details open>
<summary>Write event</summary>

Example of a `write` (ID = 21) event issued by command `wget` on host `cloud126.cluster.lsd.di.uminho.pt.`. The request wrote `4096` bytes to a file with the descriptor `4` and path `/tmp/index.html`. The field `data.signature` contains the signature of the content written.

```
{
    "timestamp": 705184298167200,
    "type": 21,
    "thread": "19429@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19429,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "wget",
        "signature":
        [
            18410717155939126,
            20198927875931721,
            3267581466686659,
            24798225990174159,
            2565809113011711,
            2448090329529953,
            8937478008764,
            1078671517962657,
            4064212288180729,
            8786778262218309
        ]
    },
    "filename": "/tmp/index.html",
    "fd": 4,
    "size": 4096,
    "returned_value": 4096
}
```
</details>

<details open>
<summary>Read event</summary>

Example of a `read` (ID = 22) event issued by command `wget` on host `cloud126.cluster.lsd.di.uminho.pt.`. The request read `784` bytes from offset `64` of the file with the descriptor `3` and path `/usr/lib/x86_64-linux-gnu/libc-2.31.so`. The field `data.signature` contains the signature of the content read.


```
{
    "timestamp": 705184058246993,
    "type": 22,
    "thread": "19429@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19429,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "wget",
        "signature":
        [
            13817741987825665,
            1376132087227077081,
            23187736286598113,
            18072898553114985,
            49441849050083857,
            260578758843784529,
            87660654735981886,
            769561081648288807,
            38422213942990134,
            56414267717938501
        ]
    },
    "filename": "/usr/lib/x86_64-linux-gnu/libc-2.31.so",
    "fd": 3,
    "offset": 64,
    "size": 784,
    "returned_value": 784
}
```
</details>