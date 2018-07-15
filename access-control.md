Table of contents
=================

<!--ts-->
   * [Overview](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#overview)
   * [Actors](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#actors)
   * [Access Control](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#accesscontrol)
   * [Contract Lifecycle Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#contractlifecyclemanagment)
   * [API](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api)
<!--te-->

# Overview
[[https://github.com/VerimatrixGen1/Veriteem/blob/master/Wiki/Images/Guardianship%20Blockdiagram.png]]

# Actors
| Actor | Description | Ledger rights |
| ------ | ------- |------- |
| Guardian | User who has vested interest in maintaining the ledger.  This user is the most trusted user group for Veriteem | 1. Has a vote in Guardian membership. <br>2. Participates in the PoA consensus. <br>3. Launches and manages contracts. <br>4. Manages the their contributor list. |
| Contributor | User who is allowed to write to contracts in which their Guardian manages (or the Guardian is a SubGuardian of| 1. Write access to contracts with no function limits and the contract's write is enabled.<br> 2. Write access to approved functions for contracts with function limits and the contract's write is enabled.<br> 3. Read access for all contract which have their read enabled. |
| Public Reader | Lowest trust group.  This user may only read the ledger. | 1. Read access to contracts which have the read enabled. |


# Access Control

# Contract Lifecycle Management