The Firewall check tells you whether incoming traffic meets a firewall: whether other computers can reach the programs on this one that wait for connections, or are turned away unless a rule lets them in.

## What is checked

At the Quick level, the report reads how the firewall programs are set up (ufw, firewalld, or rules written by hand for nftables) and which programs listen for connections from the network. From the Normal level it also reads the rules the computer is using right now, which needs the administrator password. The rules decide, whichever program set them up.

IPv4 and IPv6 are two separate ways other computers reach this one, and each needs its own filtering. A computer with no IPv6 address besides loopback cannot be reached over IPv6, so that one does not need it.

## What "OK" means

OK means that a firewall is active and turns incoming connections away unless a rule allows them. It does not mean that its rules suit you: which ports the rules let in is not checked. A rule you added long ago for a game or a file share still lets that traffic in. To see the rules, use the firewall's own program, such as Gufw for ufw or firewall-config for firewalld.

## When not all the rules can be read

Sometimes the report says a way in is *not filtered by the rules the program can read*, and gives the result as unknown rather than a warning. That happens when some rules are out of the program's sight, so it cannot tell whether they turn connections away:

- **The older iptables is in use too.** Some programs still set up rules with iptables, the firewall tool that came before nftables. The program cannot read those rules yet.
- **There are more firewall chains than the program judges.** A chain is one list of rules. The program looks at a limited number of them, and leaves the rest out rather than guess.

In both cases the firewall may well be closed. The program does not know, and says so.

## Virtual machines and containers

A virtual machine or a container may be reachable without passing the firewall's rules:

- **A bridge joined to a network card** puts what sits on it straight on the local network, beside this computer rather than behind its firewall.
- **Ports a container publishes**, with Docker for example, are set up beside the firewall's rules, so the firewall may not stop them. A program that shows the port as closed in ufw can still be reachable.

Setting up containers and virtual machines safely is outside what this program does. Their own documentation says how to publish a port only to this computer, or only to the local network.
