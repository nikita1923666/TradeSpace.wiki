# User
### Members
* uid: String
* phone_number: String
* password: String
* email: String
* name: String

# Item
### Members
* title: String
* description: String
* location: String
* owner_uid: String
* photo_url: String
* tags: [String]
* status: "available" | "sold" | "unavailable"
* trade_types: "barter" | "money" | "both"
### Methods
* delete(): None
* update(**params): Item
* sellItem(): Bool
* to_dict(): Dictionary
