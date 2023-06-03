# Overview
This project marks an attempt to create a block chain.  The purpose of the block chain is to provide a chain of custody to a crud application.  The chain of custody could serve as a secure record of transactions, messages, references, or other types.

By integrating blockchain, a merchant would have an immutable, transparent, and secure ledger for tracking inventory items through their lifecycle, which is particularly useful for establishing a reliable chain of custody.

### Block Chain Network
The intent is to provide a network of nodes that serve as block-chain assemblers.  This network should be distributed yet contained, using containerization.  This network should operate by proof-of-work to contribute block transactions and establish consensus among themselves to the validity of the ledger.

### Gateway
The [block chain network](#block-chain-network) should be located behind a gateway server.  The purpose of the gateway is to authenticate requests from a whitelist of IP addresses.  This ensures only authorized transactions are submitted to the [block chain network](#block-chain-network).

# Details

---

