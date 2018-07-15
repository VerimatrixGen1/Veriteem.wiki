Table of contents
=================

<!--ts-->
   * [Overview](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#overview)
   * [Actors](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#actors)
   * [Access Control](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#accesscontrol)
   * [Contract Lifecycle Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#contractlifecyclemanagment)
   * [API](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api)
   * [Data Objects](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-data-objects)
   * [Example Usecases](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-example-usecases)
<!--te-->

# Overview
[[https://github.com/VerimatrixGen1/Veriteem/blob/master/Wiki/Images/Guardianship%20Blockdiagram.png]]
All access rights are managed by the Guardianship.  A Guardianship is a corporate entity, who is managed by up to two Guardians.  The Guardianship launches, sets access rights, and updates contracts.  They also manage a list of contributors who may write into the contracts.  Finally, they also vote for the addition or removal of other Guardianships.

Though a contract is managed by a Guardianship, write access may be extended to other Guardianship's contributors.

If a Guardianship is removed (through a majority vote), then all contracts under the Guardianship's management will have the write and read access disabled.  Further, the contributor list will be removed.

# Actors
| Actor | Description | Ledger rights |
| ------ | ------- |------- |
| Guardianship | Entity which manages contributors and contracts.  This is a virtual entity, in which the Guardians belonging to the Guardianship perform all actions. | | 
| Guardian | User who has vested interest in maintaining the ledger.  This user is the most trusted user group for Veriteem | 1. Has a vote in Guardian membership. <br>2. Participates in the PoA consensus. <br>3. Launches and manages contracts. <br>4. Manages the their contributor list. |
| Contributor | User who is allowed to write to contracts in which their Guardian manages (or the Guardian is a SubGuardian of| 1. Write access to contracts with no function limits and the contract's write is enabled.<br> 2. Write access to approved functions for contracts with function limits and the contract's write is enabled.<br> 3. Read access for all contract which have their read enabled. |
| Public Reader | Lowest trust group.  This user may only read the ledger. | 1. Read access to contracts which have the read enabled. |


# Access Control

# Contract Lifecycle Management