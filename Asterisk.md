# Example configs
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


# Custom concierge and SOS numbers

If you want to use custom numbers, for example, assign each intercom its own number to call the SOS or the concierge, the behavior can be overridden. In the intercom settings, specify the concierge and SOS numbers in the format `PJSIP/extension`:

<img width="722" height="670" alt="image" src="https://github.com/user-attachments/assets/b13069bd-6644-432a-8f71-56052271f5ab" />

Then put local accounts for concierge and SOS to `/etc/asterisk/phones/*.conf`. For example:
```
; /etc/asterisk/phones/1010.conf

[1010]
type = aor
max_contacts = 1
remove_existing = yes

[1010]
type = auth
username = 1010
password = concierge_passwd

[1010]
type = endpoint
context = default
disallow = all
allow = alaw,h264
rtp_symmetric = yes
force_rport = yes
rewrite_contact = yes
timers = no
direct_media = no
inband_progress = no
allow_subscribe = yes
dtmf_mode = rfc4733
ice_support = no
send_pai = yes
send_rpid = yes
trust_id_inbound = yes
trust_id_outbound = yes
auth = 1010
outbound_auth = 1010
aors = 1010
callerid = "Ludvig Aristarhovich" <1010>
```

Reload PJSIP:
```bash
sudo asterisk -x "module reload res_pjsip"
```

# Call to additional numbers
In the apartment settings, you can specify an additional dial string. Below is an example of how to configure a SIP gateway for calling analog handsets.

<img width="803" height="755" alt="additional_dial_string" src="https://github.com/user-attachments/assets/a9a88288-dc0d-4c7f-b9f9-1c6fd4758be1" />

Place the configuration file in `/etc/asterisk/trunks/*.conf`. For example:
```
; /etc/asterisk/trunks/sip-gw.conf

[sip-gw]
type = aor
contact = sip:192.168.13.82:5060

[sip-gw]
type = endpoint
context = default
disallow = all
allow = alaw
direct_media = no
aors = sip-gw
```

Reload PJSIP:
```bash
sudo asterisk -x "module reload res_pjsip"
```

# Logs
Add the log channels to the existing `[logfiles]` section of
`/etc/asterisk/logger.conf`:

```ini
[logfiles]
fail2ban.log => notice
full.log => error,notice,verbose,warning
```

Reload only the logger. Asterisk does not need to be restarted:

```sh
asterisk -rx 'logger reload'
```

If logrotate manages these files, check its existing `postrotate` hook. It
must run `/usr/sbin/asterisk -rx 'logger reload'` with plain ASCII quotes so
Asterisk reopens the active files. For a stanza covering multiple log files,
`sharedscripts` runs the hook once per rotation. Keep the hook's errors visible.

# PBX logs
Enable PBX logs, edit file `/etc/asterisk/config.lua` set log.outfile

```
realm = "rbt"
dm_server = "http://127.0.0.1/asterisk/extensions"
redis_server_host = "127.0.0.1"
redis_server_port = 6379
redis_server_auth = "qqq"
log.outfile = "/var/log/asterisk/pbx_lua.log"
trunk = "first"
lang = "ru"
```

Reload module after modify config:
```
asterisk -x "module reload pbx_lua"
```

## fail2ban
Install Fail2ban and configure [Asterisk logging](#logs). Add the jail in
`/etc/fail2ban/jail.d/asterisk.local`, or update the existing local jail:

```ini
[asterisk]
enabled = true
filter = asterisk
backend = polling
logpath = /var/log/asterisk/fail2ban.log
maxretry = 4
findtime = 10
bantime = 720
```

Set a file backend explicitly: `backend = systemd` reads journald, not
`logpath`. Use a firewall action supported by the host and verify it blocks
the SIP transports in use, including UDP. For example, on an iptables host,
`action = iptables-allports[name=asterisk, protocol=all]` in `[asterisk]`
blocks offending IPs on all ports. Do not set a firewall action in `[DEFAULT]`
just to configure this jail.

As root, validate the configuration and apply it:

```sh
fail2ban-client -t
systemctl enable --now fail2ban
fail2ban-client reload --restart asterisk
fail2ban-client status asterisk
```

Check that the jail lists `/var/log/asterisk/fail2ban.log` under `File list`
rather than showing `Journal matches`. After log rotation, new notices must
appear in `fail2ban.log`, not `fail2ban.log.1`. When the file contains actual
rejected SIP registrations, verify that the filter matches them and that bans
show up in the firewall. For the iptables example above, check with
`iptables -nvL f2b-asterisk`.



