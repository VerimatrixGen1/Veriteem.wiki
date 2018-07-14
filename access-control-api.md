Table of contents
=================

<!--ts-->
   * [Contract Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#contract-management)
   * [Contributor Management](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#contributor-management)
   * [Guardianship Voting](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianship-voting)
   * [Guardianship](https://github.com/VerimatrixGen1/Veriteem/wiki/access-control-api#guardianship)
  <!--te-->

# Contract Management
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


  function WriteContractSubGuardianship(address ContractAddress, address SubGuardianId, uint Index) public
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


  function ReadContractSubGuardianship(address ContractAddress, uint Index) public constant returns (uint SubGuardianship)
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


  function ReadContractInfo(address ContractAddress) public constant returns (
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


  function VerifyContractSubGuardianshipList(address ContractId, uint Guardianship) public constant returns (bool Match)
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


  function VerifyContractAccess(address ContractId, address FunctionAddress) public constant returns (bool ReadApproved, bool WriteApproved)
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



# Contributor Management
  function ReadGuardianshipContributor(address GuardianAddress, uint ListIndex) public constant returns (address RetContributorAddress)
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


  function CreateContributor(address ContributorAddress, string Name, uint Limit, uint AccessGroup) public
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

