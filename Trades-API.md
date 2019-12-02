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

# The Models
## Base Rendered Trade
This is a "view" of the trade model stored in firebase that gets returned whenever the frontend client interacts with the Trade API.

```python
'trade_id': str, #id of trade object
'requesting_user_is': "BUYER" | "SELLER",
'status': 0 | 1 | 2 | 3 | 4, #see image below for status meanings,
'type': "BARTER" | "MONEY" | "MONEY_AND_BARTER",
'other_user':
{
    'user_id': str # uid of other user,
    'display_name': str
    'email': str, 
    'phone_number': str,
    'photo_url': str
},
'your_item'/'their_item': # key  changes depending on if the buyer or the seller makes the call.
{
    'item_id': str,
    'title': str,
    'photo_url': str,
    'location': str,
    'tags': [str],
    'description': str,
    'owner_uid': str
},
```

![image](https://user-images.githubusercontent.com/18088721/69928329-25b91280-1470-11ea-8a85-780c92c14d3f.png)
```

```