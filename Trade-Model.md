## Trade
### Members
* buyer_id: String (uid)
* seller_id: String (uid)
* selling_item: String (item_id)
* type: "BarterTrade" | "MoneyAndBarterTrade" | "MoneyTrade"
* status: "Pending" | "Completed" | "Cancelled"

### Methods
* execute: Bool
* compute_status(uid): int
* mark_completed(): null
* mark_cancelled(): null
* render(uid): RenderedTrade
* render_for_buyer(renderedTrade): Bool
* render_for_seller(renderedTrade): Bool

## BarterTrade
extends Trade
### Members
* buying_item: String

### Methods
* set_buy_item(item_id): Bool
* render_for_seller(renderedTrade): Bool
* render_for_buyer(renderedTrade): Bool

## MoneyTrade 
extends Trade
### Members
* buying_amount: number
* buying_item: String

### Methods
* set_buy_item(item_id): Bool
* set_buy_price(amount): Bool
* render_for_seller(renderedTrade): Bool
* render_for_buyer(renderedTrade): Bool

## BarterAndMoneyTrade
extends Trade
### Members
*buying_amount: number
### Methods
* set_buy_price(amount): Bool
* render_for_seller(renderedTrade): Bool
* render_for_buyer(renderedTrade): Bool