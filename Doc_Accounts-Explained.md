Table of Contents
-----------------
- [Introduction](#introduction)
- [Accounts](#accounts)
- [Account Weaknesses](#account-weaknesses)
- [Account Names](#account-names)
- [The Default Account](#the-default-account)
- [Accounts and Receiving Addresses](#accounts-and-receiving-addresses)
- [Sending](#sending)
- [Account Balance and History](#account-balance-and-history)
- [Typical Uses](#typical-uses)
- [See Also](#see-also)

## Introduction

Think about what happens when you give a bank teller some cash and ask that it be deposited into your account. You tell them your account number, and they credit your account with that amount of money.

The money itself is mixed up with all of the other money in the bank, and is given out to other customers with other account numbers.

With the BYTZ "accounts" feature, you are the bank. The balance you see is the total balance for all accounts, and you can create an arbitrary number of accounts.

When you receive bytz, they are always assigned to one of your accounts, and you can change which account is credited based on which bytz address receives the coins, just like you tell a bank teller which account to credit when you deposit cash in your bank. However, sending bytz is like withdrawing cash from the bank; the coins that are sent out and debited from an account are almost always not the same coins that were deposited into that account.

## Accounts

BYTZ version 0.1.0 and later implements several RPC methods to maintain separate account balances in a single BYTZ wallet.  The accounts feature makes it easy to keep track of how much money you have received from different sources or to keep track of how much money you have spent on different things.

## Account Weaknesses

Since the accounts feature was introduced, several services have used it to keep track of customer's bytz balances and have had the following problems:

* Wallet backups are an issue; if you rely on a good backup of wallet.dat then a backup must be done every time an address is associated with an account and every time the 'move' command is used.
* The accounts code does not scale up to thousands of accounts with tens of thousands of transactions, because by-account (and by-account-by-time) indices are not implemented. So many operations (like computing an account balance) require accessing every wallet transaction.
* Most applications already have a customer database, implemented with MySQL or some other relational database technology. It is awkward at best to keep the bytz-maintained Berkely DB wallet database and the application database backed up and synchronized at all times.

## Account Names

Accounts are named with arbitrary strings; you may use any [JSON](http://www.json.org/) string other than "*" (JSON strings are sent and returned as UTF-8 encoded Unicode).

BYTZ creates two accounts automatically:  it implicitly creates a default account with the empty string as its name, and it explicitly creates an account named **Your Address** when a new wallet is created.

## The Default Account

The default account is named with the empty string ("" in JSON).  Generated coins are always credited to the default account, and the _sendtoaddress_ method always debits the default account.

## Accounts and Receiving Addresses

Each account is associated with zero or more receiving addresses, and every receiving address is associated with exactly one account.  Coins sent to a receiving address in the wallet are credited to the associated account.

Accounts are associated with receiving addresses by using the _getaccountaddress_, _getnewaddress_ or _setaccount_ methods.

_getaccountaddress_ will return the same address until coins are received on that address; once coins have been received, it will generate and return a new address.

_getnewaddress_ always generates and returns a new address.

_setaccount_ changes the account associated with an existing address.  Coins previously received on that address (if any) will be debited from the previous account's balance and credited to the address' new account.  Note that doing so may make the previous account's balance negative.

Use the _getaddressesbyaccount_ method to list all addresses associated with an account.

## Sending

The _sendfrom_ method sends coins and debits the specified account.  It does **not** change BYTZ's algorithm for selecting which coins in the wallet are sent-- you should think of the coins in the wallet as being mixed together when they are received.  There is no way to ask BYTZ to "create a payment transaction using the coins received from these previously received transactions" without using the raw transactions API(which is not part of the account system.)

The _sendtoaddress_ method works like _sendfrom_, but always debits the default account.

The send will fail if the account has insufficient funds, with two exceptions:

  - 'sendtoaddress' always succeeds if there are sufficient funds in the
    server's wallet.  For example, if your wallet account balances were 100 BYTZ in account
    'foo' and 0 BYTZ in the default account, then the balances after _sendtoaddress
    1PC9aZC4hNX2rmmrt7uHTfYAS3hRbph4UN 10.00_ would be 100 in account 'foo' and -10.00 in
    the default account (and the overall server balance would go from 100 to 90 BYTZ).  On
    the other hand, using 'sendfrom' to send from the default account with a zero balance
    will fail with message "Account has insufficient funds".

  - The check for sufficient funds is done before paying transaction fees (if any); if a
    [[transaction fee]] is needed, and there are sufficient funds in the wallet, then the
    transaction fee will be paid and debited from the account.  For example, if account
    'foo' contains 10 bytz, you _sendfrom foo 15VjRaDX9zpbA8LVnbrCAFzrVzN7ixHNsC 10_,
    and the transaction costs 0.01, 'foo's balance will be -0.01 bytz.

## Account Balance and History

The _getbalance_ method returns the bytz balance for either the entire wallet (if no argument is given) or for a particular account.

The _listtransactions <account> [N]_ method returns the last N (default 10) transactions that affected the account's balance.  "listtransactions '*' [N]" will return the last N transactions for all accounts.

## Typical Uses

This section describes how typical web site code running on a web server uses the JSON-RPC API to keep track of customers' accounts.
- Customer **creates an account** on the website:  web server either assigns them a unique customer id number or uses their email address or other unique identifier, calls _getaccountaddress "userid"_ and tells the customer to send to that address to fund their account.
- Customer **receives coins** to fund their account: web server isn't involved.
- Customer is shown their **current balance**:  _getbalance "userid" 6_ to get their 'confirmed' balance, and subtracts it from _getbalance "userid" 0_ to get their 'unconfirmed' balance.
- Show the customer an **itemized list** of transactions:  _listtransactions "userid"_
- Customer **sends coins** to another bytz address: _sendfrom "userid" <address> <amount>_

## See Also

* [API_Calls_list](API_Calls_list)
