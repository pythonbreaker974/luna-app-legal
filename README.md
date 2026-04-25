# Luna App — Legal Documents

Privacy Policy and Terms of Service for the [Luna](https://github.com/pythonbreaker974) kids' English-learning iOS app.

## Live URLs

After GitHub Pages is enabled, these documents are publicly served at:

- Privacy Policy: <https://pythonbreaker974.github.io/luna-app-legal/privacy_policy>
- Terms of Service: <https://pythonbreaker974.github.io/luna-app-legal/terms_of_service>

These URLs are what gets entered in App Store Connect under:

- App Information → Privacy Policy URL
- (Optional) Marketing → Terms of Service Link

## Updating

Edit the `.md` files in the repo root, commit, and push. GitHub Pages
rebuilds within a minute. The in-app version (under
`assets/legal/` in the Luna Flutter project) should be kept in sync —
update the "Last updated" date at the top of each file when changes go out.

## In-app source of truth

The same Markdown files live inside the Luna app and render at runtime in
the Parent Zone → Privacy Policy / Terms of Service screens, so users can
read the policy without an internet connection. App Store reviewers see
both: the live URL on the listing, and the in-app rendered version.
