# Contributing

English | [中文](CONTRIBUTING.zh.md)

This document is short on purpose.

## Before you write code

- **Bug or feature request** — open an issue using a template.
- **Security issue** — never in a public issue. See [SECURITY.md](SECURITY.md).
- **A large change** — open an issue first, so we can agree on the shape before you spend
  a weekend on it.

## License of your contribution

Contributions are accepted under the license of the repository you are contributing to.
By opening a pull request you agree to license your contribution on those terms. That is
the inbound clause of the license itself (Apache-2.0 §5, where applicable). **We do not
require a CLA.**

## Sign-off

Every commit must carry a Developer Certificate of Origin sign-off:

```sh
git commit -s
```

This appends `Signed-off-by: Your Name <you@example.com>` from your configured
`user.name` / `user.email`. It certifies that you wrote the change, or have the right to
submit it — see <https://developercertificate.org>. If you forgot, `git commit --amend -s`
fixes the last one; for a branch, `git rebase --signoff HEAD~n` fixes several.

## Pull requests

- One purpose per pull request. Keep the diff readable.
- Say what changed and why; link the issue it closes.
- Add or update tests where the repository has them, and state what you ran.
- Do not include credentials, tokens, personal data or internal hostnames.
- Match the existing style. Do not reformat unrelated code in the same pull request.
- If the change is user-visible, update the documentation in the same pull request.

## Review

We review as time allows. A pull request that goes quiet is not a rejection — ping it.

## Trademarks and names

The code license does not grant rights to our names or logos. See [TRADEMARK.md](TRADEMARK.md)
before you name a fork or a product.
