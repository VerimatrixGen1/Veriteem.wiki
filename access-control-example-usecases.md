** Note: All examples assume the user has started the veriteem command line interface, and has loaded the AccessRights contract **

# User
## Read Contract Info
```
ContractAddress = '0x35C36379113760ca94bA9B764dC7c56C668D9570'
AccessRights.ReadContractInfo(ContractAddress)
[1, "ZigBee", "0x0000000000000000000000000000000000000000", true, true, 1]
```

In this example:
GuardianshipIndex = 1
Contract name = "ZigBee"
Update Address = "0x0000000000000000000000000000000000000000"
Write is enabled
Read is enabled
Contract State is 1

# Guardian
## Launch Contract
* It is highly recommended that contracts are launched with a script, which saves the contract address to a file.  The saved address could then be referenced by a load contract script.
* [Launch Contract Example](www.tbd.com)
* [Saved Address Example File](https://github.com/VerimatrixGen1/Veriteem/blob/master/src/veriteem/scripts/AccessRightsAddress.js)
* [Load Contract Example](https://github.com/VerimatrixGen1/Veriteem/blob/master/src/veriteem/scripts/LoadAccessRights.js)

## Write Contract info and restrictions
```
ContractAddress = '0x35C36379113760ca94bA9B764dC7c56C668D9570'
ContractName = 'This is a test'
NewAddress = 0
WriteEnabled = true
ReadEnabled = true
State = 1
AccessRights.WriteContractInfo(ContractAddress, ContractName, NewAddress, WriteEnabled, ReadEnabled, State, {from:eth.accounts[0], gas:470000})
```

## Add a function to a group

## Add Contributor
* Contributors are user accounts, which are added to the Guardian's Contributor list.  It is highly recommended that a human readable name is associated with all contributors.  Further, the identity of the contributor should be verified as a contributors actions on the ledger will reflect upon the reputation of the Guardianship.  If a contributor misuses the ledger, other Guardians may request their write access be removed.  If the Guardianship does not take action, the other Guardians may vote to remove the Guardianship of the bad acting contributor.
```
Address = "0xXXXXXX"
Name = "Test"
Limit = 0
AccessGroup = 0xffff
AccessRights.CreateContributor(Address, Name, Limit, {from:eth.accounts[0], gas:470000})
```

