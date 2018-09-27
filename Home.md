Welcome to the Unix-and-Shell-programming-16CS33 wiki!


About ip
Show and manipulate routing, devices, policy routing and tunnels.

ip syntax
ip [ OPTIONS ] OBJECT { COMMAND | help }
where OBJECT may be:

{ link | addr | addrlabel | route | rule | neigh | ntable | tunnel |
tuntap maddr | mroute | mrule | monitor | xfrm | netns | l2tp | tcp_metrics }
and OPTIONS may be:

{ -V[ersion] | -s[tatistics] | -r[esolve] | -f[amily]
{ inet | inet6 | ipx | dnet | link } | -o[neline] }

option -h: -human, -human-readable
            Output statistics with human readable values followed by suffix.

option -b: -batch <FILENAME>
          Read command from provided file or standard input and  invoke them.
          first failure will cause termination of ip.