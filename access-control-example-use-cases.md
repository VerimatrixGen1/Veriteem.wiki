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
# Launch Contract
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

## Vote for a new Guardianship
* `VeriteemAttach.py -t`
* `loadScript("LoadAccessRights.js")`
* `Guardian = "0xXXXXX"`
* `NewGaurdian = "0xXXXXX"`
* `AccessRights.GuardianshipVote(NewGuardian,true,{from:Guardian,gas:470000})`
* `AccessRights.GuardianshipVoteStates(NewGuardian)`
* * This function returns [A, B, C, D]. A is the number of vote for adding NewGuardian.  B is the number of votes against adding NewGaurdian.  C is the number of votes to remove NewGuardian, and D is the number of votes against removing NewGuardian.`
* * New Guardian will be added once A > (Number of Guardians)/2
* `AccessRights.AccessRights.ReadGuardianship(NewGuardianship)`
* * This function will return valid data once the Guardian has been added to a Guardianship.  The Guardianship index will be returned in this function call.


# Vote for the removal of a Guardianship
* `VeriteemAttach.py -t`
* `loadScript("LoadAccessRights.js")`
* `Guardian = "0xXXXXX"
* `NewGaurdian = "0xXXXXX"
* `AccessRights.GuardianshipVote(NewGuardian,false,{from:Guardian,gas:470000})`
* `AccessRights.GuardianshipVoteStates(NewGuardian)`
* * This function returns [A, B, C, D]. A is the number of vote for adding NewGuardian.  B is the number of votes against adding NewGaurdian.  C is the number of votes to remove NewGuardian, and D is the number of votes against removing NewGuardian.`
* * New Guardian will be removed once C > (Number of Guardians)/2
* If there are two Guardians in the Guardianship, then the same method must be done to remove the second Guardian.  Upon removal of both Guardians, all contracts and Contributors will be removed.

# Launch a contract

# Add a contributor

# Manage access rights to a contract

# Manage a function's access rights

# Upgrade a contract while leaving old data in the old contract

# Update a contract while moving the old data into the new contract
