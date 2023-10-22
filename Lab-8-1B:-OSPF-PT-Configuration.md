Border Router: Network 1
- `enable`
- `config t`
- `hostname Fatima-BorderRouter1`
- `interface GigabitEthernet 0/0`
- `no shutdown`
- `ip address 10.19.1.1 255.255.255.248`
- `exit`
- `router ospf 1`
- `network 10.19.1.0 0.0.0.7 area 0`

East Router: Network 2
- `enable`
- `config t`
- `hostname Fatima-EastRouter2`
- `interface GigabitEthernet 0/0`
- `no shutdown`
- `ip address 10.19.1.21 255.255.255.252`
- `exit`
- `interface GigabitEthernet 0/1`
- `no shutdown`
- `ip address 10.19.20.1 255.255.255.0`
- `router ospf 1`
- `network 10.19.1.20 0.0.0.3 area 0`
- `network 10.19.20.0 0.0.0.255 area 0`