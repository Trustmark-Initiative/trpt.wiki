## Managing Clients
If the TRPT needs to talk to TBRs or TATs that require client authentication, it must create a client with the client manager.  

To open the client manager, click ``Clients`` on the top bar menu.

Click ``+`` to add a client.  Three things need to be provided:

* **Initial Access Token** - This must be requested from the administrator of the TBR or TAT with which the TRPT is trying to communicate.
* **Client Name** - This is any meaningful name to the administrator of this TRPT.
* **API Protected Server URL** - This much match the base URL of the TBR or TAT that the TRPT with which the TRPT is trying to communicate. 

When ``Add`` is clicked you can wait and verify that the client was created using the IAT, as the client manager will show you the status of the registration process shortly after it is added.

