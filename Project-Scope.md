# Project Scope

## Flow

A [block transaction](#block-transaction), the act of adding a [block](#block) to the [block chain](#block-chain), will contain some collection of [orders](#order) which represent the [chain of custody](#chain-of-custody) for some [item](#item) or [service](#service) type.

The process of adding a [block](#block) to the [block chain](#block-chain) is managed by the [back end](back-end).  

## Components

![components](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-component-overview.png)

## Behaviors

## Front End

### UI

## Back End

### Block Transaction

---

![block-transaction](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-transaction.png)

### Index

---

The [index](#index) represents the position of the [block transaction](#block-transaction) in the [block chain](#block-chain).

### Previous Hash

---

The [previous hash](#previous-hash) holds the [hash](#hash) value of the previous [block transaction](#block-transaction).

### Hash

---

The [hash](#hash) value is the functional output of some estab

### Timestamp

### Payload

---

![block-payload](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-payload.png)

### Data

---

![block-data](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-data.png)

### Order

---

![block-order](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-order.png)

### Item

---

![block-item](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-item.png)

### Service

---

![block-service](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-service.png)

### Block

---

*see [block transaction](block-transaction) for more detail.*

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
            "id": 100
            "orders": [
               {
                  "id": 1000,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 10000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 20000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 30000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 40000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 50000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 60000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "itemsTotal": 30000,
                  "servicesTotal": 30000,
                  "total": 60000
               },
               {
                  "id": 2000,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 10000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 20000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 30000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 40000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 50000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 60000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "itemsTotal": 30000,
                  "servicesTotal": 30000,
                  "total": 60000
               },
               {
                  "id": 3000,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 10000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 20000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 30000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 40000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 50000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 60000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "itemsTotal": 30000,
                  "servicesTotal": 30000,
                  "total": 60000
               }
            ],
            "messages": [],
            "references": [],
            "extra": []
         }
      }
   }
```



### Chain of Custody

---

### Block Chain

---