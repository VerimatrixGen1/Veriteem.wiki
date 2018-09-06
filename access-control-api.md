Table of contents
=================

<!--ts-->
* [Contract Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#contract-management)
* * [CreateContract](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#createcontract)
* * [WriteContractFunctionIndex](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#writecontractfunctionindex)
* * [ReadContractFunctionIndex](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readcontractfunctionindex)
* * [ReadContractFunctionAccessGroup](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readcontractfunctionaccessgroup)
* * [ReadGuardianshipContract](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readguardianshipcontract)
* * [WriteContractInfo](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#writecontractinfo)
* * [WriteContractSubGuardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#writecontractsubguardianship)
* * [ReadContractSubGuardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readcontractsubguardianship)
* * [ReadContractInfo](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readcontractinfo)
* * [VerifyContractSubGuardianshipList](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#verifycontractsubguardianshiplist)
* * [VerifyContractAccess](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#verifycontractaccess)
* [Contributor Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#contributor-management)
* * [ReadGuardianshipContributor](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readguardianshipcontributor)
* * [CreateContributor](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#createcontributor)
* * [WriteContributor](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#writecontributor)
* * [ReadContributor](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readcontributor)
* * [DeleteContributor](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#deletecontributor)
* * [UpdateContributorBlock](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#updatecontributorblock)
* [Guardianship Voting](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianship-voting)
* * [GuardianshipVoteStats](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianshipvotestats)
* * [GuardianshipVote](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianshipvote)
* [Guardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianship)
* * [InitGuardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#initguardianship)
* * [WriteGuardianshipName](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#writeguardianshipname)
* * [ReadGuardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readguardianship)
* * [ReadGuardianshipIndex](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readguardianshipindex)
* * [GuardianshipIndex](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianshipindex)
* * [ReadGuardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#readguardianship)
* * [WriteGuardian](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#writeguardian)
<!--te-->

# Contract Management
## CreateContract
 ### Description
This function creates a contract, and is called by the EVM.  Only Guardians are allowed to create contracts.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContractAddress | Address of new contract |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example
`AccessRights.CreateContract(ContractAddress,{from:Guardian1, gas: 4700000})`

## WriteContractFunctionIndex
 ### Description
Write a function access group to a contract.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | Contract | Contract Address |
| uint | FunctionIndex | Index into the Contract's function list |
| address | FunctionAddress | Address of the function |
| uint | AccessGroup | Group which is allowed access.  This field is 'ANDed' with the contributor's group, and must be non-zero if write access is allowed |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example

## ReadContractFunctionIndex
 ### Description
Read function limitations for a contract.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | Contract | Contract's address |
| uint | FunctionIndex | Index into the function list |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address | FunctionAddress | Address of the function |
| uint | AccessGroup | Group value |

### Example
*** TBD ***

## ReadContractFunctionAccessGroup
 ### Description
Returns the access group for the function within the contract.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address| Contract | Address of the contract |
| address | FunctionAddress | Address of the function |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Match | True if the function is in the function list |
| uint | AccessGroup | Group in which the function is part of |

### Example


## ReadGuardianshipContract
 ### Description
Return the contract being managed by the Guardian based on the index for the contract list.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | GuardianAddress | Address of Guardian |
| uint | ListIndex | Index into the contract list |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address | RetContractAddress | Contract address |

### Example
*** TBD ***

  function WriteContractInfo() public
## WriteContractInfo
 ### Description
Allows a Guardian to write the Contracts access control information.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContractAddress | Address of contract |
| string | Name | Name of Contract |
| address | NewAddress | Address of updated contract |
| bool | WriteValid | True when writing to the contract is allowed |
| bool | GlobalReadValid | True when reading from the contract is allowed |
| uint | State | TBD |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example


## WriteContractSubGuardianship
 ### Description
Allows a Guardian to write a sub-guardian to a contract.  This extends the contracts write access to the sub-guardian's contributors.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContractAddress | Address of contract |
| address | SubGuardianId | Address of SubGuardian |
| uint | Index | Index of the sub-guardian list |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example


## ReadContractSubGuardianship
 ### Description
Returns the SubGuardianship index for the current contract's sub-guardianship list.
### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContractAddress | Contract's address |
| uint | Index | Index into the sub-guardianship list |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| uint | SubGuardianshipIndex | Index of Sub-Guardianship |

### Example


## ReadContractInfo
 ### Description
Return the contract data structure.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContractAddress | Address of contract |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| uint | GuardianshipIndex | Index of contract's Guardianship |
| string | Name | Name of contract | 
| address | NewAddress | Address of contract which has replaced the current contract |
| bool | WriteValid | True when writes are allowed |
| bool | GlobalReadValid | True when reads are allowed |
| uint | State | TBD |

### Example
```
ContractAddress = '0x35C36379113760ca94bA9B764dC7c56C668D9570'
AccessRights.ReadContractInfo(ContractAddress)
[1, "ZigBee", "0x0000000000000000000000000000000000000000", true, true, 1]
```

## VerifyContractSubGuardianshipList
 ### Description
Internal function used to determine access writes based on sub-guardianship list.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContractID | Contract Address |
| uint | Guardianship | Guardianship index of the potential sub-guardianship |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Valid | True if the sub-guardian is in the list |

### Example


## VerifyContractAccess
 ### Description
Returns the current Read and Write approved flags for the Contract and function being accessed by the user.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContractId | Address of the Contract |
| address | FunctionAddress | Address of the Function |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | ReadApproved | True when read is allowed |
| bool | WriteApproved | True when write is allowed |

### Example
*** TBD ***


# Contributor Management
## ReadGuardianshipContributor
 ### Description
Returns the Contributor's address for the index into the Guardian's Contributor List.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | GuardianAddress | Address of Guardian |
| uint | ListIndex |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address | RetContributorAddress | Contributor's address |

### Example


## CreateContributor
 ### Description
Creates a contributor, and assigns the Guardianship to the Guardian who called the function.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContributorAddress | Contributor's address |
| string | Name | Contributor's name |
|uint | Limit | Number of blocks which must occur between writes |
| uint | AccessGroup | Access group number for function controls |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example
```
AccessRights.CreateContributor("0xXXXXXXX","Test",0,0xffff,{from:coinbase,gas:4700000})
```


## WriteContributor
 ### Description
Allows a Guardian to change Contributor's data.  The Guardian must first user Create before calling this function.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContributorAddress | Address of contributor |
| string | Name | Name of contributor |
| uint | Limit | Number of blocks which must occur between writes |
| uint | AccessGroup | Access Group for contract functions |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example
*** TBD ***

## ReadContributor
 ### Description
Return a contributor's data record.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContributorAddress | Contributor's address|

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| uint | Guardianship | Guardianship Index |
| string | Name | Contributor's name | 
| uint | Limit | Number of blocks which must pass between Contributor's writes | 
| uint | LastBlockNumber | Last block number a write has occurred |
| uint | AccessGroup | Group in which a Contributor belongs |

### Example
`AccessRights.ReadContributor(ContributorA)`


## DeleteContributor
 ### Description
Allows a Guardian to remove a Contributor from their Contributor list.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ContributeAddress | Address of Contributor to be removed. |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example


## UpdateContributorBlock
 ### Description
Allows a user to update their current block number if they have limits applied to their account.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example
`AccessRights.UpdateContributorBlock({from:User,gas:4700000})`


# Guardianship Voting
## GuardianshipVoteStats
 ### Description
Returns the statistics for the add and remove votes.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | NewGuardian | Address of Guardian to add or remove |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| uint | AddAgreeCount | Number of votes to Add |
| uint | AddDisagreeCount | Number of votes against the Add |
| uint | RemoveAgreeCount | Number of votes to Remove |
| uint | RemoveDisagreeCount | Number of votes against the removal |

### Example
`AccessRights.GuardianshipVoteStats(AdminA)`

## GuardianshipVote
 ### Description
Function used for a Guardian to vote for the addition or removal of another Guardian.  The majority vote is checked at the end of each vote, and once a majority has approved the addition or removal, the Guardianship is updated.  It should be noted that the votes are not cleared.

Note: most guardians need to propose in order for the proposed to become a guardian AND most guardian need to ALSO vote for the prosed to enable guardianship in access rights contract.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | VoteId | New Guardian's address to add, or existing Guardian's address to remove |
| bool | AddVote | True if the vote is to add, False if the vote is to remove |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example



# Guardianship
## InitGuardianship
 ### Description
Initialize the AccessRights contract.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example

## WriteGuardianshipName
 ### Description
Write the Guardianship name.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| string | Name | Name to be written to the Guardianship |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example
```
personal.unlockAccount(eth.accounts[1])
AccessRights.WriteGuardianshipName('Name to be written',{from:eth.accounts[1],gas:470000})
```

## ReadGuardianship
 ### Description
Read the Guardianship record for the address of one of the Guardian Administrators.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | GuardianAddress | Guardianship Administrator address |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Match | True if the address belongs to a Guardianship  |
| uint | GuardianshipIndex | Guardianship index |
| address | GuardianA | Guardian's address |
| address | GuardianB | Guardian's address |
| string | Name | Guardianship Name |
| uint | ContractListLength | Number of contracts under the Guardianship control |
| uint | ContributorListLength | Number of contributors under the Guardianship control |
| address | AddVote | Current new Guardian the Guardianship is voting to add |
| address | RemoveVote | Current existing Guardian the Guardianship is voting to remove. |

### Example
`AccessRights.ReadGuardianship(AdminA)`


## ReadGuardianshipIndex
 ### Description
Read the Guardianship record for the given index.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| uint | Index | Guardianship Index |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address | GuardianA | Guardian's address |
| address | GuardianB | Guardian's address |
| string | Name | Guardianship Name |
| uint | ContractListLength | Number of contracts under the Guardianship control |
| uint | ContributorListLength | Number of contributors under the Guardianship control |
| address | AddVote | Current new Guardian the Guardianship is voting to add |
| address | RemoveVote | Current existing Guardian the Guardianship is voting to remove. |

### Example
`AccessRights.ReadGuardianshipIndex(1)`

## GuardianshipIndex
 ### Description
Return the Guardianship index for a Guardian Administrator.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | GuardianAddress | Guardianship Administrator's address|

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Match | True if the address is found to be part of a Guardianship |
| uint | Index | Guardianship index |

### Example

## WriteGuardian
 ### Description
Lets an administrator of a guardianship add another administrator.  An administrator shall only be allowed to be part of a single guardianship.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | NewGuardianAddress | New administrator's address|

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Example
`AccessRights.WriteGuardian(AdminB,{from:AdminA, gas:470000})`







