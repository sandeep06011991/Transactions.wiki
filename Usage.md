All clients must extend the BaseTxnClient class. 

Transaction client request is represented by 
```
public TxClientRequest(ArrayList<ClientRequest> requests)
```
which consumes a list of client requests.

To send a transaction simply use
```
public RequestFuture<Request> sendTransaction(TxClientRequest txClientRequest,
                                                  RequestCallback requestCallback) throws IOException
```
    