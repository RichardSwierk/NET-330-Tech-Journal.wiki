* Default Route (or Gateway of Last Resort)                                                                           
ip route 0.0.0.0 0.0.0.0 30.0.0.2                                                                
* Refer to Static NAT to create "Inside" and "Outside" on your NAT interfaces                                                   
* Create address pools                                                
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0                                                                                                
* Create access-list for the pool                                                                            
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255                                                                                             
* Assign pool to access list                             
R1(config)#ip nat inside source list 1 pool test overload                                                                        
* Verify PAT works                                   
R1#show ip nat translations                                   