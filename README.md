# JetSync Legal

Static GitHub Pages site containing the public legal documents for the JetSync iOS app.

- Operator: Nataliia Litvinova
- Contact: islapixelstudio@gmail.com
- Minimum age: 18+
- Planned subscriptions: monthly and annual, processed through Apple
- Effective date: July 23, 2026

## Pages

After GitHub Pages is enabled for the repository root on the `main` branch, the expected URLs are:

- Legal home: `https://islapixelstudio.github.io/jetsync-legal/`
- Privacy Policy: `https://islapixelstudio.github.io/jetsync-legal/privacy/`
- Terms of Use: `https://islapixelstudio.github.io/jetsync-legal/terms/`

## Publish

1. Copy the repository contents to `islapixelstudio/jetsync-legal`.
2. Commit and push to `main`.
3. In GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**.
4. Select `main` and `/ (root)`.
5. Confirm all three links above load over HTTPS.
6. Add the Privacy Policy URL to App Store Connect.
7. Add functional Privacy Policy and Terms links to the JetSync subscription screen and Settings screen.

## JetSync app links

Use these values in `JetSync/App/AppLinks.swift` after GitHub Pages is live:

```swift
static let privacyPolicyURL = URL(string: "https://islapixelstudio.github.io/jetsync-legal/privacy/")
static let termsOfUseURL = URL(string: "https://islapixelstudio.github.io/jetsync-legal/terms/")
static let supportEmailAddress: String? = "islapixelstudio@gmail.com"
```

## Mandatory launch review

The legal pages are tailored to the supplied JetSync source and launch details, but the following items must be checked against the exact App Store build:

1. **Firebase dependencies:** the supplied Xcode project links Firebase Analytics, Crashlytics, Auth, Firestore, and Remote Config even though JetSync documentation says only Firebase Core and App Check are intended. Remove unused products before release, or revise the Privacy Policy and App Store privacy disclosures to describe their actual collection.
2. **Subscriptions:** the supplied source imports StoreKit but its documentation says a purchase layer is not yet implemented. Confirm the released build provides monthly and annual subscriptions, entitlement restoration, cancellation access, and functional Privacy/Terms links.
3. **Flight provider and log retention:** confirm the production flight-data provider and the retention settings for Cloud Functions and provider logs. The policy currently describes the provider by function rather than by company name.
4. **Age restriction:** the Terms require users to be 18+, while the supplied model still accepts an age value from 13. Align the shipped UI, age gate, App Store age rating, and product behavior with the 18+ decision.
5. **Jurisdiction:** the Terms intentionally use jurisdiction-neutral governing-law language because no operator country or region was provided. Replace it with reviewed local wording after the operator jurisdiction is chosen.
6. **Legal review:** have a qualified lawyer review the final documents for the countries where JetSync will be offered, especially the medical/wellness disclaimer, subscriptions, privacy rights, liability limits, and governing law.

## Files

- `index.html` — legal landing page
- `privacy/index.html` — Privacy Policy
- `terms/index.html` — Terms of Use
- `assets/styles.css` — shared responsive styles
- `.nojekyll` — serves the static files directly on GitHub Pages
