Table of contents
=================

<!--ts-->
   * [Overview](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#overview)
   * [Proof of Authority](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#proof-of-authority)
      * [getSnapshot](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#getsnapshot)
      * [Propose](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#propose)
   * [Access Rights](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#accessrights)
      * [Add Contract Admin](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#addcontractadmin)
      * [Remove Contract Admin](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#removecontractadmin)
      * [Read Contract Admin](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#readcontractadmin)
      * [Add Contract](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#addcontract)
      * [Remove Contract](https://github.com/VerimatrixGen1/ComplianceLedger/wiki/Ledger-Guardian#removecontract)
<!--te-->



# Overview
The Ledger Guardian processes transactions, participates in the Proof of Authority Consensus, launches and maintains contracts, and manages the Ledger Guardian membership.<br>

A Ledger Guardian must:
* Provide at least two high availability computers participating in the Compliance Ledger.
* Vote on 75% of Ledger Guardian elections in a 6 month period.
* Represent a compliance organization with an active certification program and at least 50 member companies, or be a founding member of the Compliance Ledger.

# Proof of Authority
The Compliance Ledger uses Proof of Authority for ledger consensus.  The authorized group of signers are the Ledger Guardians.  The management of this group is performed using the Ethereum Clique commands.<br>

## getSnapshot
The clique.getSnapshot command returns the current signers IDs and any outstanding votes.
```
clique.getSnapshot()
{
  hash: "0x29896d0702c5a3ca220ebb501138413a82fa2d786a5c2a6d7d0668e347cff909",
  number: 17520,
  recents: {
    17519: "0x7c9928d49bb248706c0bb6b566a26f57a19f1fa1",
    17520: "0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8"
  },
  signers: {
    0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8: {},
    0x7c9928d49bb248706c0bb6b566a26f57a19f1fa1: {}
  },
  tally: {},
  votes: []
}
```


## propose
The propose command is used to either vote for the addition or removal of a Ledger Guardian.

### Vote for the addition of a user
`clique.propose(0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8, true)`

### Vote for the removal of a user
`clique.propose(0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8, false)`

# AccessRights
The AccessRights contract manages the list of users who are allow to launch contracts, and which contracts all users are allowed to write data into.

## AddContractAdmin
Each Ledger Guardian may vote for a new user to be added to the Contract Ledger Guardian list.  Currently, only one user may be added at a time.
```
loadScript("LoadAccessRights.js")
AccessRights.AddContractAdmin(NewUserId)
```

## RemoveContractAdmin
Each Ledger Guardian may vote for a user to be removed from the Contract Ledger Guardian list.  Currently, only one user may be added at a time.
```
loadScript("LoadAccessRights.js")
AccessRights.RemoveContractAdmin(NewUserId)
```

## ReadContractAdmin
The Ledger Guardians maintains the Contract Administrator list, which is dynamic in length.  For each index contains the ID of the Administrator, the ID for a new administrator, and the ID for the administrator who is being removed.
```
loadScript("LoadAccessRights.js")
AccessRights.ContractAdminLength()
2
AccessRights.ReadContractAdmin(0)
["0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8", "0x7c9928d49bb248706c0bb6b566a26f57a19f1fa1", "0x0000000000000000000000000000000000000000"]
AccessRights.ReadContractAdmin(1)
["0x7c9928d49bb248706c0bb6b566a26f57a19f1fa1", "0x0000000000000000000000000000000000000000", "0x0000000000000000000000000000000000000000"]
```




## AddContract
This function is adds a contract to the approved contract list, and is automatically called by the Compliance Ledger whenever a Ledger Guardian launches a new contract.

## RemoveContract
This function may be called by the Ledger Guardian who launched the contract, and removes said contract from the approved contract list.
```
loadScript("LoadAccessRights.js")
AccessRights.RemoveContract(ContractAddress)
```
