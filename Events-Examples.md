## Examples of Socket requests

<details open>
<summary>Connect event</summary>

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

```
{
    "timestamp": 705184297817372,
    "type": 9,
    "thread": "19429@cloud126.cluster.lsd.di.uminho.pt.",
    "pid": 19429,
    "data":
    {
        "host": "cloud126.cluster.lsd.di.uminho.pt.",
        "comm": "wget",
        "signature":
        [
            1505587874603007,
            32767833718635469,
            7775228144872124,
            73915125077717033,
            3230051362351150,
            2933312068830409,
            3480283675084977,
            33946053135986045,
            55208729764689637,
            14215841198982029
        ]
    },
    "socket": "192.168.112.126:57766-142.250.200.132:80",
    "socket_type": "TCP",
    "src": "142.250.200.132",
    "src_port": 80,
    "dst": "192.168.112.126",
    "dst_port": 57766,
    "size": 511,
    "returned_value": 511
}
```
</details>

## Examples of Disk requests 

<details open>
<summary>Open event</summary>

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