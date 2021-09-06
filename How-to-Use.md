# Usage

## **Trace a new process by command.**

To start tracing a new process and the subsequent process tree, we recommend to use this approach.

```bash
sudo ./catbpf [options] [command]

# Example
sudo ./catbpf /bin/cp test.txt test_copy.txt
```

## **Trace a currently running process.**

Sometimes, you want to trace the behavior of an already running process.

```bash
sudo ./catbpf [options] --pid [pid]

# Example
sudo ./catbpf  --pid 123
```

## **Trace events from specific locations.**

To filter relevant events and collect only disk events from a specific location, we can use the flag `--whitelist`. 
This option allows passing a file with all the paths that should be considered when filtering the requests.

For example, whitelist.txt:
```bash
# Example (whitelist.txt)
/home/user/test_folder/
STDOUT
```

The following command will trace the copy of file _test.txt_ to _test_copy.txt_ and save only the disk events from folder _/home/user/test_folder/_ and from the standard output.
```bash
sudo ./catbpf --whitelist whitelist.txt /bin/cp test.txt test_copy.txt
```

## **Trace events and print statistics.**

Using the `--stats` flag, CatBpf will print to the standard output the events statistics.

```bash
sudo ./catbpf --stats /bin/cp test.txt test_copy.txt
```
Example:
```bash
...
2021/01/16 18:01:59 BPF Stats:
2021/01/16 18:01:59 	Event          	Calls	Returns	Errors	 Lost
2021/01/16 18:01:59 	disk_read 	   21	   21	    0	    0
2021/01/16 18:01:59 	process_end	    1	    1	    0	    0
2021/01/16 18:01:59 	disk_write	    1	    1	    0	    0
2021/01/16 18:01:59 	disk_open 	   27	   27	    0	    0
2021/01/16 18:01:59 	TOTAL     	   50	   50	    0	    0

2021/01/16 18:02:00 TRACER STATS:
2021/01/16 18:02:00 	Event     	   Handled	Incomplete	 Truncated	      Lost
2021/01/16 18:02:00 	Process   	         1	         0	         0	         0
2021/01/16 18:02:00 	Disk      	        49	         0	         2	         0
2021/01/16 18:02:00 	TOTAL     	        50	         0	         2	         0
...
```
---

See all the available options by running `./catbpf  --help` in your terminal.