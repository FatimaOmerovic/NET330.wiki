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