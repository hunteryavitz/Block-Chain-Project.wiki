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
      "id": 1001,
      "previousHash": "xyz-123-#$%",
      "timeStamp": "2023-05-28 12:00:00",
      "payload": {
         "id": 101,
         "data": {
            "orders": [
               {
                  "id": 1,
                  "type": "PURCHASE",
                  "items": [
                     {}, {}, {}
                  ],
                  "services": [
                     {}, {}, {}
                  ]
               },
               {
                  "id": 2,
                  "type": "CONTRACT",
                  "items": [
                     {}, {}, {}
                  ],
                  "services": [
                     {}, {}, {}
                  ]
               },
               {
                  "id": 3,
                  "type": "RETURN",
                  "items": [
                     {}, {}, {}
                  ],
                  "services": [
                     {}, {}, {}
                  ]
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