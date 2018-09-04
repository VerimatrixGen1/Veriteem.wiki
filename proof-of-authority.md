# Overview
Veriteem uses the Ethereum Proof of Authority (PoA) consensus algorithm as described here.  Each Ledger Guardian is a member of the Clique.  Guardians may be added or removed through a majority vote by the current Guardians.

The PoA Guardian list is managed through the chain data, as compared to the Veriteem Access Rights, which is managed through a default contract.  The initial two Guardians are listed in the genesis block, with all changes being managed through the Clique APIs.

PoA does not use mining to seal blocks.  Instead, only the Guardians are allowed to close a block.  The Guardians are a trusted group, and thus are not motivated to manipulate the ledger.  However, a Guardian is not allowed to seal too many consecutive blocks, which greatly reduces the potential attacks a bad acting (or highjacked) Guardian may do to the ledger.

As there is no problem to solve to close a block, there is also no rewards issued to a Guardian who seals a block.

Though it is possible to decrease the block time, Veriteem has opted to leave the block time to 15 seconds in an effort to reduce the overall chain data size.  The initial application is the Veriteem Compliance Ledger, which does not require high transaction rates.

# APIs
## getSigners
 ### Description
Return the current list of Guardians.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| Null | Null |  |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address[] | Guardian List | List of Guardian address |

### Example
```
clique.getSigners()
["0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8", "0x7c9928d49bb248706c0bb6b566a26f57a19f1fa1"]
```

## getSnapshot
 ### Description
Return the recent block signers, along with the list of Guardians.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| Null | Null |  |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| hash | hash | Current Block hash |
| uint | number | Current block number |
| [uint, address][] | Recent signers | Block number and signer for the last several blocks |
| address[] | Signers | list of Guardian accounts |
| address[] | tally | Current voting status |
| address[] | votes | list of current votes |

### Example
```
clique.getSnapshot()
{
  hash: "0xfbd82c9762c8470556908021296a0ca81597ccf11abebcc4bdf32c2179f92eed",
  number: 63828,
  recents: {
    63827: "0x7c9928d49bb248706c0bb6b566a26f57a19f1fa1",
    63828: "0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8"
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
 ### Description
Method for a Guardian to propose the addition or removal of a new Guardian.
Note: most guardians need to propose in order for the proposed to become a guardian AND most guardian need to ALSO vote for the prosed to enable guardianship in access rights contract. 
### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | NewGuardian | Address of new Guardian to be added or removed |
| bool | Add | true = add, false = remove |


### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| Null | Null | |

### Example
```
clique.propose(AdminA, true)
```

# Links
* [Clique PoA protocol & Rinkeby PoA testnet #225](https://github.com/ethereum/EIPs/issues/225)
* [PBFT vs Proof-of-Authority: Applying the CAP Theorem to Permissioned Blockchain](https://eprints.soton.ac.uk/415083/2/itasec18_main.pdf)
