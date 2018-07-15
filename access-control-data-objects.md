# Guardianship
| Data Type | Name | Description |
|------|-------|-------|
| string | Name | Guardianship Name |
| address[2] | GuardianList | Up to two Guardians may manage the Guardianship |
| address[] | ContractList | List of Contracts which are being managed by the Guardianship |
| address[] | ContributorList | List of Contributors which are being managed by the Guardianship |
| address | AddVote | Address for the Guardian this Guardianship is voting to add to the Guardianship group |
| address | RemoveVote | Address for the Guardian this Guardianship is voting to remove from the Guardianship group |

# Contributor

| Data Type | Name | Description |
|------|-------|-------|
| string | Name | Contributor name |
| uint | Guardianship | Guardianship Index |
| uint | Limit | Number of blocks which must pass between consecutive writes to the ledger |
| uint | AccessGroup | Function access group ID |
| uint | LastBlockNumber | The last block number in which the contributor performed a write access |


# Contract
| Data Type | Name | Description |
|------|-------|-------|
| string | Name | Name of the contract |
| uint | Guardianship | Guardianship index which manages this contract |
| address | NewAddress | Address of the updated version of this contract |
| bool | WriteValid | True when write access is allowed to the contract |
| bool | GlobalReadValid | True when read access is allowed from the contract |
| uint | State | TBD |
| uint[] | SubGuardianshipList | List of SubGuardians who their Contributors are allowed write access to the contract |
| address[] | FunctionList | List of function address which have group access controls applied. |
| uint[] | AccessGroupList | Group assignments for the related Functions |
