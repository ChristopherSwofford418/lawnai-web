# Privacy Policy

Updated September 17, 2026

This notice describes LawnSignal, also previously branded LawnAI, from ClearPass Technologies, LLC. It explains the information used to provide account access, AI-assisted lawn assessments and Apple-managed subscriptions. References to optional analytics and the LawnSignal-specific deletion flow describe the rebuilt app; controls in older releases may differ.

## Account and saved assessment information

When you create an account, Supabase Auth processes your email address and password and provides the identifiers and session credentials needed to sign in. LawnSignal does not include your password in analytics. The service stores assessment history, including the identified problem, likely cause, treatment suggestions, prevention notes and timestamps, under your authenticated account. We use this information to provide and recover your saved history, not to advertise to you.

## Lawn photos and AI consent

Before an assessment, the rebuilt app identifies **Supabase and OpenAI** as the services that process your selected photo and asks for your consent. You may cancel instead. You can still browse the free care checklist without sending a photo.

The app requests camera or photo-library access only when you choose the corresponding action. A selected image is resized and sent over HTTPS through the authenticated Supabase function to OpenAI for analysis. Avoid including people, addresses, documents or other private details in a lawn photo. The current diagnosis endpoint does not deliberately create a permanent server photo archive, and the history table stores assessment text rather than the submitted image. Original photos and temporary image files may remain on your device under its own storage controls. Service providers may retain operational or abuse-monitoring records under their own policies; we do not promise immediate deletion from every provider system.

## Apple subscriptions

Apple processes purchases, renewals, trials and payment information. The app sends signed transaction information to the LawnSignal receipt-verification service, which stores account-linked transaction identifiers, product, environment, status, expiration and verification times to determine access and prevent misuse. We do not store your payment-card details. The offer, localized price, billing period and any eligible introductory trial are displayed by Apple before purchase. Current new membership offers in the rebuilt iOS app are weekly; existing Apple subscriptions remain governed by their purchase terms.

## Optional Firebase and Mixpanel analytics

In the rebuilt app, optional usage analytics are **off by default**. You can enable or disable them in Settings. With permission, an existing LawnSignal server relay sends a limited set of feature events to Google Analytics for Firebase and Mixpanel using a pseudonymous installation identifier and session identifier. Events describe categories such as screen name, purchase result, or error category, along with limited app/device context. The client does not place email addresses, passwords, lawn photos, assessment text or purchase tokens in these events.

Disabling analytics stops new optional client events and clears the local analytics identifiers. It does not retroactively remove provider records already received. Contact us about applicable access or deletion requests. Essential authentication, receipt verification and service-security requests continue independently of this optional setting. We do not use this feature for cross-app advertising tracking.

## Local storage and security

The app stores session state, preferences, consent choices and the free care checklist on your device. Supabase stores the account-linked cloud data described above. Network services also necessarily receive technical request information, such as IP address and device/network headers, for delivery, reliability and security. We use HTTPS and authenticated, account-scoped access controls, but no service can guarantee absolute security. Retention depends on account use, legitimate security needs, provider backups and applicable obligations rather than a single guaranteed deletion deadline.

## Deleting LawnSignal data and shared accounts

In the rebuilt app, open **Settings → Delete LawnSignal Account** and confirm the permanent deletion. The LawnSignal-specific endpoint authenticates you and removes your LawnSignal diagnosis history and entitlement records. It confirms completion before the app clears local account data and signs you out.

Supabase authentication may also support other ClearPass apps. The deletion service checks for associated records outside LawnSignal and retained storage objects. If it finds shared references, it preserves the shared sign-in identity and other apps' data while removing LawnSignal's own records; the app explicitly reports that result. If the identity is unshared and the checks confirm it is safe, the identity is removed in the same database transaction. If a safety check fails, the app reports failure rather than claiming deletion. Contact support for requests affecting a shared identity or provider-retained records.

**Deleting app data does not cancel an Apple subscription.** Manage or cancel it separately in [Apple subscription settings](https://apps.apple.com/account/subscriptions). Apple may retain transaction and payment records under its own terms.

## Service providers and your choices

Our relevant providers are [Supabase](https://supabase.com/privacy) for authentication, data and server functions; [OpenAI](https://openai.com/policies/privacy-policy/) for photo analysis; [Apple](https://www.apple.com/legal/privacy/) for distribution and purchases; and, when you opt in, [Google/Firebase](https://policies.google.com/privacy) and [Mixpanel](https://mixpanel.com/legal/privacy-policy/) for usage analytics. Provider processing may occur outside your location. We do not sell your personal information or use lawn photos for advertising.

You can decline AI processing, leave optional analytics disabled, manage device permissions, request correction or a copy of identifiable account data, and use the account-deletion flow. Contact the support address below if a control is unavailable or your request concerns an older app version.

## Children and changes

LawnSignal is not intended for children under 13. We do not knowingly collect their information. Contact us if you believe a child has supplied personal information. We may update this notice as the app changes and will identify updates by the date above.

## Contact

Privacy and support requests: [support@lawnai.io](mailto:support@lawnai.io). Please identify LawnSignal in your request and do not email your password, Apple payment credentials or authentication tokens.
