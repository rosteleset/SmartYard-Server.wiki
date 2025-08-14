
Minimal config to start asterisk from  NAT.  
add your local_net, external_media_address and external_signaling_address to file

pjsip.conf

```
[transport-udp]
type = transport
protocol = udp
bind = 0.0.0.0:5060
local_net = 192.168.168.0/24
external_media_address = 1.1.1.1
external_signaling_address = 1.1.1.1

[transport-tcp]
type = transport
protocol = tcp
bind = 0.0.0.0:5060
local_net = 192.168.168.0/24
external_media_address = 1.1.1.1
external_signaling_address = 1.1.1.1

#include "phones/*.conf"
#include "trunks/*.conf"

```
Set RTP ports on file rtp.conf 

configure NAT ports  
SIP tcp port 5060  
SIP udp port 5060  
RTP udp port range 10000-20000

Disable SIP ALG to your router
