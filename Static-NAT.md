Configure Static NAT on Router 1

* Define "Inside" on NAT interface        
R1(config)#interface fastEthernet 0/0                           
R1(config-if)#ip nat inside                                 

* Define "Outside" on NAT interface
R1(config)#interface serial 0/0/0                                   
R1(config-if)#ip nat outside                              

* Create the Static Rule                                           
ip nat inside source static 10.0.0.2 50.0.0.1                                       