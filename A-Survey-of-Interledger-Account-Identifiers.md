# Summary
This document outlines various types of Ledger Account Identifier used in the [Interledger Protocol](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md) (also referred to in this document as `ILP`).  In addition to describing various types of identifier, this document also outlines how each relates to the other, intended use-cases, and possible methodologies for transforming one ILP Identifier to another.

# Identifier Types
This section provides a brief outline of various ILP identifiers in-use or discussed by the community.

## 1. ILP Address
The [Interledger Protocol](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md) defines an `Address` as follows:

> Addresses are hierarchically structured strings consisting of segments delimited by the period (.) character. In order to distinguish the present address format from future or alternative versions, the protocol prefix `ilp:` MUST be used.  

Given the above notation, an ILP Address consists of three parts: a `scheme`, a `Ledger Prefix`, and a `Ledger Account`.  For example, the ILP Address `ilp:us.fed.bank1.alice` has the following characteristics:

* **Scheme**: `ilp:`
* **Ledger Prefix**: `us.fed.bank1`
* **Ledger Account Id**: `alice`

### Motivation
The primary motivation for this identifier is to aid in the routing of ILP payments.  For example, see the discussion in [rfc issue 81](https://github.com/interledger/rfcs/issues/81), specifically:

> _The only point of having ILP addresses to begin with - as opposed to UUIDs for example - is to eliminate routing table redundancies by combining entries with the same prefixes."_  

To accomplish this reduction in routing-table redundancy, the ILP Address allows providers to group themselves by underlying asset _type_.  For example, ILP-enabled ledgers whose underlying currency is `USD` might group themselves under the ILP prefix of `ilp:us.usd`, which provides grouping hints about the asset type provided by any ledgers using that prefix.

Additionally, ILP Addresses provide an abstraction layer for addressing that allows ILP components using divergent transport protocols to operate upon a common address format that is not tied to a particular transport.

### Non-Normative Examples
* `ilp:us.fed.bank1.alice`
* `ilp:us.fed.bank2.bob`
* `ilp:com.example.carol`
* `ilp:钱.有钱.宝`
* `ilp:bitcoin.145b3dEskk1a7Uw4gWBdpa8NFEwbfz2MgT`
* `ilp:iban.IE64BOFI90583812345678`
* `ilp:bic.BOFIIE2D.12345678`
* `ilp:pan.4111111111111111`
* `ilp:paypal.phone.19995550123`

## 2. 'acct' URI
[RFC-7565](https://tools.ietf.org/html/rfc7565) defines a URI scheme to "...identify a user's account at a service provider irrespective of (...) protocol."  

An `acct` URI has, roughly speaking, three parts: a `scheme`, a `User Account`, and a `Service Provider Id`.  For example, the acct URI `acct:alice@us.fed.bank1` has the following characteristics:

* **Scheme**: `acct:`
* **Account Owner**: `alice`
* **Service Provider Id**: `us.fed.bank1`

### Motivation
The primary motivation of RFC-7565 and its `acct` URI is to allow end-users to utilize an email address in their day-to-day interactions with various systems.  For the purposes of ILP, using an identifier that looks like an email address allows end-users to send payments to a familiar identifier type.

For example, the [Simple Payment Setup Protocol](https://github.com/interledger/rfcs/blob/master/0009-simple-payment-setup-protocol/0009-simple-payment-setup-protocol.md) (SPSP) defines a discovery mechanism that uses [Webfinger](https://webfinger.net/) and [RFC7565](https://tools.ietf.org/html/rfc7565) Acct URIs to identify ILP Accounts.  In this fashion, a user might send a payment to `bob@example.com`, and the user's Ledger would translate this into `acct:bob@example.com`, and then utilize WebFinger to determine how to route the actual ILP Payment.

### Examples
* `acct:alice@bank1.fed.us`
* `acct:alice@bank2.fed.us`
* `acct:carol@example.com`
* `acct:宝@钱.有钱`

## 3. Http URL
Certain implementations of ILP utilize HTTP and RESTful APIs to facilitate ILP payments (reference [SPSP](https://github.com/interledger/rfcs/blob/master/0009-simple-payment-setup-protocol/0009-simple-payment-setup-protocol.md) and [Common Ledger API Proposal](https://github.com/interledger/rfcs/pull/125) as examples), and use absolute URLs to both identify and locate resources on Ledgers and Connectors, such as accounts, transfers, and the like.

## Motivation
The primary motivation for using this type of identifier is to allow ILP components to be able to communicate with other ILP components over HTTP.  An example of such communication might be to create a `Transfer` on a Ledger using an HTTP `POST` method at a specific URL, like `https://ledger1.example.com/transfers`.

While URLs are generally used in a RESTful API to both identify and dereference a resource, some APIs utilize a combination of URL and relative URI to identify an account on a certain ledger to identify where a payment should be sent, or where it was sent.  

For example, an ILP-enabled Ledger advertising endpoints conforming to the Common Ledger API (see above) might advertise a Ledger Id of `https://ledger1.example.com` and an account URI of `/alice`.  In these instances, relative URIs are preferred over merely using strings to provide an account aliasing or internal sub-accounting feature where a payment might be sent to `/aliases/ceb8a630-2d9d-4ce2-ad81-72a862659ae8` instead of the real account at `/accounts/1234567890`.  (see [here](https://github.com/interledger/rfcs/pull/125#discussion_r90209207) for more discussion).

## Example Ledger Account Identifiers

* `https://bank1.fed.us/accounts/alice`
* `https://bank2.fed.us/accounts/bob`
* `https://example.com/accounts/carol`
* `https://钱.有钱/accounts/宝`
* `https://www.paypal.com/accounts/eve`

## Example Relative Account Identifiers

* `/accounts/alice`
* `/bob`
* `/accounts/宝`

# Identifier Mapping
This section outlines potential mechanisms to map from one ILP Identifier to another.  This section assumes that the ILP Address is the canonical identifier for any Interledger-addressable account, so moving from one identifier type to another will generally involve translation to or from this identifier type.

Note: This section is not meant to be normative, so it may not provide a full explanation complete transformation from one identifier to another.

## ILP Address -> 'acct' URI
To transform an ILP Address to an acct URI, we can map the ILP Address's `Ledger Account Id` to the acct URI's `User Id`; and we can map the ILP Address's `Ledger Prefix` to the acct URI's `Service Provider Id`.  For example:

* `ilp:us.fed.bank1.alice` --> `acct:alice@bank1.fed.us`
* `ilp:us.fed.bank2.alice` --> `acct:alice@bank2.fed.us`
* `ilp:example.com.carol`  --> `acct:carol@example.com`

Note that this mapping can be easily reversed to map from an acct URI to an ILP address.  Additionally, if this type of mapping is to become commonly used, it would probably be worth standardizing it formally.

## 'acct' URI -> Http URL
This can be accomplished using [WebFinger](https://webfinger.net/) via [RFC-7033](https://tools.ietf.org/html/rfc7033).

## ILP Address -> Http URL
This is not formally standardized, but one way to do this would be to formalize the mapping from `ILP Address` to `acct URI`, and then use WebFinger to determine the Http URL of the specified ILP Address.

## Http URL -> ILP Address
This could be accomplished by dereferencing the URL in a particular fashion, and inspecting some meta-data returned by the response.

# FAQ

1. **For purposes of ILP, which identifier should be used in non-ILP systems (e.g., in an email or SMS message)?**  
Assuming the Interledger community has defined proper mechanisms for mapping ILP identifiers, then non-core-ILP systems _MAY_ use any identifier type when referring to ILP-enabled ledger accounts.  It is expected that these types of systems will skew towards using an identifier type most preferred by end-users, which will probably be an email address or phone number perhaps.

1. **Which identifier should be used in ILP systems (e.g., a Wallet, Ledger, or Connector)?**  
ILP components like Wallets, Ledgers, and Connectors should use ILP Addresses internally, and rely on consuming clients to perform any mapping to other identifier types like URL or URI (including 'acct' URIs).  

[Is this accurate?  Perhpas ILP implementations should also be free to utilize whichever identifier type they prefer, especially if mapping is trivial?]

1. **What benefits does the Interledger Address format provide over a regular `acct` identifiers defined in [rfc7565](https://tools.ietf.org/html/rfc7565)?**  

  We have seen that it is a relatively trivial exercise to translate from an `ilp:` identifier into an `acct:` identifier.  In addition, `acct:` identifiers do not necessarily rely on the DNS system, so it would likewise be possible for ILP components to use `acct` identifiers without necessarily connecting them to the DNS.  Thus, the primary benefit for using ILP Addresses over RFC7565 identifiers is the `ilp` scheme, which allows both humans and machines to easily glean the context of the identifier.  

  That said, rather than using the Interledger Address format defined in [RFC3](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md), it might make sense to define a simple scheme extension to RFC7565 and define an ILP Address like this instead: `ilp:david@usd.example-ledger`.  This identifier type would provide all of the benefits of the RFC3 format, _and_ would potentially be easier for humans to use directly instead of using a surrogate RFC-7565 acct identifier.  

  However, the above idea misses the underlying purpose of the ILP Address, which is to allow ILP components to reduce the size of their routing tables.  Thus, it makes more sense for the canonical id of a ledger account to be something like `ilp:usd.bofa.bob` (i.e., an ILP Address), and then allow an email address (e.g., `acct:bob@example.com`) to be mapped to a corresponding ILP address.  This is a key point: that ILP must allow a user's "common identifier" to be mapped to a "canonical" address so that the identifier shown to a user can serve a different purpose than the identifier used to route payments.

1. Does that mean user will probably be sending money via ILP to email addresses, but routing will occur using ILP Addresses?  
Probably, but not necessarily.  It's possible that end-users will decide to prefer the ILP Address format in day-to-day usages.

1. If end-users utilize email addresses to send and receive payments, how would somebody receive money in different accounts using the same identifier?

  The community has several ideas for how a user might have multiple accounts on a single ledger, but it's unclear how these ideas would allow end-users to specify these accounts to the outside world.  However, it will likely be important to allow end-users to be able to specify multiple accounts for a single ILP payment address (e.g., Bob might want to use a single email address to allow ILP payments in multiple ledgers).  

  As an example, Bob might tell a friend to send him USD $10 to his bank account in the U.S., and then separately instruct another friend to send him EUR $5 to his bank in Switzerland.  It would be nice if Bob didn't have to remember a different ILP address for every account he desired to use via ILP.  One way to make life easier for Bob is for him to extend the `acct` URI and specify additional information such as `usd+bob@example.com` and `eur+bob@example.com`, each of which would be able to route to an actual Ledger using other protocols.

1. How will versioning work for ILP Address identifiers?  
  This is unknown.

1. **Is there an RFC for `ilp` identifiers (similar to what [rfc7565](https://tools.ietf.org/html/rfc7565) defines for acct URIs)?**  
  Not yet, but this is something the community should consider writing if it makes sense.