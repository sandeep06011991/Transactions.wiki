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
