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
The primary goal for Veriteem's access control is to provide open read with managed write onto the ledger.  With a distributed ledger, all user maintain a copy of the ledger.  Further, the ledger is immutable, and thus improper data written onto the ledger will propigate to all users, and no user will be allowed to delete the transaction.

To solve this problem, Veriteem restricts writing by Contributors only to the approved contracts.  Further, only the Guardians are allowed to launch contracts.  Further, the strength of a DLT is when multiple parties share data and compute resources.  However, some parties may wish to segment write access to some contracts, while extending access to others.  Finally, not all contributors being managed by a Guardianship should be granted access to all the functions in a contract.  A simple approach to solve this problem would be to build different Guardianships for different contracts.  However, a contract contains both the data and code as one data object.  In order to maintain the highest security that the operations being performed by a contract are consistent with the data set, all related functions should be included in the same contract as the data being used for the operations.  Thus Veriteem provides otional user group access levels per function.

The access rights are maintained in a smart conract, which is deployed in the genesis block at a specific address.  This contract is AccessRights.sol, and can be viewed [here.](www.tbd.com)  Further, the Ethereum EVM was modified such that the creation of contracts will first verify that the user attempting to launch a contract is one of the Guardians of the current set of Guardianships.  

The second modification is in the EVM call function, which is used to process user reading of data from a contract, user writing of data to a contract, and user sending data to another user.  The call function has been modified to first check the destination address of any transaction.  If the address in not one of the approved contracts, then the call is rejected.  This blocks a users ability to send data to another user on the ledger.  During the destination check, both the source address and destination addresses are verified that they belong to the same Guardianship (or SubGuardianship).

Once a destination contract and contributor have been verified to be under the same Guardianship, the requested functions access group is verified against the contributors access group.  Finally, the requested operation is checked against the contracts access rights set by the Guardian.  If the write is disabled, then the transaction will complete with an error passed back to the user.  If the read is disabled, the data returned will be null.

# Contract Lifecycle Management