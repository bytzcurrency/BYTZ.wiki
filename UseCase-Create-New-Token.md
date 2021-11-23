# Creating a new token.
## NOTE: Before creating a regular token the Management Tokens must be available:
**See [Create Management Tokens](UseCases_tokens_Create-Management-Tokens)**
### Create Token 

The syntax for creating a new token is as follows: 

`$ configuretoken  [TICKER] [NAME] [DECIMALPOS] [URL] [DOCUMENTHASH] [true|false]` 

In our example we are creating a test token with the following attributes

**Name:** RegtestToken<br>
**Ticker:** RTTOK <br>
**Decimal Positions:** 0  <br>
**URL:** https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/{id}.json<br>
**Document Hash:** 6ae6f5ddbecb7148a5547ef7f7ad43c625a00f4ae9d623dd4b6febf3c2f005db<br>


**Name:** Max 30 characters.<br>
**Ticker:** Max 10 characters.<br>
**Decimal positions:** Max 16. (More positions after the decimal separator means less positions before the decimal separator, with a maximum of 18 for both together.)<br>
**URL:** Link to the json file containing the token information, including summary and contact (follow the link above to see example of json format). Maxiumum URL length is 98.<br>
**Document Hash:** Hash of json file from the URL link using encodetokenmetadata<br>

**Create your token**
## Generate the metadata for your token
Create a .json file for your token with the following fields (at a minimum) in it
```
{
  "atp": {
    "version": 1,
    "type": "<regular|mgt|nft>"
  },
  "ticker": "<ticker name>",
  "name": "<TokenName",
  "chain": "BYTZ.<mainnet|testnet|regtest>",
  "creator": "<creator name>",
  "description": "<description of token>",
  "attributes_url": "https://github.com/bytzcurrency/ATP-descriptions/blob/main/<mainnet|testnet|regtest>/{id}_attributes.json"
}
```
Create a second .json file with the suffix `_attributes.json`
```
{
  "atp": {
    "version": 1,
    "type": "attributes",
    "metadata_signature": "<fill out later with metadata hash>"
  }
}
```
### Encode the metadata
```
$ encodetokenmetadata "{\"atp\":{\"version\":1,\"type\":\"regular\"},\"ticker\":\"RTTOK\",\"name\":\"Regtest_Token\",\"chain\":\"BYTZ.regtest\",\"description\":\"Regtest token. For Test Only.\", \"description\":\"For testing on regtest\",\"creator\":\"bytzck\",\"external_url\":\"https://github.com/bytzcurrency/BYTZ/wiki\",\"attributes_url\":\"https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/{id}.json\"}"
{
  "hash": "6ae6f5ddbecb7148a5547ef7f7ad43c625a00f4ae9d623dd4b6febf3c2f005db",
  "hex_data": "7b0a202022617470223a207b0a2020202276657273696f6e223a20312c0a2020202274797065223a2022726567756c6172220a20207d2c0a2020227469636b6572223a20225254544f4b222c0a2020226e616d65223a2022526567746573745f546f6b656e222c0a202022636861696e223a20224259545a2e72656774657374222c0a2020226465736372697074696f6e223a20225265677465737420746f6b656e2e20466f722054657374204f6e6c792e222c0a2020226465736372697074696f6e223a2022466f722074657374696e67206f6e2072656774657374222c0a20202263726561746f72223a20226279747a636b222c0a20202265787465726e616c5f75726c223a202268747470733a2f2f6769746875622e636f6d2f6279747a63757272656e63792f4259545a2f77696b69222c0a202022617474726962757465735f75726c223a202268747470733a2f2f6769746875622e636f6d2f6279747a63757272656e63792f4154502d6465736372697074696f6e732f626c6f622f6d61696e2f726567746573742f7b69647d2e6a736f6e220a207d"
}
```
### Create the token
```
$ configuretoken RTTOK RegtestToken 0 https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/{id}.json 6ae6f5ddbecb7148a5547ef7f7ad43c625a00f4ae9d623dd4b6febf3c2f005db true
{
  "groupID": "bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7",
  "transaction": "8b25695ba1cd23f71708e2def26cb41fec7b8bf62c65f79204719a53a780def7"
}
$ generate 1
```
You now need to rename your .json files to `<groupid>.json` and `<groupid._attributes.json`, in this example `bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7.json` and `bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7_attributes.json`. As well you need to edit  `bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7_attributes.json` and replace `<fill out later with metadata hash>` with `6ae6f5ddbecb7148a5547ef7f7ad43c625a00f4ae9d623dd4b6febf3c2f005db` in this example
## Verify token creation and find token creation address
To get the token creation address, add `true` to the `tokeninfo` command
```
$ tokeninfo groupid  bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7 true
[
  {
    "groupID": "bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7",
    "specification": {
      "ticker": "RTTOK",
      "name": "RegtestToken",
      "metadata_url": "https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/{id}.json",
      "metadata_hash": "6ae6f5ddbecb7148a5547ef7f7ad43c625a00f4ae9d623dd4b6febf3c2f005db",
      "decimal_pos": 0
    },
    "creation": {
      "txid": "8b25695ba1cd23f71708e2def26cb41fec7b8bf62c65f79204719a53a780def7",
      "blockhash": "8efca3facf1a965da3ad562a813790f42aeb3e96b9d8acc3acf0078a986902ce",
      "address": "TbnaEBNWziW5LRJsEKRsdujtJmctovEZcc"
    }
  }
]

```
The authority address is auto-created in the token creation process. 

In this case the Authority Address of RTTOK is: `TbnaEBNWziW5LRJsEKRsdujtJmctovEZcc`

It is best to back up the private key of this address in order to ensure you don't lose access to the authority token

## Sign the Token Metadata

Now that we have the Authority address we can sign the Token Metadata using the `hex_data` from the `encodetokenmetadata` command

`$ signtokenmetadata [hex_data] [creation_address]`
```
$ signtokenmetadata 7b0a202022617470223a207b0a2020202276657273696f6e223a20312c0a2020202274797065223a2022726567756c6172220a20207d2c0a2020227469636b6572223a20225254544f4b222c0a2020226e616d65223a2022526567746573745f546f6b656e222c0a202022636861696e223a20224259545a2e72656774657374222c0a2020226465736372697074696f6e223a20225265677465737420746f6b656e2e20466f722054657374204f6e6c792e222c0a2020226465736372697074696f6e223a2022466f722074657374696e67206f6e2072656774657374222c0a20202263726561746f72223a20226279747a636b222c0a20202265787465726e616c5f75726c223a202268747470733a2f2f6769746875622e636f6d2f6279747a63757272656e63792f4259545a2f77696b69222c0a202022617474726962757465735f75726c223a202268747470733a2f2f6769746875622e636f6d2f6279747a63757272656e63792f4154502d6465736372697074696f6e732f626c6f622f6d61696e2f726567746573742f7b69647d2e6a736f6e220a207d TbnaEBNWziW5LRJsEKRsdujtJmctovEZcc

1f365eae864659d2d2eeeaf1fb82c8314430181ec3bb9f66bc1a94a1f2ca516c8b4b942615146163e0f29c4d35a5b9320cdbfb8994035d6293baac6adda6fee416
```

## Mint Tokens
The maximum amount coin tokens you can mint is determined by the
decimal position set during token configuration: the total number of decimal positions before and after the decimal separator is max 18.
The syntax for minting tokens is as follows:

`$ minttoken [GROUPID] [Address] [Amount]`

Create an address to received minted tokens
```
$ getnewaddress RTTOK
Texv1WE9YQxuxVmunagsP1pPnybUGGVHmJ
```
Send the mint command using the Group ID of your created token, the address we just created, followed by the amount of tokens you would like to mint
```
$ minttoken bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7 Texv1WE9YQxuxVmunagsP1pPnybUGGVHmJ 10000
7a692a2e117efd422b472e19f4b891e3315bc2e2d21ecc17758fe48304541ff4
```
A TXid (transaction ID) means the transaction was valid and coins were minted, wait for 1 confirmation on the tx.

## Verify your minted balance

```
$ gettokenbalance
[
  {
    "groupID": "bytzreg1z07vx3txlvj764y2sweqxud3mt2g6jvnxeukje3k27arf92u6mhqq82jcl7",
    "ticker": "RTTOK",
    "name": "RegtestToken",
    "balance": "10000",
    "authorities": "mint melt child rescript subgroup configure"
  },
]
```
Token creation process is complete. 
## Related Use Cases 

[Use Cases - Send Tokens](UseCases_tokens_Send-tokens)<br>
[Use Cases - Create new NFT](UseCases_nft_Create-new-NFT)