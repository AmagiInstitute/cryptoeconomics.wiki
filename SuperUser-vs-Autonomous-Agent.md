## Levels of control and trust distribution

The question is whether the actions performed by a contract in question (such as transferring funds from it's balance to other accounts) is triggered by a single party - admins EOA account, multiple EOAs, behaviour of multiple EOAs,  another contract, or an oracle. Most of the time in the reality, a sysytem of contracts will have different levels of control for different aspects of the system. 

_This page is so far just a thought exercise, scenarios and collecting content, and will be organised after the content is collected._

### Scenario 1: SuperUser

It seems counter intuitive to build a contract which is fully controlled by one admin. Why having a contract and using Ethereum at the first place? It is done however in some cases. 
I.e. the case of popular Congress Contract example Owner of the contract can add & remove voting members.

### Scenario 2: Multiple EOAs 

Multisig or a voting contract?

### Scenario 3: Another contract

After the contract is deployed the Owner can transfer the rights to control all or some actions of the contract to another contract. 

