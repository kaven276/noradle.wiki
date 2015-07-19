    ++++++++++++++++++++++++++++++++++++++++++++++++++++
    +                        | tag/resultsets printing +
    +------------------------+-------------------------+
    + oraReq.addHeader(s)... |   h.header / h.line ... +
    +--------------------------------------------------+ request/response converter layer
    +    request  API        |     response API        + client side / dispatcher side cache layer
    +--------------------------------------------------+ db instance routing (RAC / DG) 
    +   frame exchange layer  
    +  (request/response frame or control frame)  
    +--------------------------------------------------+  
    +  basic communication layer   
    + (direct TCP/UNIX socket or through HTTP tunnel)  
    ++++++++++++++++++++++++++++++++++++++++++++++++++++  