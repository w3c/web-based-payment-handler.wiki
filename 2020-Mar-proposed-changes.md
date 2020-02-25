# 2020 March Proposed Changes

Status: work-in-progress

Below is a list of change proposals to discuss at the Web Payments Working Group's [March 2020 face-to-face meeting](https://github.com/w3c/webpayments/wiki/FTF-Mar2020).

__TODO:__
- Add a short summary for each proposal
- Discuss the summaries over a meeting
- Write more detailed explainers and link from this doc. Note: More than one topic below might be covered by the same explainer.

## User awareness and consent

### Explicit installation / consent flow for payment handlers

The [Payment Handler API](https://w3c.github.io/payment-handler/) defines Web-based payment handlers through an extension to the service worker registration interface. It is a property of service workers that they can be installed without explicit user action. For privacy and security reasons, however, we do not want the full set of payment handler capabilities to be in operation prior to some form of explicit user consent. There may be multiple opportunities to secure user consent and at various times (e.g., installation, first use). Prior to securing user consent, browsers should not, for example:

* Propagate events such as hasEnrolledInstrument
* Enable ordinary "skip-the-sheet" functionality. Note: It may be possible to skip the sheet but insert a user consent step.

Browsers should also require explicit user consent for native payment handlers.

TODO:

* Determine whether we also want to talk here about explicit consent to allow the payment handler to remember the user for transactions on other sites (e.g., implemented as [Storage Access API](https://webkit.org/blog/8124/introducing-storage-access-api/)).

### Mandatory user interaction with payment handler window

Several implementation capabilities enable streamlined flows by eliminating user interaction, including:

* Skip-the-sheet, where the browser launches a payment handler automatically.
* Preferred payment handler behavior. Although this capability does not yet exist, we have discussed user configuration of a preferred payment handler that would enable the browser to launch it automatically when it can be used for a transaction.
* Payment handlers can, but are not required, to open windows for user interaction.

However, users should at some point consent to these features (especially when used together). For example, if a payment handler is launched with "skip-the-sheet," the browser should ensure (at least on first usage) that the user has an opportunity to manually confirm a transaction, especially if the payment handler itself does not offer this to the user.

TODO in the explainer:

* There may be multiple opportunities to request consent (e.g., on installation or first usage).

### UX indication for explicit cross-origin context switch

In the Chrome implementation of Payment Handler API, the browser displays the origin of the payment handler distributor in secure chrome at the top of a modal window. However, to reduce the risk of confusion, this proposal is for additional browser notification that user is being asked to complete a payment. This might take multiple forms, such as:

* Displaying a notice to the user before opening the payment handler window.
* Displaying a notice prior to completing a transaction with the payment handler.

However, we do not wish to create a cumbersome user experience, and so the UX should allow the user to reduce the frequency of notifications, such as:

* An option not to see the notification on a given origin for this payment handler.
* An option not to see the notification on any origin for this payment handler.

Ideally the browser would show similar UX for other cross-origin interaction such as single sign-on, share, or credentials exchange.

### canMakePayment and hasEnrolledInstrument

When using Payment Request API, merchants want some assurances about the nature of the user’s payment journey. The decision to use Payment Request for a given payment method might depend on answers to these questions:

* Does the user have access to a payment handler at all?
* Does the user have a payment handler that is immediately ready for payment?

A “yes” answer to the second question is useful when the merchant wants the greatest assurance of minimal friction for the user to complete the payment.

However, in some cases, the merchant might prefer a particular payment method and accept more friction —the user might have to sign up for an account or adding an instrument to the payment handler before completing payment. A “yes” to the first question is useful for this case.

Payment Request includes two methods corresponding to the two questions: canMakePayment and hasEnrolledInstrument. 

TODO in explainer:

* Describe events in terms of lifecycle / state machine model
* Describe expected behavior in incognito mode.

Notes:
* When done, update [blog post on canMakePayment and hasEnrolledInstrument](https://www.w3.org/blog/wpwg/2020/01/17/working-with-canmakepayment-and-hasenrolledinstrument/)

## Storage

### Payment handler browser context 3p by default

By design, payment handlers enable users to share stored information from one (payment handler) origin with others (merchants or their PSPs). However, most browsers are moving in the direction of limiting cross-origin sharing of stored information (whether cookies, indexDB, or other storage mechanisms). See, for example, [WebKit ITS 2.1](https://webkit.org/blog/8613/intelligent-tracking-prevention-2-1/).

In Chrome's current implementation of Payment Handler API, when a payment handler opens a new browsing context (modal window) it has first-party storage access. After discussion with browser makers (see [issue 351](https://github.com/w3c/payment-handler/issues/351)), the [emerging consensus](https://github.com/w3c/payment-handler/issues/351#issuecomment-566642121) is for payment handlers to have third-party storage access by default. However, the payment handler may request user consent to open in a first-party context (e.g., via the Storage Access API).

### Read-only storage access before show()

Context: [Payment Handler 2.0?][ph2], [Payment Handler Privacy Threat Model][privacy-threat-model]

## Flows

### Skip-the-sheet and Just-in-Time flows demystified

Clarify current behavior and describe upcoming changes

IJ: Propose the Chrome team writes this up since about Chrome behavior.

Note:

* See [August 2018 description](https://www.w3.org/blog/wpwg/2018/08/20/further-streamlining-the-payment-request-user-experience/)

### Include WebAuthn invocation in flow

Context: [Payment Handler 2.0?][ph2]

Ian: Adrian needs to say more about what would change in payment handlers (as opposed to new functionality in Web Authentication to support use cases like iframes from other origins). 

### PH 2.0 e2e flow

An overview of how all of the above would stitch together

## Architectural concerns

Context: 

* [Mozilla standards position](https://github.com/mozilla/standards-positions/issues/23)
* [W3C TAG review](https://github.com/w3ctag/design-reviews/issues/231)

[ph2]: https://docs.google.com/document/d/11N2uAUOU3qOaPkv2HQSjSwiZ31rU0ODllzWu1BBYjts/edit#heading=h.6lhq5o195x8b
[privacy-threat-model]: https://docs.google.com/document/d/1r02iJ01_yyXuB3YhBIuhgGiwOrQHJFUMyP2UsCJQYOM/edit?ts=5e304f6d#