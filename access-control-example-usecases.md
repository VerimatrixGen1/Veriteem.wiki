# Vote for a new Guardianship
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
