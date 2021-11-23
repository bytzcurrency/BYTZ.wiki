# Use Cases, Scenarios, Walkthroughs - for tokens

## Case "Drop token mint capability"

**Scenario**: Drop token authorities

**Feature**: Dropping token authorities

**Actor**: Token authority owners

**Summary**:

Unlike with the BYTZ native token (BYTZ), user tokens cannot be created through staking. However, when one has the correct
authority (a 'mint authority' for that specific token), a user can create new user tokens through direct minting using the `minttoken` command.

When creating a new token group (see e.g. [Create management tokens](UseCases_tokens_Create-Management-Tokens)), the token creator receives
two token coins:
- A token authority coin
- A token mint coin

The token authority coin initially has all current authorities enabled for that specific token group:
- **Mint**: create new tokens
- **Melt**: destroy tokens
- **Child**: create new authority coins
- **Rescript**: (reserved) allow changing scripts (contract) connected to token coins
- **Subgroup** create token subgroups

The token mint coin is an output of a transaction that has more tokens coming out of a transaction than going into the transaction: 
the transaction creates new tokens. A user is only able to create a token mint transaction when they own a token mint authority for
that specific token group.

This use case describes scanning the blockchain for token mint authorities for a specific coin, dropping token authorities
(here: dropping the token mint authority) and verifying that the chain no longer holds a mint authority for a specific coin.

The command to use is:
- `droptokenauthorities [TOKENGROUPID] [TRANSACTIONID] [OUTPUTNR] [authorityflag1] (authorityflag2) (authorityflag..)`: drop the specified authorities from the authority output of the specified tokengroup located at the specified transaction output.

To drop the mint authority, `mint` should be specified in the list of authority flag parameters.

*The current case is written for dropping the mint authority for the test token GVT, but can be generalized to dropping any authority for any token group.*

**Preconditions**: 

- The token group has been created and the needed tokens have been minted.

**Steps**: 

GVT is a token that should have a provable max of 71 GVT. To set and verify this limit, follow the steps below.

_Look up the token group ID of GVT_

```
$ tokeninfo ticker GVT
[
  {
    "groupID": "bytzreg1zd5aj2480egxnj28563swhpzj0g0hhg3jmqgk2t9stwhdfa52rvqs979j3y",
    "flags": "management",
    "specification": {
      "ticker": "GVT",
      "name": "GuardianValidator",
      "metadata_url": "https://github.com/bytzcurrency/ATP-descriptions/blob/master/BYTZ-regtest-GVT.json",
      "metadata_hash": "f5125a90bde180ef073ce1109376d977f5cbddb5582643c81424cc6cc842babd",
      "decimal_pos": 0,
      "bls_pubkey": "85e4be77f0ef796602e741077bb1bccc45bcfc3a64c1f5c014f7c4a33f802abcd77823b6bdcc1b4b24b9da7aecca8235"
    }
  }
]

```

_Scan the blockchain for token authorities for GVT_
```
$ scantokens start bytzreg1zd5aj2480egxnj28563swhpzj0g0hhg3jmqgk2t9stwhdfa52rvqs979j3y
{
  "success": true,
  "searched_items": 564,
  "unspents": [
    {
      "txid": "0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb",
      "vout": 0,
      "address": "TayqEdaveCJU5i5hyX6Q5MmhUECnAfEGaa",
      "scriptPubKey": "2069d92aa77e5069c947a6a3075c2293d0fbdd1196c08b296582dd76a7b450d808024700b6757576a914125964272fddab3a828c22c8c5253131c91da1d588ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "amount",
      "tokenAmount": "71",
      "tokenAmountSat": 71,
      "height": 313
    },
    {
      "txid": "0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb",
      "vout": 1,
      "address": "Tx8ekFM8qzZ4uGk3zWrJ3uaSbqGqNLXiFJ",
      "scriptPubKey": "2069d92aa77e5069c947a6a3075c2293d0fbdd1196c08b296582dd76a7b450d8080800000000000000feb6757576a914fa5f052f5d73942bcfab5d9aaf2ae0999885478788ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "authority",
      "tokenAuthorities": "mint melt child rescript subgroup configure",
      "height": 313
    }
  ],
  "total_tokenValue": "71",
  "total_tokenValueSat": 0.00000071,
  "total_tokenAuthorities": "mint melt child rescript subgroup configure"
}

```

The `scantokens` command returns:
- All coins that are tokens
- All coins that are token authorities
- The total amount of tokens
- The aggregated set of token authorities

The above resuls show that there is 1 coin that is a token authority
(`0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb:1`), and this coin has all possible authoritities (mint, melt, child, rescript, subgroup).

_Identify coins in our wallet that hold GVT token authorities_

The command to list coins in our wallet that hold token authorities is: 
`listtokenauthorities (TOKENGROUPID) (BYTZADDRESS)`. List all GVT authorities that we own using the command:

```
$ listtokenauthorities bytzreg1zd5aj2480egxnj28563swhpzj0g0hhg3jmqgk2t9stwhdfa52rvqs979j3y
[
  {
    "groupID": "bytzreg1zd5aj2480egxnj28563swhpzj0g0hhg3jmqgk2t9stwhdfa52rvqs979j3y",
    "txid": "0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb",
    "vout": 1,
    "ticker": "GVT",
    "address": "Tx8ekFM8qzZ4uGk3zWrJ3uaSbqGqNLXiFJ",
    "tokenAuthorities": "mint melt child rescript subgroup configure"
  }
]
```

This shows that the only token authority on the blockchain is in our wallet.

_Explicitly drop authorities from a token authority coin_

Call the `droptokenauthorities` command on the tokengroup ID for GVT, and explicitly provide the transactionhash and transaction
output number of the token authority that you want to alter. Also provide which token authority flags to drop; when specifying all existing
flags or when specifying `all`, the complete authority will be removed.

In the case of GVT, we want to remove the `mint` authority and the `configure` authority.

```
$ droptokenauthorities bytzreg1zd5aj2480egxnj28563swhpzj0g0hhg3jmqgk2t9stwhdfa52rvqs979j3y 0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb 1 mint configure
{
  "groupID": "bytzreg1zd5aj2480egxnj28563swhpzj0g0hhg3jmqgk2t9stwhdfa52rvqs979j3y",
  "transaction": "0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb",
  "vout": 1,
  "coin": "COutput(0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb, 1, 3) [0.00000001]",
  "script": "2069d92aa77e5069c947a6a3075c2293d0fbdd1196c08b296582dd76a7b450d8080800000000000000feb6757576a914fa5f052f5d73942bcfab5d9aaf2ae0999885478788ac",
  "destination": "Tx8ekFM8qzZ4uGk3zWrJ3uaSbqGqNLXiFJ",
  "authorities_former": "mint melt child rescript subgroup configure",
  "authorities_new": "melt child rescript subgroup"
}
$ generate 1
```

_Verify the new authorities_
To verify that there are no token mint authorities for GVT on the blockchain, run the scan command again:
```
$ scantokens start bytzreg1zd5aj2480egxnj28563swhpzj0g0hhg3jmqgk2t9stwhdfa52rvqs979j3y
{
  "success": true,
  "searched_items": 569,
  "unspents": [
    {
      "txid": "469a3e4ebf3c4f2064b27b3040ba4d97e4c76280bb2ed649aaf2fcfbe8e247a5",
      "vout": 0,
      "address": "Tx8ekFM8qzZ4uGk3zWrJ3uaSbqGqNLXiFJ",
      "scriptPubKey": "2069d92aa77e5069c947a6a3075c2293d0fbdd1196c08b296582dd76a7b450d8080800000000000000bcb6757576a914fa5f052f5d73942bcfab5d9aaf2ae0999885478788ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "authority",
      "tokenAuthorities": "melt child rescript subgroup",
      "height": 316
    },
    {
      "txid": "0ffbb7e0001ff64f70641b0e77cefa8922e8cbc1e22ef4f739627381065657eb",
      "vout": 0,
      "address": "TayqEdaveCJU5i5hyX6Q5MmhUECnAfEGaa",
      "scriptPubKey": "2069d92aa77e5069c947a6a3075c2293d0fbdd1196c08b296582dd76a7b450d808024700b6757576a914125964272fddab3a828c22c8c5253131c91da1d588ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "amount",
      "tokenAmount": "71",
      "tokenAmountSat": 71,
      "height": 313
    }
  ],
  "total_tokenValue": "71",
  "total_tokenValueSat": 0.00000071,
  "total_tokenAuthorities": "melt child rescript subgroup"
}
```
In this case, there is 1 token authority for GVT, and it does not include the mint authority nor the configure authority.

**Postconditions**:

- The only GVT authority on the blockchain does not have a mint authority

**Related use cases**:

- Case "[Create Management Tokens](UseCases_tokens_Create-Management-Tokens)"
- Case "[Find token authorities](UseCases_tokens_Find-token-authorities)"
- Case "[View information related to a token group](UseCases_tokens_View-token-information)"