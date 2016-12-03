# Summary
This document outlines various types of identifier used in the [Interledger Protocol](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md) (hereafter referred to as `ILP`).  In addition to describing various types of identifier, this document also outlines how each relates to the other, intended use-cases, and possible methodologies for transforming one ILP Identifier to another.

# Identifier Types
This section provides a brief outline of various ILP identifiers in-use or discussed by the community.

## 1. ILP Address
The [Interledger Protocol](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md) defines an `Address` as follows:

> Addresses are hierarchically structured strings consisting of segments delimited by the period (.) character. In order to distinguish the present address format from future or alternative versions, the protocol prefix ilp: MUST be used:

### Examples
* `ilp:us.fed.bank1.alice`
* `ilp:us.fed.bank2.bob`
* `ilp:com.example.carol`
* `ilp:钱.有钱.宝`
* `ilp:bitcoin.145b3dEskk1a7Uw4gWBdpa8NFEwbfz2MgT`
* `ilp:iban.IE64BOFI90583812345678`
* `ilp:bic.BOFIIE2D.12345678`
* `ilp:pan.4111111111111111`
* `ilp:paypal.phone.19995550123`

### Motivation
The primary motivation for this identifier is to aid in the routing of ILP payments.  For example, see the discussion in [rfc issue 81](https://github.com/interledger/rfcs/issues/81), specifically, _"The only point of having ILP addresses to begin with - as opposed to UUIDs for example - is to eliminate routing table redundancies by combining entries with the same prefixes."_

### Primary Use Cases
* Mechanism to provide a globally unique address (i.e., a location) of an ILP-enabled account.
* Provides a common scheme for ILP components using divergent underlying protocols to properly address and route towards ILP accounts.  For example, if one ILP module or subnetwork uses HTTP to transmit ILP payments, a separate ILP sub-network could use some other protocol, yet still be compatible.
* Allows ILP ledger providers to be able to group themselves by their underlying asset _types_.  For example, in ILP it will be useful to be able to route payments towards a ledger that supports the destination payment's asset type.  So, using the currency example, IPL-enabled ledgers whose underlying currency is the U.S. Dollar (i.e., USD) might group themselves under the ILP prefix of `ilp:us.fed` or `ilp:usd`, each of which might provide hints about the asset type they provide ILP services for. 

## Local Ledger Address

## 2. RFC7565 Acct URI
The [Simple Payment Setup Protocol](https://github.com/interledger/rfcs/blob/master/0009-simple-payment-setup-protocol/0009-simple-payment-setup-protocol.md) (SPSP) defines a discovery mechanism that uses [Webfinger](https://webfinger.net/) and [RFC7565](https://tools.ietf.org/html/rfc7565) Acct URIs to identify ILP Accounts.  In this fashion, a user might send a payment to `acct:bob@example.com`, and the user's Ledger would translate this into an ILP Address (see above) to send an ILP Payment.

### Examples
* `acct:alice@bank1.fed.us`
* `acct:alice@bank2.fed.us`
* `acct:carol@example.com`
* `acct:宝@钱.有钱`

### Motivation
The primary motivation for RFC7565 and its `acct` URIs is that it allows end-users to utilize an email address in their day-to-day interactions with ILP, while allowing underlying ILP infrastructure to actually do something useful with these identifiers (namely, send an ILP payment).

### Primary Use Cases
* Entered by end-users into Ledgers or other ILP-enabled components that accept end-user input to prepare and process an ILP payment.

## 3. Absolute HTTP URI (URL)
Certain implementations of ILP utilize HTTP and RESTful APIs to facilitate ILP payments (reference [SPSP](https://github.com/interledger/rfcs/blob/master/0009-simple-payment-setup-protocol/0009-simple-payment-setup-protocol.md) and [Common Ledger API Proposal](https://github.com/interledger/rfcs/pull/125) as examples), and use absolute URLs to both identify and locate resources on Ledgers and Connectors, such as accounts, transfers, and the like.

## Examples

* `https://bank1.fed.us/accounts/alice`
* `https://bank2.fed.us/accounts/bob`
* `https://example.com/accounts/carol`
* `https://钱.有钱/accounts/宝`
* `https://www.paypal.com/accounts/eve`

## Motivation
The primary motivation for using this type of identifier is to allow ILP components to be able to communicate with other ILP components over HTTP.  An example of such communication might be to create a `Transfer` on a Ledger using an HTTP `POST` method at a specific URL.

## 4. Relative URI
For certain implementations that utilize absolute URIs (see above) to refer to an Account on a Ledger, a relative URI describes an account on a Ledger.

### Motivation
The primary motivation for using this type of identifier is to allow ledgers to provide an account aliasing or internal sub-accounting feature where a payment might be sent to `/aliases/ceb8a630-2d9d-4ce2-ad81-72a862659ae8` instead of the real account at `/accounts/1234567890`.  (see [here](https://github.com/interledger/rfcs/pull/125#discussion_r90209207) for more discussion).

### Use Cases
This identifier type is used primarily in client-supplied Transfer payloads to indicate local account identifiers that payments should be sent from (e.g., a `[debit_account](https://github.com/mDuo13/rfcs/blob/2adeab20ce240302c0a30ed8473d88665319a5ed/0012-common-ledger-api/0012-common-ledger-api.md#transfer-resource)); or, for a Ledger to indicate where a payment was sent to (e.g., a `[credit_account](https://github.com/mDuo13/rfcs/blob/2adeab20ce240302c0a30ed8473d88665319a5ed/0012-common-ledger-api/0012-common-ledger-api.md#transfer-resource)`).

# Identifier Mapping
This section outlines potential mechanisms to map from one ILP Identifier to another.  This section assumes that the ILP Address is the canonical identifier for any Interledger addressable account, so moving from one identifier type to another will generally involve translation to or from this identifier type.

# FAQ

1. **What benefits does the Interledger Address format provide over a regular `acct` identifiers defined in [rfc7565](https://tools.ietf.org/html/rfc7565)?**  

  We have seen that it is a relatively trivial exercise to translate from an `ilp` schemed identifier into an `acct` identifier.  In addition, `acct` identifiers do not necessarily rely on the DNS system, so it would likewise be possible for ILP components to utilze `acct` identifiers without necessarily connecting them to the DNS.  Thus, the primary benefit for using ILP Addresses over RFC7565 identifiers is the `ilp` scheme, which allows both humans and machines to easily glean the context of the identifier.  

  That said, rather than using the Interledger Address format defined in [RFC3](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md), it might make sense to define a simple scheme extension to RFC7565 and define an ILP Addresse like this instead: `ilp:david@usd.example-ledger`.  This identifier type would provide all of the benefits of the RFC3 format, _and_ would potentially be easier for humans to use directly instead of using a surrogate RFC7565 identifier.  However, this misses the underlying purpose of the ILP Address, which is to allow ILP components to reduce the size of their routing tables.  Thus, it makes more sense for the canonical id of my ledger account to be `ilp:usd.bofa.bob`, and then allow my email address (e.g., `acct:bob@example.com`) to be specified as a destination and mapped to my ILP address.

  It is important, however, to allow end-users to be able to specify multiple accounts for their ILP "identity".  For example, Bob might want to use a single email address to allow ILP payments in multiple ledgers.  As an example, Bob might tell a friend to send him USD $10 to his bank account in the U.S., and then separately instruct another friend to send him EUR $5 to his bank in Switzerland.  It would be nice if Bob didn't have to use two very different ILP addresses to make this happen.  Using the `acct` identifier, Bob would need to use `ilp:usd.bank1.bob` as well as `ilp:eur.bank2.bob`.  However, using the proposed Acct extension, Bob could simply use `usd+bob@example.com` and `eur+bob@example.com`, each of which would be able to route to an actual Ledger via some protocol like SPSP+Webfinger, while at the same time allowing for improved routing-table compression for ILP components. (TODO: Outline a Webfinger flow for these identifiers)