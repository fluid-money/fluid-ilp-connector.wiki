# Summary
This document outlines various types of Ledger Account Identifier used in the [Interledger Protocol](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md) (also referred to in this document as `ILP`).  In addition to describing various types of identifier, this document also outlines how each relates to the other, intended use-cases, and possible methodologies for transforming one ILP Identifier to another.

# Identifier Types
This section provides a brief outline of various ILP identifiers in-use or discussed by the community.

## 1. Interledger Address
An Interledger Address is an identifier used to aid the routing of ILP payments to the correct destination.  
Formally, the [Interledger Protocol](https://github.com/interledger/rfcs/blob/master/0003-interledger-protocol/0003-interledger-protocol.md) defines an `Address` as follows:

> Addresses are hierarchically structured strings consisting of segments delimited by the period (.) character. In order to distinguish the present address format from future or alternative versions, the protocol prefix `ilp:` MUST be used.  

Using the definition above, an Interledger Address consists of three main parts: a `scheme`, a `Ledger Prefix`, and a `Ledger Account`.  For example, the ILP Address `ilp:us.fed.bank1.alice` has the following characteristics:

* **Scheme**: `ilp:`
* **Ledger Prefix**: `us.fed.bank1`
* **Ledger Account Id**: `alice`

In addition, [RFC Issue #132](https://github.com/interledger/rfcs/issues/132) outlines additional conventions that might be employed via an Interledger Address.  For example:

```
allocationscheme.neighborhood.subneighborhoods.ledgergroup.ledger.account.subledger.subsubledger
```

This breaks down to the following:

* allocationscheme [1] - Address allocation scheme; always g for general allocation scheme
* neighborhood [0..n] - Any segments used for grouping ledgers together.
* ledger [1] - Name of a specific ledger.
* subledger [0..n] - Names of subledgers.
* accountgroup [0..n] - Any segments used to group accounts on the ledger.
* account [1] - Name of a specific account.
* interaction [0..n] - Any segments used to identify a specific interaction, e.g. IPR UUID.

So, the minimal address would be g.acme.bob. And a complex example would be:

`g.us.fed.ach.0.acmebank.swx0a0.acmecorp.sales.199.cdfa5e16-e759-4ba3-88f6-8b9dc83c1868.2`, which might break down as:

* Allocation scheme: g
* Neighborhoods: us, fed, ach, 0, acmebank
* Ledger: swx0a0
* Subledger: acmecorp
* Account group: sales
* Account: 199
* Interaction: cdfa5e16-e759-4ba3-88f6-8b9dc83c1868, 2

### Motivation
The primary motivation for this identifier is to aid in the routing of ILP payments to the correct destination.  For example, see the discussion in [RFC Issue 81](https://github.com/interledger/rfcs/issues/81), specifically:

> _The only point of having ILP addresses to begin with - as opposed to UUIDs for example - is to eliminate routing table redundancies by combining entries with the same prefixes."_  

To accomplish this routing goal, The ILP Address can be described as follows: 

> A low-level identifier used by ILP Connectors to forward a payment to the intended destination. They're designed such that accounts that are close to each other in the ILP topology tend to have common prefixes, which will allow connectors to simplify their routing tables.

To accomplish this reduction in routing-table redundancy, the ILP Address allows providers to group themselves by underlying asset _type_.  For example, ILP-enabled ledgers whose underlying currency is `USD` might group themselves under the ILP prefix of `ilp:us.usd`, which provides grouping hints about the asset type provided by any ledgers using that prefix.

> An ILP Address essentially specifies which account (in an accounting sense) a payment should be delivered to. It goes from less specific to more specific

Despite how it may seem, however, Interledger Addresses are not meant (generally speaking) for human consumption.  Quoting @justmoon again:

> Our experience so far is that the most confusing thing about ILP Addresses is that they are ASCII characters, whereas IP Addresses are just numbers. Many people have interpreted that to mean that ILP Addresses are user-facing. They are not! They are similarly ephemeral and low-level as IP Addresses, and a user should never see one. They are used for routing and nothing else.

Finally, Interledger Addresses provide an abstraction layer for ILP addressing that allows ILP components using divergent transport protocols to operate upon a common address format that is not tied to a particular transport protocol.  For example, using the ILP Address abstraction, it becomes possible to send ILP Payments from a Ledger Account identified by a URL to a Ledger Account defined by an RFC-2822 email address (so long as there is a suitable translation mechanism from each native Ledger identifier to ILP Address).

Per @justmoon: 

> Note that this scheme is meant to be very flexible and it doesn't matter if people use very different schemas as long as:
>
> - Ledgers with shared prefixes tend to be close together in the liquidity graph
> - Prefixes of subledgers start with the prefix of their parent ledger

Finally, for more details about why ILP Addresses are limited to the numbers, letters, and a few special ASCII characters, see [this discussion here](https://github.com/interledger/rfcs/pull/154/commits/9e2d1f14917cb2bd441fbf52e4a0a3d775b80d0a#r99957432).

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
The primary motivation of RFC-7565 and its `acct` URI is to allow end-users to utilize an email address in their day-to-day interactions with various systems.  For the purposes of ILP, using an identifier that looks like an email address allows end-users to send payments to a familiar identifier type that can be used to quickly and easily reference a Ledger account.

For example, the [Simple Payment Setup Protocol](https://github.com/interledger/rfcs/blob/master/0009-simple-payment-setup-protocol/0009-simple-payment-setup-protocol.md) (SPSP) defines a discovery mechanism that uses [WebFinger](https://webfinger.net/) and [RFC7565](https://tools.ietf.org/html/rfc7565) `acct://` URIs to identify ILP Accounts.  This specification allows an SPSP identifier to be resolved into a set of rich metadata which specifies the types of payments that are possible to do with that destination.

Some use case examples include:

* A user might send a payment to `bob@example.com`.  The payment sender's Ledger would translate this destination email address into `acct:bob@example.com`, and then utilize WebFinger to determine how to route the actual ILP Payment towards an ILP Address.

* bob@acme.com is Bob's account at ACME. SPSP clients would be able to get Bob's name and avatar (if Bob chose to make that information public) and submit a message to Bob to go along with the payment. They would also be able to learn about limits.  For example, Bob's bank has a rule that he can't be sent more than 100 USD at once.

* 138591359@amazon.com could be a specific Amazon invoice. SPSP clients would be able to ensure that the invoice can't be paid twice by accident, can't be overpaid and even provide the user with links to things like order status etc.

### Examples
* `alice@bank1.fed.us`
* `acct:alice@bank2.fed.us`
* `carol@example.com`
* `acct:宝@钱.有钱`

## 3. URI and URL
Certain implementations of ILP utilize HTTP and RESTful APIs to facilitate ILP payments (reference [SPSP](https://github.com/interledger/rfcs/blob/master/0009-simple-payment-setup-protocol/0009-simple-payment-setup-protocol.md) and [Common Ledger API Proposal](https://github.com/interledger/rfcs/pull/125), as well as [Five Bells Ledger](https://github.com/interledgerjs/five-bells-ledger), as examples).  These implementations use absolute URIs, URLs, and relative URIs to both identify and locate resources on Ledgers, such as accounts, transfers, and the like.  Specifically, in the Five Bells case, Account URI is the identifier used by Five Bells ledgers and their clients to refer to accounts.

## Motivation
The primary motivation for using this type of identifier is to allow ILP components to be able to communicate with other ILP components over HTTP.  An example of such communication might be to create a `Transfer` on a Ledger using an HTTP `POST` method at a specific URL, like `https://ledger1.example.com/transfers`.

While fully-qualified URLs are generally used in a RESTful API to both identify and dereference a resource, some APIs utilize a combination of URL and relative URI to identify an account on a certain ledger.

For example, an ILP-enabled Ledger advertising endpoints conforming to the Common Ledger API (see above) might advertise a Ledger Id of `https://ledger1.example.com` and an account URI of `/accounts/alice`.  

In these instances, relative URIs are preferred over merely using strings to provide an account aliasing or internal sub-accounting feature where a payment might be sent to `/aliases/ceb8a630-2d9d-4ce2-ad81-72a862659ae8` instead of the real account at `/accounts/1234567890`.  (see [here](https://github.com/interledger/rfcs/pull/125#discussion_r90209207) for more discussion).

Per @justmoon: 

> Note that different types of ledgers will have different ways to refer to accounts.  Ripple, for instance, refers to accounts with a URI like `ripple:rG1QQv2nh2gr7RCZ1P8YYcBUKCCN633jCn`. For Bitcoin, it is: `bitcoin:12A1MyfXbW6RhdRAZEqofac5jCQQjwEPBu`. In other words these identifiers are not standardized by ILP and are totally up to the specific ledger protocol.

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
This section outlines potential mechanisms to map from one ILP Identifier to another (this section is _not_ meant to be normative).

## ILP Address -> 'acct' URI
To transform an ILP Address to an acct URI, we can map the ILP Address's `Ledger Account Id` to the acct URI's `User Id`; and we can map the ILP Address's `Ledger Prefix` to the acct URI's `Service Provider Id`.  For example:

* `ilp:us.fed.bank1.alice` --> `acct:alice@bank1.fed.us`
* `ilp:us.fed.bank2.alice` --> `acct:alice@bank2.fed.us`
* `ilp:example.com.carol`  --> `acct:carol@example.com`

Note that this mapping can be easily reversed to map from an acct URI to an ILP address.  Additionally, if this type of mapping is to become commonly used, it would probably be worth standardizing it formally.

## 'acct' URI -> Http URL
This can be accomplished using [WebFinger](https://webfinger.net/) via [RFC-7033](https://tools.ietf.org/html/rfc7033).

## ILP Address -> Http URL
This is not formally specified, but one way to do this would be to formalize the mapping from `ILP Address` to `acct URI`, and then use WebFinger to determine the Http URL of the specified ILP Address.

## Http URL -> ILP Address
This could be accomplished by dereferencing the URL in a particular fashion, and inspecting some meta-data returned by the response.

# FAQ

1. **What is the canonical identifier of an ILP Ledger Account?**  
This is likely the Interledger Address, though this is technically unspecified (?). There is a case to be made that so long as one identifier is formally mappable to another identifier, then _any_ identifier type could be legally canonical.  

  However, there is an equally valid argument that the community should pick a canonical identifier to ease adoption and reduce confusion.

1. **For purposes of ILP, which identifier should be used in non-ILP systems (e.g., in an email or SMS message)?**  
Assuming the Interledger community has defined proper mechanisms for mapping ILP identifiers, then non-core-ILP systems _SHOULD_ use a user-friendly identifier type when referring to ILP-enabled ledger accounts.  It is expected that these types of systems will skew towards using an identifier type most preferred by end-users, which will probably be an email address or phone number, perhaps.

1. **Which identifier should be used in ILP systems (e.g., a Wallet, Ledger, or Connector)?**  
ILP components like Wallets, Ledgers, and Connectors should use the `ILP Address` internally _and_ externally, and rely upon consuming clients to perform any mapping to other identifier types like URL or URI (including 'acct' URIs) on an as-needed basis.  

  [Is this accurate?  Perhaps ILP implementations should also be free to utilize whichever identifier type they prefer, especially if mapping is trivial?]

1. **What benefits does the `Interledger Address` format provide over regular `acct` identifiers defined in [RFC-7565](https://tools.ietf.org/html/rfc7565)?**  

  On its face, there might seem to be strong evidence leading the community to abandon the `ilp:` schemed ILP Address, and simply use `acct:` URIs in their place.  As evidence, this document has shown plausible mechanisms to easily translate from an `ilp:` identifier into an `acct:` identifier (implying their equivalence).  In addition, `acct:` identifiers do not rely on the DNS system, so it would likewise be possible for ILP components to use `acct:` identifiers without creating a strong connection to the DNS.  And finally, the `acct:` identifier is already formally specified via an RFC, so using it would potentially be less work for the community.

   With all of that said, however, the primary reason (there may be others?) to use ILP Addresses over RFC-7565 identifiers is the `ilp:` scheme, which allows both humans and machines to easily glean the context of the identifier, whereas using a scheme of `acct:` could potentially make the context ambiguous without involving a WebFinger transaction.  

  (Counter-point 1 to this argument is that the identifier should not provide context on its own, but should leave that to its actual contextual usage, e.g., a URI in an ILP Ledger.  However, if context disambiguation is indeed a goal of an ILP identifier, then Counter-point 2 is that it might be possible to define a scheme extension of RFC-7565 to create an ILP Address like this: `ilp:david@usd.example-ledger`.  This identifier would essentially be a fully-compliant RFC-7565 identifier, except limited to ILP usage via the `ilp:` scheme indicator).  

  That said, the above idea misses the underlying purpose of the ILP Address, which is to allow ILP components to reduce the size of their routing tables.  Thus, it makes more sense for the canonical id of a ledger account to be something like an ILP Address, allowing the user-facing identifier (e.g., `bob@example.com`) to be mapped to it.  This is a key point: that ILP must allow a user's _common identifier_ to be mapped to a _canonical_ address so that the identifier shown to a user can serve a different purpose than the identifier used to route payments.  

  **Outstanding questions**: Is the `ilp:` scheme actually important for the identifier case?  Also, to the last point above, could an `acct` URI be used to satisfy both routeability and human-centric usage?

1. **Does all of this mean end-users will _probably_ be initiating ILP payments to email addresses, but underlying ILP routing will occur using `ILP Addresses`?**  
Probably, but not necessarily.  It's possible that end-users will decide to prefer the ILP Address format in day-to-day usages.  Additionally, it's possible that routing might occur using user-supplied email addresses(?).

1. **If end-users utilize email addresses to send and receive payments, how would somebody receive money in different accounts using the same identifier?**  

  The community has several ideas for how a user might have multiple accounts on a single ledger, but it's unclear how these ideas would allow end-users to specify these accounts to the outside world without forcing end-users to specify and use their `ILP Address` for each account in their day-to-day usage of ILP (or force end-users to use multiple email addresses).  In other words, there is currently a one-to-one mapping between email address and ILP Address.  

  However, it will likely be important to allow end-users to be able to specify multiple accounts for a single ILP payment address (e.g., Bob might want to use a single email address to allow ILP payments in multiple ledgers).  

  As an example, Bob might tell a friend to send him USD $10 to his bank account in the U.S., and then separately instruct another friend to send him EUR $5 to his bank in Switzerland.  It would be nice if Bob didn't have to remember a different ILP address for every account he desired to use via ILP.  One way to make life easier for Bob is for him to augment his email address (which from an ILP vantage point is actually an `acct` URI) to specify additional asset information.  For example, Bob might use `usd+bob@example.com` and `eur+bob@example.com`, each of which would be able to route to an actual Ledger using, in this case, Webfinger.

1. **How will versioning work for ILP Address identifiers?**  
  This is unknown.

1. **Is there an RFC for `ilp` identifiers (similar to what [rfc7565](https://tools.ietf.org/html/rfc7565) defines for acct URIs)?**  
  Not yet, but this is something the community should consider writing if it makes sense.