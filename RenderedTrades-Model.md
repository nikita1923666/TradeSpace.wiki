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