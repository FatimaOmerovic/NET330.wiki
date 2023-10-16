**### Configure Static NAT on Router 1**

**### Define "Inside" and "Outside" on your NAT interfaces:**

in R1(config)$

- interface fastEthernet 0/0

- ip nat inside

- exit

- interface serial 0/0/0

- ip nat outside

- exit

**### Create The Static Rule**

R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1

