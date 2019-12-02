# Overview
The trade API is used to manage the complete lifecycle of a trade from creation to completion. It encapsulates calls designed to be invoked from a variety of screens. 

# The Endpoints
## New Trade
This is called when user presses "start trade" when viewing an item they are interested in. When this endpoint is called, the seller of this item is notified and a new "PENDING" trade object is added to both the users "my trades". 

URL: `POST trades/request_new`

PARAMS:
* `item_id`: id of the item the user wants to buy. 

RETURNS:
* 201: Newly created trade object.
* 400: Bad request
* 500: Internal server errro

