# cryptic-inventory
#### Python Microservice for the community project Cryptic

### *Inventory*
#### Explanation of dict keys:
1. **item_uuid** is the unique identifier of the item
2. **item_name** is the name of the item
3. **owner** is the user uuid of the owner of the item
4. **related_ms** is the name of the related microservice

#### User Endpoints:
* Endpoint **['inventory', 'list']** is to list the inventory:

    ***Input:***

        {}

    ***Returns:***

        {
            "elements": [
                {
                    "owner": "1de69264-57ad-4161-9cf9-33ac6932d263",
                    "related_ms": "device",
                    "element_uuid": "29f308e0-1d9d-4585-b68f-39328a025e0a",
                    "element_name": "ATX"
                }
            ]
        }


#### Microservice Endpoints:
* Endpoint **['inventory', 'create']** is to add an item to the users inventory:

    ***Input:***

        {
            "owner": "1de69264-57ad-4161-9cf9-33ac6932d263",
            "item_name": "ATX",
            "related_ms": "device"
        }

    ***Returns:***

        {
            "owner": "1de69264-57ad-4161-9cf9-33ac6932d263",
            "related_ms": "device",
            "element_uuid": "265d928b-fb07-47c2-a0d8-ebba8b778ede",
            "element_name": "ATX"
        }

    ***Errors:***

        {"error": "item_not_found"}

* Endpoint **['inventory', 'exists']** is to check if a user owns a specific item:

    ***Input:***

        {
            "owner": "1de69264-57ad-4161-9cf9-33ac6932d263",
            "item_name": "ATX"
        }

    ***Returns:***

        {
            "exists": true
        }


* Endpoint **['inventory', 'list']** is to list the users inventory:

    ***Input:***

        {
            "owner": "1de69264-57ad-4161-9cf9-33ac6932d263"
        }

    ***Returns:***

        {
            "elements": [
                {
                    "owner": "1de69264-57ad-4161-9cf9-33ac6932d263",
                    "related_ms": "device",
                    "element_uuid": "265d928b-fb07-47c2-a0d8-ebba8b778ede",
                    "element_name": "ATX"
                }
            ]
        }


* Endpoint **['inventory', 'remove']** is to remove an item from the users inventory:

    ***Input:***

        {
            "item_uuid": "29f308e0-1d9d-4585-b68f-39328a025e0a"
        }

    ***Returns:***

        {
            "ok": true
        }

    ***Errors:***

        {"error": "item_not_found"}

* Endpoint **['inventory', 'delete_by_name']** is to remove an item by its name:

    ***Input:***

        {
            "owner": "1de69264-57ad-4161-9cf9-33ac6932d263",
            "item_name": "ATX"
        }

    ***Returns:***

        {
            "ok": true
        }

    ***Errors:***

        {"error": "item_not_found"}

