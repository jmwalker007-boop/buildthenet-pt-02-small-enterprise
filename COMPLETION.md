# Small Enterprise Office

BuildTheNet · Verified

Placed a router, two switches and at least four hosts.

## Objective

Place a router, two switches and at least four hosts.
Join the two switches with a single uplink and keep the topology loop-free.
Address the office from one subnet, with the router as the gateway.
Add a server and confirm every host can reach it.

## Starting state

Corran Surveyors has outgrown its single 24-port switch: twelve staff, a plotter and a file server on one floor. Add a second switch, join the two without creating a loop, and keep everyone, including the file server, on one addressed subnet behind the router.

## Commands and actions

    Router-1> enable
    Router-1# config terminal
    Router-1(config)# interface gigabitEthernet0/0
    Router-1(config-if)# ip address 192.1.1 255.255.255.0
    Router-1(config-if)# no shutdown
    Router-1(config-if)# exit
    Router-1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
    Router-1(config)# ip dhcp pool OFFICE
    Router-1(dhcp-config)# network 192.168.1.0 255.255.255.0
    Router-1(dhcp-config)# default-router 192.168.1.1
    Router-1(dhcp-config)# dns-server 8.8.8.8
    Router-1(dhcp-config)# end
    Router-1# write memory
    Router-1> show ip interface
    Router-1# show ip binding
    Router-1# sho ip dhcp binding
    Router-1# show interface status
    Router-1# show interfaces status
    Router-1# enable
    Router-1# show interfaces status
    Router-1# end
    Router-1# exit
    Router-1> clear
    Router-1> clr
    Router-1> enable
    Router-1# configure terminal
    Router-1(config)# interface GigabitEthernet0/0
    Router-1(config-if)# ip address 192.168.1.1 255.255.255.0
    Router-1(config-if)# no shutdown
    Router-1(config-if)# exit
    Router-1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
    Router-1(config)# ip dhcp pool OFFICE
    Router-1(dhcp-config)# network 192.168.1.0 255.255.255.0
    Router-1(dhcp-config)# default-router 192.168.1.1
    Router-1(dhcp-config)# dns-server 8.8.8.8
    Router-1(dhcp-config)# end
    Router-1# write memory

## Final verified state

- Passed — Place a router, two switches and at least four hosts.
- Passed — Join the two switches with a single uplink and keep the topology loop-free.
- Passed — Address the office from one subnet, with the router as the gateway.
- Passed — Add a server and confirm every host can reach it.

Skills practiced — Switching, SVIs, DHCP, Static Routing

https://www.buildthenet.io/projects/proj-pt-02-small-enterprise
