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
  function ReadContractFunctionIndex(address Contract, uint FunctionIndex) public constant returns (address FunctionAddress, uint AccessGroup)
  function ReadContractFunctionAccessGroup(address Contract, address FunctionAddress) public constant returns (bool Match, uint AccessGroup)
  function ReadGuardianshipContract(address GuardianAddress, uint ListIndex) public constant returns (address RetContractAddress)
  function WriteContractInfo(address ContractAddress, string Name, address NewAddress, bool WriteValid, bool GlobalReadValid, uint State) public
  function WriteContractSubGuardianship(address ContractAddress, address SubGuardianId, uint Index) public
  function ReadContractSubGuardianship(address ContractAddress, uint Index) public constant returns (uint SubGuardianship)
  function ReadContractInfo(address ContractAddress) public constant returns (
  function CreateContract(address ContractAddress) public
  function VerifyContractSubGuardianshipList(address ContractId, uint Guardianship) public constant returns (bool Match)
  function VerifyContractAccess(address ContractId, address FunctionAddress) public constant returns (bool ReadApproved, bool WriteApproved)


# Contributor Management
  function ReadGuardianshipContributor(address GuardianAddress, uint ListIndex) public constant returns (address RetContributorAddress)
  function CreateContributor(address ContributorAddress, string Name, uint Limit, uint AccessGroup) public
  function WriteContributor(address ContributorAddress, string Name, uint Limit, uint AccessGroup) public
  function ReadContributor(address ContributorAddress) public constant returns (
            uint Guardianship, 
            string Name, 
            uint Limit, 
            uint LastBlockNumber, 
            uint AccessGroup)
  function DeleteContributor(address ContributorAddress) public
  function UpdateContributorBlock() public


# Guardianship Voting
  function GuardianshipVoteStats(address NewGuardian) public constant returns (uint AddAgreeCount, uint AddDisagreeCount, uint RemoveAgreeCount, uint RemoveDisagreeCount)
  function GuardianshipVote(address VoteId, bool AddVote) public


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

