# effycient-legal

Static legal and compliance pages for apps published by **Effycient**, served via GitHub Pages.

These pages exist because app stores require compliance URLs (account deletion, privacy policy)
that are readable by an automated crawler. Client apps built on Bubble render entirely client-side,
so their pages return a `200` with no readable content — Google Play flags those as unverifiable.
Everything here is plain, self-contained HTML with no JavaScript, so the required text is present
in the raw response.

## Pages

| App | Page | URL |
| --- | --- | --- |
| Cornerstone Bids | Account deletion | [`/cornerstone-bids/delete-account.html`](cornerstone-bids/delete-account.html) |
| Original Evidence | Privacy policy | [`/original-evidence/privacy-policy.html`](original-evidence/privacy-policy.html) |
| Original Evidence | Account deletion | [`/original-evidence/delete-account.html`](original-evidence/delete-account.html) |
| Original Evidence | Support | [`/original-evidence/support.html`](original-evidence/support.html) |

## Adding an app

Create a folder named after the client id used in `agency-webview-builder/configs/`, and add the
page inside it. Then link it from the table above and from `index.html`.

## Verifying a page before submitting it

The point of these pages is that a crawler can read them. Confirm that before pasting a URL into a
store console:

```sh
curl -sSL "https://markomilic.github.io/effycient-legal/cornerstone-bids/delete-account.html" \
  | grep -ci "delete"
```

A healthy result is a non-zero count from the served HTML itself. If the count is zero, the page is
being rendered client-side and the store will reject it.
