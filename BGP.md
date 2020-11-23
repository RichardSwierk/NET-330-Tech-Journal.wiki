Every connection that is in the as is a different neighbor                                                                

Vermont ISP AS 1010 you would need to set up neighbors on all other routers for 192.168.2.1 and 192.168.1.1 remote-as 1010                               


Send default route to other routes                             
BTV-Router(config)#ip route 0.0.0.0 0.0.0.0 192.168.2.1                                      
BTV-Router(config)#router ospf 1                              
BTV-Router(config-router)#default-information originate                       

## Config BGP                                                                        
### BTV-Router                                                
router bgp 3033                                                 
redistribute ospf 1                              
neighbor 192.168.1.1 remote-as 1010                           
neighbor 192.168.2.1 remote-as 1010                            
neighbor 192.168.3.1 remote-as 2054                               
neighbor 192.168.4.1 remote-as 2054                                
neighbor 192.168.1.2 remote-as 2054                                
neighbor 192.168.3.2 remote-as 34908                            
neighbor 10.15.6.0 remote-as 34908                           
neighbor 192.168.4.2 remote-as 5132                          
neighbor 10.200.24.0 remote-as 5132                                              
network 192.168.2.2 mask 255.255.255.252                            

### Vermont-ISP                          
router bgp 1010                       
neighbor 192.168.2.2 remote-as 3033                           
neighbor 192.168.3.1 remote-as 2054                      
neighbor 192.168.4.1 remote-as 2054                     
neighbor 192.168.1.2 remote-as 2054                  
neighbor 192.168.3.2 remote-as 34908                                                  
neighbor 10.15.6.0 remote-as 34908                         
neighbor 192.168.4.2 remote-as 5132                   
neighbor 10.200.24.0 remote-as 5132                         
network 192.168.2.1 mask 255.255.255.252                                                     
network 192.168.1.1 mask 255.255.255.252          

### Pacific-ISP                      
router bgp 2054                        
neighbor 192.168.2.2 remote-as 3033                       
neighbor 192.168.1.1 remote-as 1010                       
neighbor 192.168.2.1 remote-as 1010                        
neighbor 192.168.3.2 remote-as 34908                     
neighbor 10.15.6.0 remote-as 34908                         
neighbor 192.168.4.2 remote-as 5132                       
neighbor 10.200.24.0 remote-as 5132                       
network 192.168.1.2 mask 255.255.255.252                   
network 192.168.3.1 mask 255.255.255.252                        
network 192.168.4.1 mask 255.255.255.252

### Customer                 
router bgp 5132                  
neighbor 192.168.2.2 remote-as 3033                  
neighbor 192.168.1.1 remote-as 1010                  
neighbor 192.168.2.1 remote-as 1010                   
neighbor 192.168.3.1 remote-as 2054                   
neighbor 192.168.4.1 remote-as 2054                  
neighbor 192.168.1.2 remote-as 2054                 
neighbor 192.168.3.2 remote-as 34908                  
neighbor 10.15.6.0 remote-as 34908                  
network 192.168.4.2 mask 255.255.255.252                
network 10.200.24.0 mask 255.255.255.0                                                                         

### Partner                                               
router bgp 34908                                  
neighbor 192.168.2.2 remote-as 3033                      
neighbor 192.168.1.1 remote-as 1010                   
neighbor 192.168.2.1 remote-as 1010                    
neighbor 192.168.3.1 remote-as 2054                   
neighbor 192.168.4.1 remote-as 2054                 
neighbor 192.168.1.2 remote-as 2054                  
neighbor 192.168.4.2 remote-as 5132                    
neighbor 10.200.24.0 remote-as 5132              
network 10.15.6.0 mask 255.255.255.0               
network 192.168.3.2 mask 255.255.255.252                         
