# Creating a new NFT.

NFTs have the following characteristics:
- NFTs are identified by a name. The name can be at max 80 characters long (including white space).
- NFTs have a fixed mint amount. All minted tokens are identical. For classical single mint NFTs, use a mint amount of 1.
- The URL points to a token description document. This document is immutable. This is enforced by including the document's hash in the blockchain.
- The token description document is a json file. This file has several required fields. One of them is the URL of a token attributes file. This attributes file is NOT immutable.
- NFTs can have data embedded in the blockchain. The data should be base64 encoded.
- The decoded data cannot be larger than 98300 bytes.

### Create NFT



#### In our example we are creating a test NFT with the following attributes

**Name:** John Doe concert tickets - Garden of Eden tour<br>
**Amount:** 300  <br>
**URL:** https://yourtickettomusic.com/nft/{id}_attributes.json<br>
**Data:** ![DOE.png](nft/DOE.png) ([DOE.png](nft/DOE.png))<br>
## Generate the metadata for your NFT
Create a .json file for your NFT with the following fields (at a minimum) in it
```
{
  "atp": {
    "version": 1,
    "type": "nft"
  },
  "name": "<NFT Name>",
  "chain": "BYTZ.<mainnet|testnet|regtest>",
  "creator": "<creator name>",
  "description": "<description of token>",
  "attributes_url": "<URL of json file with (mutable) token attributes>"
}
```
Create a second .json file with the suffix `_attributes.json` with the following fields (at a minimum) in it
```
{
  "atp": {
    "version": 1,
    "type": "attributes",
    "metadata_signature": "<fill out later with metadata hash>"
  }
}
```

An example token description document would be the document below, to which we could refer to with the following URL: https://yourtickettomusic.com/nft/{id}.json
Note that {id} is a placeholder, which all clients will expand to the groupID of the token. When uploading the actual json file, the placeholder should also be substituted with the full groupID, which will be available only after running the configurenft command.


```
{
  "atp": {
    "version": 1,
    "type": "nft"
  },
  "name": "John Doe concert tickets - Garden of Eden tour",
  "chain": "BYTZ.regtest",
  "creator": "DoeTours Ltd.",
  "description": "From April 1st through April 9th, John Doe will visit Eden, NC. This booking grants you access.",
  "external_url": "https://yourtickettomusic.com/nft/{id}/",
  "image": "https://www.stockvault.net/data/2018/10/09/255077/preview16.jpg",
  "attributes": [
    {
      "trait_type": "Ticket class",
      "value": "Gold"
    },
    {
      "display_type": "currency_dollar",
      "trait_type": "Base price",
      "value": "50.0"
    },
    {
      "trait_type": "Allow resale",
      "value": "Yes"
    }
  ],
  "attributes_url": "https://yourtickettomusic.com/nft/{id}_attributes.json"
}
```

With a (mutable) attributes file to be published here: https://yourtickettomusic.com/nft/{id}_attributes.json:

```
{
  "atp": {
    "version": 1,
    "type": "attributes",
    "metadata_signature": "<fill out later>"
  }
},
{
  "display_type": "number",
  "trait_type": "Tickets sold",
  "value": "0"
},
{
  "display_type": "currency_dollar",
  "trait_type": "Max price",
  "value": "65"
}
```

### Encode the metadata

The `encodetokenmetadata` command is used to create the token description document's hash and to create a binary data element that can be signed. This command converts the json data to a standardized form.
The RPC command expects minified json data. Also, escape characters need to be added to be able to pass the data to the command. Many online tools exist to support in this. For example:

[onlinejsontools](https://onlinejsontools.com/minify-json?chain=escape-string)
([example](https://onlinejsontools.com/minify-json?chain=escape-string&input=%7B%0A%20%20%22atp%22%3A%20%7B%0A%20%20%20%20%22version%22%3A%201%2C%0A%20%20%20%20%22type%22%3A%20%22nft%22%0A%20%20%7D%2C%0A%20%20%22name%22%3A%20%22John%20Doe%20concert%20tickets%20-%20Garden%20of%20Eden%20tour%22%2C%0A%20%20%22chain%22%3A%20%22BYTZ.regtest%22%2C%0A%20%20%22creator%22%3A%20%22DoeTours%20Ltd.%22%2C%0A%20%20%22description%22%3A%20%22From%20April%201st%20through%20April%209th%2C%20John%20Doe%20will%20visit%20Eden%2C%20NC.%20This%20booking%20grants%20you%20access.%22%2C%0A%20%20%22external_url%22%3A%20%22https%3A%2F%2Fyourtickettomusic.com%2Fnft%2F%7Bid%7D%2F%22%2C%0A%20%20%22image%22%3A%20%22https%3A%2F%2Fwww.stockvault.net%2Fdata%2F2018%2F10%2F09%2F255077%2Fpreview16.jpg%22%2C%0A%20%20%22attributes%22%3A%20%5B%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%22trait_type%22%3A%20%22Ticket%20class%22%2C%0A%20%20%20%20%20%20%22value%22%3A%20%22Gold%22%0A%20%20%20%20%7D%2C%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%22display_type%22%3A%20%22currency_dollar%22%2C%0A%20%20%20%20%20%20%22trait_type%22%3A%20%22Base%20price%22%2C%0A%20%20%20%20%20%20%22value%22%3A%20%2250.0%22%0A%20%20%20%20%7D%2C%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%22trait_type%22%3A%20%22Allow%20resale%22%2C%0A%20%20%20%20%20%20%22value%22%3A%20%22Yes%22%0A%20%20%20%20%7D%0A%20%20%5D%2C%0A%20%20%22attributes_url%22%3A%20%22https%3A%2F%2Fyourtickettomusic.com%2Fnft%2F%7Bid%7D_attributes.json%22%0A%7D))


The actual RPC command could be as followed:

```
$ encodetokenmetadata "{\"atp\":{\"version\":1,\"type\":\"nft\"},\"name\":\"John Doe concert tickets - Garden of Eden tour\",\"chain\":\"BYTZ.regtest\",\"creator\":\"DoeTours Ltd.\",\"description\":\"From April 1st through April 9th, John Doe will visit Eden, NC. This booking grants you access.\",\"external_url\":\"https://yourtickettomusic.com/nft/{id}/\",\"image\":\"https://www.stockvault.net/data/2018/10/09/255077/preview16.jpg\",\"attributes\":[{\"trait_type\":\"Ticket class\",\"value\":\"Gold\"},{\"display_type\":\"currency_dollar\",\"trait_type\":\"Base price\",\"value\":\"50.0\"},{\"trait_type\":\"Allow resale\",\"value\":\"Yes\"}],\"attributes_url\":\"https://yourtickettomusic.com/nft/{id}_attributes.json\"}"
{
  "hash": "40ecb109b69fc5a694c402e991a40601127881e9225536216c3c242e8229b2de",
  "hex_data": "7b0a202022617470223a207b0a2020202276657273696f6e223a20312c0a2020202274797065223a20226e6674220a20207d2c0a2020226e616d65223a20224a6f686e20446f6520636f6e63657274207469636b657473202d2047617264656e206f66204564656e20746f7572222c0a202022636861696e223a20224259545a2e72656774657374222c0a20202263726561746f72223a2022446f65546f757273204c74642e222c0a2020226465736372697074696f6e223a202246726f6d20417072696c20317374207468726f75676820417072696c203974682c204a6f686e20446f652077696c6c207669736974204564656e2c204e432e205468697320626f6f6b696e67206772616e747320796f75206163636573732e222c0a20202265787465726e616c5f75726c223a202268747470733a2f2f796f75727469636b6574746f6d757369632e636f6d2f6e66742f7b69647d2f222c0a202022696d616765223a202268747470733a2f2f7777772e73746f636b7661756c742e6e65742f646174612f323031382f31302f30392f3235353037372f7072657669657731362e6a7067222c0a20202261747472696275746573223a205b0a2020207b0a202020202274726169745f74797065223a20225469636b657420636c617373222c0a202020202276616c7565223a2022476f6c64220a2020207d2c0a2020207b0a2020202022646973706c61795f74797065223a202263757272656e63795f646f6c6c6172222c0a202020202274726169745f74797065223a202242617365207072696365222c0a202020202276616c7565223a202235302e30220a2020207d2c0a2020207b0a202020202274726169745f74797065223a2022416c6c6f7720726573616c65222c0a202020202276616c7565223a2022596573220a2020207d0a20205d2c0a202022617474726962757465735f75726c223a202268747470733a2f2f796f75727469636b6574746f6d757369632e636f6d2f6e66742f7b69647d5f617474726962757465732e6a736f6e220a207d"
}
```

The json file as it is processed for hashing can be retrieved from the hex_data as follows:

```
decodetokenmetadata <hex_data>
```

### Encode optional binary file

A binary file can be included in the on-chain data for the NFT. The binary data needs to be base64 encoded.
This can be done using online tools (e.g., [Base64.guru](https://base64.guru/converter/encode/file)) or using the linux command line (e.g. `base64 -w0 DOE.png`).

The example file [DOE.png](DOE.png) is encoded to the following base64 string:
```
iVBORw0KGgoAAAANSUhEUgAAAC0AAAAXCAIAAAAQmVEGAAAAA3NCSVQICAjb4U/gAAADuElEQVRIic1WTWzbZBh+7LhO1HzN3CyRO9Z0FUGqJ1XpoRM/5VCJvx44TALBDusVJnHggoTEoQd+JNQL4gAHkJg40MN2QJwqAdukVOoqpFWihYMjSGmbos3Lj5P1y2bHbszBduI4jjuEhPoqh/f7vud73+d7/xxmYmICJ0A4V2GCTq3jrntvBYIDzQa4sHnMnHt3+YzQOWuZVNXrJVrIl3/N02YryD4Zzl1+YnYuMSbyXMukysPd23fzK2rVC2aGX/k296wYQqJ5863f1g/giYdXeI6IHBHj4xfE+cXajx/+sbnT81hm7PQby1lJZLv4TGL6UkKaU669/1dRPS4GAcIGbXqccmLy1eWpGe+bmNjckoeEF5wRX38vHR/ky/L/vFd92PbutUJeZoWMMHMxPXmaBYARYeHKqPyRqgMAYvMTz2cdEsZ++dZKpcLHn1kcf0pkAcRmx+dz5dVtPwdza+ebrx70U6sr9tt8PKw2lRt7G9jbULdu1F774vx0EgBis6I0qm6pABPJviTEbLD+4Kel4qYCoFEsRd75/GwKABOVXk6sbve5pEZlRzsaGKrAvNhSa9z84dDReZKVGAAYimclNxhy+XfFBRfKcslRyRQJKM1jGiewTl1pbNM6RgQADJeSotjQkIyliHNKS029A7X0v0ttZFgAEIkwBMXotUWGUtlYz44FTdEazcfggfsP64DdzyTJAxpGoy4NNO97w2xR1QCiAMBzhAC9XcPlnrzypd/8wdXNq9dtviF5AUDbpjsPIsOM7aPD3Gy1vVjPMhIb2DODJDweAHhXCZhm7f6tMLH8I9fqrsN5ELb7esMCAN00O1d5DuimhuM7sT3Smn5L5nph+WN1YL8ckxdxuDPsaa0FAHWddkiKEQ+UIaNDjtoyKcW/lFAeQo44PCyzWtABoKZVXB8kE492aUTPZlxbCq34muW/8GCSp164OOIsWrQoWwBgNIuyUxbcVHraHRSMlJYyjn4o02qAuXAevvpgWCKdOse4cz3pmr6jyHYfWkd//lzXLiRjAKKJhU+y3HflapQ8fflMyoZaunyjf34HzQ8AllUv6brRzwPs5KXzkz7wYf3W12pnZOlr++tvCi9mWQBcJr3wQdoLfnTnYK3v44IB88Pz3Q+vUwvGvdrqUmFL8W5q658W5WpA0xr7yveflft65XGEc/z1NHerrVG9skP38sovedrsL7qD6vW3H80sjs8+lxgTuQjatER3b99dW1GrPrDlHRIhwpyQ/6fhefn/5KTw+AcXzGpXcB727gAAAABJRU5ErkJggg==
```

### Create the NFT

#### The syntax for creating a new NFT is as follows: 

`$ configurenft [NAME] [MINT_AMOUNT] [METADATA_URL] [METADATA_HASH] [DATA] [DATA_FILENAME] [CONFIRM_SEND]` 

#### To create the nft using the 'configurenft' command you'll need the following:
`name`  -The token/NFT Name

`mint_amount` - The fixed mint amount This amount MUST be minted in the token's first and only mint action

`metadata_url` - The URL of the token's description document (https://yourtickettomusic.com/nft/{id}.json)

`metadata_hash` - Hash of the token description document

`data`  - Base64 encoded data of the file

`data_filename`-  Filename for the base64 encoded data (and the NFT)

`confirm_send` - use `true` to send the configure tx

```
$ configurenft "John Doe concert tickets - Garden of Eden tour" 300 "https://yourtickettomusic.com/nft/{id}.json" 40ecb109b69fc5a694c402e991a40601127881e9225536216c3c242e8229b2de "iVBORw0KGgoAAAANSUhEUgAAAC0AAAAXCAIAAAAQmVEGAAAAA3NCSVQICAjb4U/gAAADuElEQVRIic1WTWzbZBh+7LhO1HzN3CyRO9Z0FUGqJ1XpoRM/5VCJvx44TALBDusVJnHggoTEoQd+JNQL4gAHkJg40MN2QJwqAdukVOoqpFWihYMjSGmbos3Lj5P1y2bHbszBduI4jjuEhPoqh/f7vud73+d7/xxmYmICJ0A4V2GCTq3jrntvBYIDzQa4sHnMnHt3+YzQOWuZVNXrJVrIl3/N02YryD4Zzl1+YnYuMSbyXMukysPd23fzK2rVC2aGX/k296wYQqJ5863f1g/giYdXeI6IHBHj4xfE+cXajx/+sbnT81hm7PQby1lJZLv4TGL6UkKaU669/1dRPS4GAcIGbXqccmLy1eWpGe+bmNjckoeEF5wRX38vHR/ky/L/vFd92PbutUJeZoWMMHMxPXmaBYARYeHKqPyRqgMAYvMTz2cdEsZ++dZKpcLHn1kcf0pkAcRmx+dz5dVtPwdza+ebrx70U6sr9tt8PKw2lRt7G9jbULdu1F774vx0EgBis6I0qm6pABPJviTEbLD+4Kel4qYCoFEsRd75/GwKABOVXk6sbve5pEZlRzsaGKrAvNhSa9z84dDReZKVGAAYimclNxhy+XfFBRfKcslRyRQJKM1jGiewTl1pbNM6RgQADJeSotjQkIyliHNKS029A7X0v0ttZFgAEIkwBMXotUWGUtlYz44FTdEazcfggfsP64DdzyTJAxpGoy4NNO97w2xR1QCiAMBzhAC9XcPlnrzypd/8wdXNq9dtviF5AUDbpjsPIsOM7aPD3Gy1vVjPMhIb2DODJDweAHhXCZhm7f6tMLH8I9fqrsN5ELb7esMCAN00O1d5DuimhuM7sT3Smn5L5nph+WN1YL8ckxdxuDPsaa0FAHWddkiKEQ+UIaNDjtoyKcW/lFAeQo44PCyzWtABoKZVXB8kE492aUTPZlxbCq34muW/8GCSp164OOIsWrQoWwBgNIuyUxbcVHraHRSMlJYyjn4o02qAuXAevvpgWCKdOse4cz3pmr6jyHYfWkd//lzXLiRjAKKJhU+y3HflapQ8fflMyoZaunyjf34HzQ8AllUv6brRzwPs5KXzkz7wYf3W12pnZOlr++tvCi9mWQBcJr3wQdoLfnTnYK3v44IB88Pz3Q+vUwvGvdrqUmFL8W5q658W5WpA0xr7yveflft65XGEc/z1NHerrVG9skP38sovedrsL7qD6vW3H80sjs8+lxgTuQjatER3b99dW1GrPrDlHRIhwpyQ/6fhefn/5KTw+AcXzGpXcB727gAAAABJRU5ErkJggg==" "DOE.png" true

{
  "groupID": "bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd",
  "transaction": "c811c9c918cfcab8211aeb783476b35de2eba268918cc2556ba1e3968953083e"
}
$ generate 1
```

## Verify token creation and find token creation address

To get the token token creation address, use the `tokeninfo` command. Add the parameters `true true` to respectively get the extended token information and the token binary data fields.

(If you do not want to see the `creation` field or the `data` fields, replace `true` with `false` in the above command.)

```
$ tokeninfo groupid  bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd true true
[
  {
    "groupID": "bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd",
    "specification": {
      "name": "",
      "metadata_url": "https://yourtickettomusic.com/nft/{id}.json",
      "metadata_hash": "40ecb109b69fc5a694c402e991a40601127881e9225536216c3c242e8229b2de",
      "data_filename": "DOE.png",
      "data_base64": "iVBORw0KGgoAAAANSUhEUgAAAC0AAAAXCAIAAAAQmVEGAAAAA3NCSVQICAjb4U/gAAADuElEQVRIic1WTWzbZBh+7LhO1HzN3CyRO9Z0FUGqJ1XpoRM/5VCJvx44TALBDusVJnHggoTEoQd+JNQL4gAHkJg40MN2QJwqAdukVOoqpFWihYMjSGmbos3Lj5P1y2bHbszBduI4jjuEhPoqh/f7vud73+d7/xxmYmICJ0A4V2GCTq3jrntvBYIDzQa4sHnMnHt3+YzQOWuZVNXrJVrIl3/N02YryD4Zzl1+YnYuMSbyXMukysPd23fzK2rVC2aGX/k296wYQqJ5863f1g/giYdXeI6IHBHj4xfE+cXajx/+sbnT81hm7PQby1lJZLv4TGL6UkKaU669/1dRPS4GAcIGbXqccmLy1eWpGe+bmNjckoeEF5wRX38vHR/ky/L/vFd92PbutUJeZoWMMHMxPXmaBYARYeHKqPyRqgMAYvMTz2cdEsZ++dZKpcLHn1kcf0pkAcRmx+dz5dVtPwdza+ebrx70U6sr9tt8PKw2lRt7G9jbULdu1F774vx0EgBis6I0qm6pABPJviTEbLD+4Kel4qYCoFEsRd75/GwKABOVXk6sbve5pEZlRzsaGKrAvNhSa9z84dDReZKVGAAYimclNxhy+XfFBRfKcslRyRQJKM1jGiewTl1pbNM6RgQADJeSotjQkIyliHNKS029A7X0v0ttZFgAEIkwBMXotUWGUtlYz44FTdEazcfggfsP64DdzyTJAxpGoy4NNO97w2xR1QCiAMBzhAC9XcPlnrzypd/8wdXNq9dtviF5AUDbpjsPIsOM7aPD3Gy1vVjPMhIb2DODJDweAHhXCZhm7f6tMLH8I9fqrsN5ELb7esMCAN00O1d5DuimhuM7sT3Smn5L5nph+WN1YL8ckxdxuDPsaa0FAHWddkiKEQ+UIaNDjtoyKcW/lFAeQo44PCyzWtABoKZVXB8kE492aUTPZlxbCq34muW/8GCSp164OOIsWrQoWwBgNIuyUxbcVHraHRSMlJYyjn4o02qAuXAevvpgWCKdOse4cz3pmr6jyHYfWkd//lzXLiRjAKKJhU+y3HflapQ8fflMyoZaunyjf34HzQ8AllUv6brRzwPs5KXzkz7wYf3W12pnZOlr++tvCi9mWQBcJr3wQdoLfnTnYK3v44IB88Pz3Q+vUwvGvdrqUmFL8W5q658W5WpA0xr7yveflft65XGEc/z1NHerrVG9skP38sovedrsL7qD6vW3H80sjs8+lxgTuQjatER3b99dW1GrPrDlHRIhwpyQ/6fhefn/5KTw+AcXzGpXcB727gAAAABJRU5ErkJggg=="
    },
    "creation": {
      "txid": "c811c9c918cfcab8211aeb783476b35de2eba268918cc2556ba1e3968953083e",
      "blockhash": "4b904049cb8bab01ba054187d3762f72988415d1143af46d6d99f31c92591f85",
      "address": "TxLx8FdCXUvwM5d5fmJW7ZdyDmhfsww5Ac"
    }
  }
]

```

The `creation address` is the address that receives the token authorities for this NFT. Also, this is the address that is used to sign the token description document to proof that it is tied to the actual token on the blockchain.

In this case the Creation Address of the NFT is: `TxLx8FdCXUvwM5d5fmJW7ZdyDmhfsww5Ac`

It is best to back up the private key of this address in order to ensure you don't lose access to the authority token


### Sign and publish the token description document

Now that we have the Creation address we can sign the Token description document using the `hex_data` from the `encodetokenmetadata` command

`$ signtokenmetadata [hex_data] [creation_address]`
```
$ signtokenmetadata 7b0a202022617470223a207b0a2020202276657273696f6e223a20312c0a2020202274797065223a20226e6674220a20207d2c0a2020226e616d65223a20224a6f686e20446f6520636f6e63657274207469636b657473202d2047617264656e206f66204564656e20746f7572222c0a202022636861696e223a20224259545a2e72656774657374222c0a20202263726561746f72223a2022446f65546f757273204c74642e222c0a2020226465736372697074696f6e223a202246726f6d20417072696c20317374207468726f75676820417072696c203974682c204a6f686e20446f652077696c6c207669736974204564656e2c204e432e205468697320626f6f6b696e67206772616e747320796f75206163636573732e222c0a20202265787465726e616c5f75726c223a202268747470733a2f2f796f75727469636b6574746f6d757369632e636f6d2f6e66742f7b69647d2f222c0a202022696d616765223a202268747470733a2f2f7777772e73746f636b7661756c742e6e65742f646174612f323031382f31302f30392f3235353037372f7072657669657731362e6a7067222c0a20202261747472696275746573223a205b0a2020207b0a202020202274726169745f74797065223a20225469636b657420636c617373222c0a202020202276616c7565223a2022476f6c64220a2020207d2c0a2020207b0a2020202022646973706c61795f74797065223a202263757272656e63795f646f6c6c6172222c0a202020202274726169745f74797065223a202242617365207072696365222c0a202020202276616c7565223a202235302e30220a2020207d2c0a2020207b0a202020202274726169745f74797065223a2022416c6c6f7720726573616c65222c0a202020202276616c7565223a2022596573220a2020207d0a20205d2c0a202022617474726962757465735f75726c223a202268747470733a2f2f796f75727469636b6574746f6d757369632e636f6d2f6e66742f7b69647d5f617474726962757465732e6a736f6e220a207d TxLx8FdCXUvwM5d5fmJW7ZdyDmhfsww5Ac

20abd7d0eca88855f1adce0893cb925f8b84c9e2dbc905e780c05c97d2f537360a4dd753c671e728d69a0d8d960848555400fbf7ed5f92335dc0c774fb1907cf66
```

You now need to rename your .json files to `<groupid>.json` and `<groupid._attributes.json`, in this example `bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd.json` and `bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd_attributes.json`. As well you need to edit  `bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd_attributes.json` and replace `<fill out later>` with the signature that was produced just now (`20abd7d0eca88855f1adce0893cb925f8b84c9e2dbc905e780c05c97d2f537360a4dd753c671e728d69a0d8d960848555400fbf7ed5f92335dc0c774fb1907cf66` in this example).

## Mint Tokens
The exact amount of NFTs you must mint is determined by the amount set during NFT configuration.
The syntax for minting NFTs is as follows:

`$ minttoken [GROUPID] [Address] [Amount]`

Create an address to received minted tokens
```
$ getnewaddress
TgKJ4M4kKspTmCzAww76VU69u1vVdVcZRP
```

Send the mint command using the Group ID of your created NFT, the address we just created, followed by the amount of NFTs to mint

```
$ minttoken bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd TgKJ4M4kKspTmCzAww76VU69u1vVdVcZRP 300
b96983c19c3047d8c81d74c83fb8498e7ab6cc2949a951a55b14fc8a32c2df82
```
A TXid (transaction ID) means the transaction was valid and coins were minted, wait for 1 confirmation on the tx.

## Verify your minted balance

```
$ gettokenbalance
[
  {
    "groupID": "bytzreg1zd0pvr2y6ma2fcylzp4v6txu7gqgzy3rwty68sh92k5fj5lj69a3q9hx0nd",
    "ticker": "",
    "name": "John Doe concert tickets - Garden of Eden tour",
    "balance": "300"
  }
]
```
Token creation process is complete.
(Note that before minting the NFTs your balance will show that you have `mint` and `nochild` token authorities for your NFT, and after minting the NFTs you will no longer have these authorities. This is how the network enforces that you can `mint` exactly once.)

## Related Use Cases 

[Use Cases - Send Tokens](UseCases_tokens_Send-tokens)<br>
[Use Cases - Create new token](UseCase-Create-New-Token)
