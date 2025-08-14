\# TASK 7 – Monitor System Resources Using Netdata



\## What I did

\- Ran Netdata in Docker:

&nbsp; ```powershell

&nbsp; docker run -d --name=netdata -p 19999:19999 --cap-add=SYS\_PTRACE --security-opt "apparmor=unconfined" netdata/netdata

# task-7-netdata
