# Use Cases, Scenarios, Walkthroughs - for tokens

## Case "Key rotation with token authorities"

**Scenario**: Token group management

**Feature**: Giving token authorities to third parties and dropping token authorities

**Actor**: Token authority owners

**Summary**:

Token authorities are transaction outputs with a special value (which denote the tokengroup ID and token authority flags),
and as such, they can be sent to any BYTZ address.

While there is no command to directly *send* a token authority to another address, there are to commands that together enable a token
authority owner to send a token authority to another address:
- `createtokenauthorities [TOKENGROUPID] [BYTZADDRESS] (authorityflag1) (authorityflag2) (authorityflag..)`: create a new token authority
for the specified token group, and send it to the specified ION address. Either create a token authority with all possible authorities,
or use the authorities specified on the command line.
- `droptokenauthorities [TOKENGROUPID] [TRANSACTIONID] [OUTPUTNR] [authorityflag1] (authorityflag2) (authorityflag..)`: drop the specified authorities from the authority output of the specified tokengroup located at the specified transaction output.

By first creating a new token authority and then dropping one's own token authority, one can send a token authority to a new ION address.

- When calling `createtokenauthorities`, the client 1) spends his own token authority (because the new transaction spends a token authority output in the user's wallet), 2) creates a new transaction output with the specified permissions for the recipient ION address that is specified, and 3) creates a new token authority with the original permissions that is send to the user's own wallet using a fresh change address.
- The format of the `droptokenauthorities` command is structured to avoid dropping more or different authorities than intended. This is why the transaction ID and output number need to be specified, and this is why the needed permission flags need to be specified. They can be: `mint`, `melt`, `child`, `rescript`, `subgroup`, `configure`, or `all`.

*The current case is written for the GuardianValidator management tokens, but can be generalized to user tokens.*

**Preconditions**: 

- The token group has been created and the needed tokens have been minted.

**Steps**:

The steps for a succesful key rotation are:
- Look up the token group ID of the token for which you'll do authority key rotation
- Create a new token authority and send it to an address provided by the new authority owner
- Identify coins in your wallet that hold token authorities for that token group
- Remove (drop) all your token authority coins for that token group

_Look up the token group ID of GuardianValidator_

```
$ tokeninfo name GuardianValidator
[
  {
    "groupID": "bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84",
    "flags": "management",
    "specification": {
      "ticker": "GVT",
      "name": "GuardianValidator",
      "metadata_url": "https://github.com/bytzcurrency/ATP-descriptions/blob/master/BYTZ-regtest-GVT.json",
      "metadata_hash": "f5125a90bde180ef073ce1109376d977f5cbddb5582643c81424cc6cc842babd",
      "decimal_pos": 0,
      "bls_pubkey": "97c40d3489a6109b355a241cfc17863b935f84b6c435c649c6790bbec64b757553885a1cd9ccf22bad67ff04484a1df6"
    }
  }
]
```

GuardianValidator tokens on testnet and regtest are specified by using the token group ID
`bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84`.

_Create a new token authority and send it to an address provided by the new authority owner_

The command to create a new token authority is: 
`createtokenauthorities [TOKENGROUPID] [BYTZADDRESS] (authorityflag1) (authorityflag2) (authorityflag..)`. When no authority flags are specified, all authority permission flags (mint melt child rescript subgroup) are selected. When the user does not have the needed authority, the command fails.

To send a new token authority with all permission flags set to address `TarargnrXzJ1NPW3V2ZdDp62mjGCYaDst8`, use the following command:

```
$ createtokenauthorities bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84 TarargnrXzJ1NPW3V2ZdDp62mjGCYaDst8
0f68518f2497a6082e7b820a9d1cc4097a728924e334fb096c247326b6dae9de
```

To send a new token authority with specific permission flags set (e.g., send a non-renewable mint token authority), specify the needed authority flags on the command line:

```
$ createtokenauthorities bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84 TtDzwAc2geNgRierLphjcSmhZuijZ7A71s mint
d4c2f5a963db656fcadb8a25ce7b0a11f7531ea243e0f3a592d967cf30808895
```
Identify coins in your wallet that hold token authorities_

To drop token authorities, you need to specify the coin that holds the authorities you want to drop through the transaction ID and transaction output, as follows:

```
$ listtokenauthorities bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84
[
  {
    "groupID": "bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84",
    "txid": "d4c2f5a963db656fcadb8a25ce7b0a11f7531ea243e0f3a592d967cf30808895",
    "vout": 0,
    "ticker": "GVT",
    "address": "Td7BnzpUhL4rvreyfrDQ76UC6yts18NW16",
    "tokenAuthorities": "mint melt child rescript subgroup configure"
  },
  {
    "groupID": "bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84",
    "txid": "d4c2f5a963db656fcadb8a25ce7b0a11f7531ea243e0f3a592d967cf30808895",
    "vout": 1,
    "ticker": "GVT",
    "address": "TtDzwAc2geNgRierLphjcSmhZuijZ7A71s",
    "tokenAuthorities": "mint child"
  },
  {
    "groupID": "bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84",
    "txid": "0f68518f2497a6082e7b820a9d1cc4097a728924e334fb096c247326b6dae9de",
    "vout": 1,
    "ticker": "GVT",
    "address": "TarargnrXzJ1NPW3V2ZdDp62mjGCYaDst8",
    "tokenAuthorities": "mint melt child rescript subgroup configure"
  }
]

```

This token authority is specified through providing `0f68518f2497a6082e7b820a9d1cc4097a728924e334fb096c247326b6dae9de 1`.

_Remove a token authority coin_

To remove a token authority from your wallet, you need to call `token dropauthorities` with `all` token authority flags from each token authority coin that you hold for a specific token group.

```
$ droptokenauthorities bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84 0f68518f2497a6082e7b820a9d1cc4097a728924e334fb096c247326b6dae9de 1 mint
{
  "groupID": "bytzreg1zw0tzp0x05szcvhq68gyh9d6v5zhc652q2r8al8dk3r8vauxj3vqsxstc84",
  "transaction": "0f68518f2497a6082e7b820a9d1cc4097a728924e334fb096c247326b6dae9de",
  "vout": 1,
  "coin": "COutput(0f68518f2497a6082e7b820a9d1cc4097a728924e334fb096c247326b6dae9de, 1, 2) [0.00000001]",
  "script": "209eb105e67d202c32e0d1d04b95ba65057c6a8a02867efcedb4467677869458080800000000000000feb6757576a91410fa7a1f6e441de997138e446b3018accd9f15e388ac",
  "destination": "TarargnrXzJ1NPW3V2ZdDp62mjGCYaDst8",
  "authorities_former": "mint melt child rescript subgroup configure",
  "authorities_new": "melt child rescript subgroup configure"
}
generate 1
```

For more information on dropping token authorities (e.g., dropping specific token authority flags while keeping others), see [Drop mint capability](UseCases_tokens_Drop-token-mint-capability).

_Verify transfer of authority_

To verify that the token authority is no longer in our wallet, and that it's still available on the blockchain, use the `scantokens` command
and the `listtokenauthorities` command in conjunction.

For more information on double checking which address holds which token authorities, see [Find token authorities](UseCases_tokens_Find-token-authorities).


**Postconditions**:

- Wallet Y contains a new token authority coin for token group A
- Wallet X no longer contains a token authority coin for token group A

**Related use cases**:

- Case "[Drop mint capability](UseCases_tokens_Drop-token-mint-capability)"
- Case "[Find token authorities](UseCases_tokens_Find-token-authorities)"
- Case "[View information related to a token group](UseCases_tokens_View-token-information)"