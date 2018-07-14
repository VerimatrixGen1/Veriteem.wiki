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
  function InitGuardianship() public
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


  function WriteGuardianshipName (string Name) public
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


  function ReadGuardianship(address GuardianAddress) public constant returns (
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


  function ReadGuardianshipIndex(uint Index) public constant returns (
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


  function GuardianshipIndex (address GuardianAddress) public constant returns (bool Match, uint Index)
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

## WriteGuardian
 ### Lets an administrator of a guardianship add another administrator.  An administrator shall only be allowed to be part of a single guardianship/ 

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

