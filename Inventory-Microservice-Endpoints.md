#### This Wiki page is for all microservice Endpoints !

* Endpoint **['inventory', 'exists']** is to list the inventory of your user.:

    ***Input:***

        {
            "name": "Forcevid MX1000",
            "owner": "3430b8d8-5934-4f3d-9d64-8837e8e50dea"
        }

    ***Returns:***

        {
            "exists": True 
        }

    ***Errors:***

* Endpoint **['inventory', 'create']** is to create a new Item for the User.:

    ***Input:***

        {
            "name": "Forcevid MX1000",
            "service": "device"
            "user: "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01"
        }

    ***Returns:***

        {
            "element_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "element_name": "Zero MX One",
            "related_ms: "device",
            "owner": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
        }

    ***Errors:***

        {"error": "item_not_found"}

* Endpoint **['inventory', 'remove']** is to remove a item for a user..:

    ***Input:***

        {
            "uuid": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
        }

    ***Returns:***

        {
             "success": True
        }

    ***Errors:***

        {"error": "item_not_found"}

* Endpoint **['inventory', 'list']** is to list the users inventory.:

    ***Input:***

        {
            "user": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
        }

    ***Returns:***

      {
      "elements": [{
                      "element_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
                      "element_name": "Zero MX One",
                      "related_ms: "device",
                      "owner": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
                  },
                  { 
                    ... 
                  },
             ] 
      }

    ***Errors:***

* Endpoint **['inventory', 'delete_by_name']** is to remove a item for a user by a given item name..:

    ***Input:***

        {
            "user": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
            "name": "Mini-ATX"
        }

    ***Returns:***

        {
             "success": True
        }

    ***Errors:***

        {"error": "item_not_found"}
