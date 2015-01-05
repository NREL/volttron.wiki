Service will interact with the message bus through three topics.

* Request - The service agent will listen to incoming requests on this topic
* Response - The service agent will respond on this topic
* Error - The service will "throw" errors on this topic

Agents which are using these services agents should publish to the above Request topic and listen on the Reponse and Error topics.  Response and Errors will retain the header that was sent into the request.

Headers 
* Common Header Formats
** type - Unique type of request for the service agent to handle
** requesterID - Name of the requesting agent
* Optional
** priority - HIGH, LOW, LOW_PREEMPT (Found in Scheduler and Activator)

Formats
* Response Format
* Error Format




