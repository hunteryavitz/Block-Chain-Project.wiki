# Project Scope

## Flow

A [transaction](#transaction), the act of adding a [block](#block) to the [block chain](#block-chain), will contain some collection of [orders](#order) which represent the [chain of custody](#chain-of-custody) for some [item](#item) type.

The process of adding a [block](#block) to the [block chain](#block-chain) is managed by the [back end](back-end).  

## Components

![components](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-component-overview.png)

## Behaviors



## Front End

### UI

## Back End

### Transaction

### Block

```
   {
      "id": 1,
      "index": 1,
      "previousHash": "abc-123-xyz",
      "hash": "abc-123-xyz",
      "timeStamp": "2023-05-28 12:00:00",
      "payload": {
         "id": 10,
         "timeStamp": "2023-05-27 12:00:00",
         "data": {
            "orders": [
               {
                  "id": 100,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 1000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 2000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 3000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 4000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 5000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 6000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "total": 10000
               },
               {
                  "id": 200,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 1000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 2000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 3000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 4000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 5000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 6000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "total": 10000
               },
               {
                  "id": 300,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 1000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 2000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 3000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 4000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 5000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 6000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "total": 10000
               }
            ]
         }
      }
   }
```

### Block Chain

### Order

### Chain of Custody

### Item