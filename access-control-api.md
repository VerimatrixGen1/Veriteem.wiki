Table of contents
=================

<!--ts-->
   * [Contract Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#contract-management)
   * [Contributor Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#contributor-management)
   * [Guardianship Voting](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianship-voting)
   * [Guardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianship)
  <!--te-->

# Contract Management
  function CreateContract(address ContractAddress) public
## Read
 ### Description

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| | | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| | |  |

### Example


  function WriteContractFunctionIndex(address Contract, uint FunctionIndex, address FunctionAddress, uint AccessGroup) public
## Read
 ### Description

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| | | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| | |  |

### Example


  function ReadContractFunctionIndex(address Contract, uint FunctionIndex) public constant returns (address FunctionAddress, uint AccessGroup)
## Read
 ### Description

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| | | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| | |  |

### Example


  function ReadContractFunctionAccessGroup(address Contract, address FunctionAddress) public constant returns (bool Match, uint AccessGroup)
## Read
 ### Description

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| | | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| | |  |

### Example


  function ReadGuardianshipContract(address GuardianAddress, uint ListIndex) public constant returns (address RetContractAddress)
## Read
 ### Description

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| | | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| | |  |

### Example


  function WriteContractInfo(address ContractAddress, string Name, address NewAddress, bool WriteValid, bool GlobalReadValid, uint State) public
## Read
 ### Description

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| | | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| | |  |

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
*** TBD ***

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
*** TBD ***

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








## Read
 ### Description

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| | | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| | |  |

### Example

