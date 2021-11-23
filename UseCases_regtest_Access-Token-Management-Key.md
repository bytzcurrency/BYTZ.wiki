# Use Cases, Scenarios, Walkthroughs - for tokens

## Case "Access the TokenManagementKey"

**Scenario**: Bootstrap the ATP system

**Feature**: The TokenManagementKey unlocks Token Management functions

**Actor**: A tokengroup dev

**Summary**:

The Token Managment public key is defined in src/chainparams.cpp. Like the spork key, this key is different for Mainnet, Testnet and Regtest.
Step by step, the functions managed by this hard coded key will become managed by a limited token (MagicToken), which is easier to
secure by using multi signature addresses and key rotation.
Token Management Transactions demonstrate that they are performed by somebody with access to the Token Management Key by spending ION from the Token Management Address.
- The actor needs to import the Token Management Private Key.
- The actor needs to ensure the Token Management Address has funds (ION).

**Preconditions**: 

- A running node (See e.g. Case "[Start Regtest](UseCases_regtest_Start-regtest.md)")
- The network (Mainnet, Testnet or Regtest) should be past the TokenStart block height
- The network has not yet switched to the use of the Magic Token

**Steps**: 

Regtest's Token Management Public Key is `TqMgq4qkw7bGxf6CDhtDfEqzEtWD5C7x8U` (as defined in `src/chainparams.cpp`), with the corresponding Token Management Private Key `5rE5LTDq3tRhaPW3RT1De35MocGc9wD8foaBGioxSXJsn45XaFG`. The Token Management Private Keys for Mainnet and Testnet are not publicly available. 

```
# Get access to the Token Management Key by importing the Token Management Private Key
importprivkey 5rE5LTDq3tRhaPW3RT1De35MocGc9wD8foaBGioxSXJsn45XaFG

# Move funds into the Token Management Address
sendtoaddress TqMgq4qkw7bGxf6CDhtDfEqzEtWD5C7x8U 1

# Mine 6 Regtest blocks to ensure the funds in the Token Management Address are available for spending
generate 6
```

**Postconditions**:

- The actor now has a wallet.dat that has access to the Token Management Key
- The Token Management Address holds funds (ION) needed to create Token Management Transactions

**Related use cases**:

- Case "[Create Management Tokens](UseCases_tokens_Create-Management-Tokens)"