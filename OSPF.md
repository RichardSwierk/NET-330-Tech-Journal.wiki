Ospf instance number same for all routers                                                                                   
Area number same for all routers                                                          

Border-Router1>enable                                          
Border-Router1#conf t                                     
Border-Router1(config)#router ospf 1                                
Border-Router1(config-router)#network 10.0.1.0 0.0.0.7 area 0                                     
Border-Router1(config-router)#area 0 authentication                                        
Border-Router1(config-router)#exit                                  
Border-Router1(config)#int Gig0/0                                    
Border-Router1(config-if)#ip ospf authentication-key NET-330                                   
Border-Router1(config-if)#exit                                       

DataCenter-Router3>enable                                              
DataCenter-Router3#conf t                            
DataCenter-Router3(config)#router ospf 1                          
DataCenter-Router3(config-router)#network 10.0.1.20 0.0.0.3 area 0                                               
DataCenter-Router3(config-router)#network 10.0.1.32 0.0.0.3 area 0                         
DataCenter-Router3(config-router)#area 0 authentication                                                
DataCenter-Router3(config-router)#exit                                      
DataCenter-Router3(config)#int gig0/0                                                                                                                                                                  
DataCenter-Router3(config-if)#ip ospf authentication-key NET-330                                      
DataCenter-Router3(config-if)#int gig0/1                            
DataCenter-Router3(config-if)#ip ospf authentication-key NET-330                          
DataCenter-Router3(config-if)#int gig0/2                               
DataCenter-Router3(config-if)#ip ospf authentication-key NET-330                     
                             
East-Router2>enable                    
East-Router2#conf t                  
East-Router2(config)#router ospf 1                                                                                     
East-Router2(config-router)#network 10.0.20.0 0.0.0.255 area 0                               
East-Router2(config-router)#network 10.0.1.20 0.0.0.3 area 0                                      
East-Router2(config-router)#area 0 authentication                                              
East-Router2(config-router)#exit                  
East-Router2(config)#int gig0/0                                    
East-Router2(config-if)#ip ospf authentication-key nET-330                                                             
East-Router2(config-if)#int gig0/1                                     
East-Router2(config-if)#ip ospf authentication-key nET-330              
                                   
West-Router4>enable                                                 
West-Router4#conf t                             
West-Router4(config)#router ospf 1                         
West-Router4(config-router)#network 10.0.40.0 0.0.0.255 area 0                       
West-Router4(config-router)#network 10.0.1.32 0.0.0.3 area 0                    
West-Router4(config-router)#area 0 authentication              
West-Router4(config-router)#exit             
West-Router4(config)#int gig0/0                            
West-Router4(config-if)#ip ospf authentication-key nET-330                         
West-Router4(config-if)#int gig0/1                         
West-Router4(config-if)#ip ospf authentication-key nET-33                            
