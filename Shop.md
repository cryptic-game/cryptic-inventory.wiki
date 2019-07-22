# cryptic-inventory
#### Python Microservice for the community project Cryptic

### *Shop*
#### Explanation of dict keys:
1. **product** is the name of the product to buy
2. **wallet_uuid** is the uuid of the wallet used to pay the shop
3. **key** is the key of the wallet

#### User Endpoints:
* Endpoint **['shop', 'list']** is to list the available products of the shop:

    ***Input:***

        {}

    ***Returns:***

        {
            "products": [
                "Zero MX One",
                "CoreOne A200",
                "HDD Elements Zero",
                "Mini-ATX",
                "ATX"
            ]
        }


* Endpoint **['shop', 'info']** is to get detailed information about a product:

    ***Input:***

        {
            "product": "ATX"
        }

    ***Returns:***

        {
            "related_ms": "device",
            "price": 100,
            "name": "ATX"
        }

    ***Errors:***

        {"error": "item_not_found"}

* Endpoint **['shop', 'buy']** is to buy a product:

    ***Input:***

        {
            "product": "ATX",
            "wallet_uuid": "0a466772-d96c-4d02-9105-aa4d98c5d576",
            "key": "0ceb8d6a9c"
        }

    ***Returns:***

        {
            "owner": "1de69264-57ad-4161-9cf9-33ac6932d263",
            "related_ms": "device",
            "element_uuid": "29f308e0-1d9d-4585-b68f-39328a025e0a",
            "element_name": "ATX"
        }

    ***Errors:***

        {"error": "item_not_found"}
        {"error": "wallet_not_found"}
        {"error": "permission_denied"}
        {"error": "not_enough_coins"}

