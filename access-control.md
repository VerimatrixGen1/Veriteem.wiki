Table of contents
=================

<!--ts-->
   * [Overview](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#overview)
   * [Actors](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#actors)
   * [Access Control](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#access-control)
   * [Contract Lifecycle Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control#contract-lifecycle-management)
   * [API](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api)
   * [Data Objects](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-data-objects)
   * [Example Use Cases](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-example-use-cases)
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

The access rights are maintained in a smart conract, which is deployed in the genesis block at a specific address.  This contract is AccessRights.sol, and can be viewed [here.](https://github.com/VerimatrixGen1/Veriteem/blob/master/src/veriteem/scripts/AccessRights.sol)  Further, the Ethereum EVM was modified such that the creation of contracts will first verify that the user attempting to launch a contract is one of the Guardians of the current set of Guardianships.  

The second modification is in the EVM call function, which is used to process user reading of data from a contract, user writing of data to a contract, and user sending data to another user.  The call function has been modified to first check the destination address of any transaction.  If the address in not one of the approved contracts, then the call is rejected.  This blocks a users ability to send data to another user on the ledger.  During the destination check, both the source address and destination addresses are verified that they belong to the same Guardianship (or SubGuardianship).

Once a destination contract and contributor have been verified to be under the same Guardianship, the requested functions access group is verified against the contributors access group.  Finally, the requested operation is checked against the contracts access rights set by the Guardian.  If the write is disabled, then the transaction will complete with an error passed back to the user.  If the read is disabled, the data returned will be null.

# Contract Lifecycle Management
A contract has four stages of its lifecycle: Creation, Operation, Upgrade, and Death.  The Guardian is the only user who may move a contract through the different stages.  During the operation stage, the Guardian may adjust the access rights for the contract and its functions.  Only Contributors may write to the contract, and all users may read from the contract.  (If the Guardian has not disabled reading).

## Creation
Creation is a two step process.  First, the contract is launch by the Guardian.  The EVM will call the Access Rights Contract Creation function.  Once the contract has been launched, the Guardian should then apply a name to the contract, and set the access rights.  If the contract requires different write access per function, they may write these restrictions.  This would also be the time for the Guardian to add contributors to their Guardianship.

## Operation
During the operation phase, the Guardian may update the access rights and name for the contract.  They may also adjust the function access groups.  Most important, at this point in the contracts lifecycle, Contributors may interact with the contract (Write and Read), and Public Readers may read the data for the contract.

## Upgrade
A contract contains both the code and accumulated data for a contract.  Thus, the Guardian has two choices when upgrading the contract.  They may disable writing to the old contract, yet leave read enabled.  
[[https://github.com/VerimatrixGen1/Veriteem/blob/master/Wiki/Images/Contract%20Updated%20Old%20data%20maintained.png]]

This would be accomplished by the following steps:
1. Launch New Contract
2. Set the access for the New Contract to Write enabled, and Read enabled.
3. Write New Contract address to Old Contract's upgrade address field.
4. Disable Write access to the old contract.

Using this process, if a Contributor attempts to write to the old contract, they will receive an error.  They would then read the old contracts upgrade address, and resubmit the write to the new address.

If a user is only doing Read transactions, then they will need to monitor the Upgrade address.  If the address is set, they will then need to read the Read enabled flag for the old contract.  If Read is enabled, then they would issue the Read request first to the old contract.  If no answer is provided, they would then perform the Read to the new contract.

The second approach to updating a contract is for the Guardian to launch the new contract, move the data, and disable access to the old contract.
[[https://github.com/VerimatrixGen1/Veriteem/blob/master/Wiki/Images/Contract%20Updated%20Old%20data%20moved.png]]

1. Launch New Contract
2. Disable Write access to Old Contract
3. Move data from Old Contract to New Contract.
4. Write the address of the New Contract to the Old Contract's update address.
5. Disable Read access to the Old Contract
6. Enabled Read and Write access to the New Contract.

Using this method, any access to the old contract by a user would result in an error.  The user would then read the upgrade address and target all new operations to the New Contract.

## Death
Veriteem is an immutable ledger, and thus data/contracts can not be deleted.  However, Read and Write can be disabled, along with no upgrade address.  This may be performed by the Guardian who controls the contract, or may be performed by Veriteem if the Guardianship is voted off the ledger by the majority of the other Guardians.

# Special Note on Reading
Though a Guardian may disable reading of a contract, the data is still present in the World State, and chain data.  A user may still be able to reconstruct the data which would have been performed by a Reading function.  

The primary use of the Read Disable flag is to inform a user that the data in the contract may no longer be valid, and they should check for an upgraded contract.  

Further, Veriteem does not verify the user's identity during a read operation, and thus a user may easily masqurade as another user.

Read disable is not a security feature, but an ease of use feature.