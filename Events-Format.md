## Events fields

<table>
<thead>
  <tr>
    <th align="center">Type</th>
    <th align="center">Field</th>
    <th align="center">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="5" align="center">Common Fields<br>(context)</td>
    <td>timestamp</td>
    <td>Timestamp of the request</td>
  </tr>
  <tr>
    <td>type</td>
    <td>Event ID</td>
  </tr>
  <tr>
    <td>thread</td>
    <td>Thread that issued the request</td>
  </tr>
  <tr>
    <td>pid</td>
    <td>Process ID of the request</td>
  </tr>
  <tr>
    <td>data</td>
    <td>Extra data (e.g., hostname, comm - command that issued the request)</td>
  </tr>
  <tr>
    <td rowspan="6" align="center">Socket-related<br>Fields</td>
    <td>socket</td>
    <td>String identifying the socket</td>
  </tr>
  <tr>
    <td>socket_type</td>
    <td>Socket type (e.g., TCP, UDP)</td>
  </tr>
  <tr>
    <td>src</td>
    <td>Source address</td>
  </tr>
  <tr>
    <td>src_port</td>
    <td>Source port</td>
  </tr>
  <tr>
    <td>dst</td>
    <td>Destination address</td>
  </tr>
  <tr>
    <td>dst_port</td>
    <td>Destination port</td>
  </tr>
  <tr>
    <td rowspan="3" align="center">Disk-related<br>Fields</td>
    <td>filename</td>
    <td>Path of the file being processed by the request (optional)</td>
  </tr>
  <tr>
    <td>fd</td>
    <td>Descriptor of the file being processed by the request</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>Offset (optional)</td>
  </tr>
  <tr>
    <td align="center">Process-related<br>Fields</td>
    <td>child</td>
    <td>ID of child process</td>
  </tr>
  <tr>
    <td rowspan="5" align="center">Content-related<br>Fields</td>
    <td>size</td>
    <td>Size of data being read/written</td>
  </tr>
  <tr>
    <td>returned_value</td>
    <td>Return value of the request</td>
  </tr>
  <tr>
    <td>data.msg</td>
    <td>Request's content (optional - placed inside the data field)</td>
  </tr>
  <tr>
    <td>data.msg_len</td>
    <td>Request's content size (optional - placed inside the data field)</td>
  </tr>
  <tr>
    <td>data.signature</td>
    <td>Signature of the request's content (optional - placed inside the data field)</td>
  </tr>
</tbody>
</table>


## Events types

<table>
<thead>
  <tr>
    <th align="center">Type</th>
    <th align="center">Event</th>
    <th align="center">ID</th>
    <th align="center">Common Fields</th>
    <th align="center">Socket-related Fields</th>
    <th align="center">Disk-related Fields</th>
    <th align="center">Process-related Fields</th>
    <th align="center">Content-related Fields</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4" align="left" >Process Event</td>
    <td align="center">create</td>
    <td align="center">1</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center">start</td>
    <td align="center">2</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center">end</td>
    <td align="center">3</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center">join</td>
    <td align="center">4</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td rowspan="4" align="left">Socket Event</td>
    <td align="center">send</td>
    <td align="center">8</td>
    <td align="center">&#9745;</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
  </tr>
  <tr>
    <td align="center">receive</td>
    <td align="center">9</td>
    <td align="center">&#9745;</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
  </tr>
  <tr>
    <td align="center">connect</td>
    <td align="center">11</td>
    <td align="center">&#9745;</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center">accept</td>
    <td align="center">12</td>
    <td align="center">&#9745;</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td rowspan="3" align="left">Disk Event</td>
    <td align="center">write</td>
    <td align="center">21</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
  </tr>
  <tr>
    <td align="center">read</td>
    <td align="center">22</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
  </tr>
  <tr>
    <td align="center">open</td>
    <td align="center">23</td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center">&#9745;</td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
</tbody>
</table>
