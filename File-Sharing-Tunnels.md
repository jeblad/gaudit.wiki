Part of [[File Sharing|File-Sharing]].

## The problem

A [[tunnel|Glossary#tunnel]] makes a service on this computer reachable from the internet. Normally your router keeps the internet out: a computer at home cannot be reached from outside unless the router is set up to let it. A tunnel goes around that. A program on this computer connects out to a server on the internet and keeps the connection open, and everything that comes to that server's address is passed back through the connection to a service here. The router and its firewall see only an outgoing connection, so they let it through.

Tools such as ngrok and cloudflared are made for this, and so is SSH's remote forwarding (`ssh -R`). People use them to show a web page they are making to someone, or to reach a computer at home while away. Done on purpose, that is fine. The problem is a tunnel left running, or set up as a system service and forgotten: whatever it leads to can then be reached by anyone who knows or finds its address.

## What you can do

- A tunnel you started yourself is stopped where you started it, with Ctrl-C, or by ending the program.
- A tunnel set up as a system service starts with the computer. Its page gives the command that stops it and keeps it from starting again, for example:

  ```
  sudo systemctl disable --now cloudflared.service
  ```

  You can start it again whenever you need it, with `sudo systemctl enable --now` and the same name.
- If you use a tunnel on purpose, stop it when you are done, and make sure the service it leads to asks for a password of its own.

gAudit stops nothing itself. A tunnel is your own, and you may have set it up for a reason.

## How gAudit evaluates this

gAudit looks for the known tunnel programs among your own running processes, and for their system services switched on. It reads nothing over the network and does not ask the tunnel which address it has.

Every tunnel found is a [[warning|Glossary#warning]], since it reaches past the router and its firewall, which gAudit otherwise counts on. A tunnel of your own is shown only while it runs. A system service is shown while it is switched on, whether it runs right now or not.

A tunnel to a network of your own, such as a VPN, is a different thing: it connects this computer to that network rather than opening a service here to everyone. VPNs are not part of this group.
