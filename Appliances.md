RESTful protocol for Appliances

# READ Appliance

    GET /api/app/{app_id} | show

Fetches the properties of an appliance and other included entities i.e. _ConsumptionModel_.

**Consumes:** Route

**Produces:** JSON

    {
      success: true,
      message: "...",
      data: [
        size: 1,
        records: [
          {
            id: 1,
            name: "Fridge",
            energyClass: "Class A",
            standByConsumption: 4,
            isControllable: false,
            isShiftable: false,
            consumptionModel : {
              steps: [...]
          }
        ]
      ]
    }

# CREATE Appliance

    POST /app | create

**Consumes:** Route, JSON: same as in action show

**Produces:** Create status

# UPDATE Appliance

    PUT /api/app/{app-id} | update

Updates the properties of the _Appliance_ after editing.

**Consumes:** Route, JSON: same as in action show

**Produces:** Update status

# DELETE Appliance

    DELETE /api/app/{app-id} | delete

Deletes the existing _Appliance_. The _Appliance_ is deleted from all the _Installations_ referencing it as well.

**Consumes:** Route

**Produces:** Delete status