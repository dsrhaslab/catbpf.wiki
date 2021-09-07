## Examples of Socket requests

<details open>
<summary>Connect event</summary>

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
</details>

<details open>
<summary>Send event</summary>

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
</details open>

## Examples of Disk requests 

<details open>
<summary>Open event</summary>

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
</details>

<details open>
<summary>Write event</summary>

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
</details>