The AbstractReplicaCoordinator executes a request using the following method 
after coordinating with the other replicas.
```
public boolean execute(Request request, boolean noReplyToClient,
			ExecutedCallback requestCallback) {

		if (this.callback != null && this.callback.preExecuted(request))
			// no further execution
			return true;
		
		boolean handled = request.getRequestType()==ReconfigurationPacket.PacketType.NO_TYPE ||
				(((this.app instanceof Replicable) ? ((Replicable) (this.app))
				.execute(request, noReplyToClient) : this.app.execute(request)));
		callCallback(request, handled, requestCallback);
		/* We always return true because the return value here is a no-op. It
		 * might as well be void. Returning anything but true will ensure that a
		 * paxos coordinator will get stuck on this request forever. The app can
		 * still convey false if needed to the caller via the callback. */
		return true;
	}
```

The transactions framework is implemented by the callback and its preExecuted methods shown above.

For example 
A lock message after coordination is sent for execution.
The callback which is the DistTransactor in this case, intercepts it 
and processes the message. 

### Protocol Tasks
Protocol Tasks are used to perform 2PC in a non blocking way
Protocol Tasks of Coordinator:
0. On receiving a transaction, coordinator group transitions state to INIT
with one server chosen as primary and all others as secondary.
1. send Lock requests to all groups
2. On receiving Lock OK , send Execute requests.
3. On receiving Execute OK, the coordinator group transitions state to COMMIT.
4. On group transition success, the coordinator proceeds to unlock.


