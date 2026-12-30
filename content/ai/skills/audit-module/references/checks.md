# Checks and solutions

The search commands are a starting point. Run them in the module's folder. Every hit still has to be traced to an entry
point.

## Access

- **Service without a check**: a `<webservice>` without `<accesscheck>` or with an empty one, or an `rpcServices` entry without `filter`. This is
  right for public data only. Read every function it offers.
- **Records of other people (IDOR)**: a function that takes an ID, GUID, hash or e-mail address and returns or changes that
  record. Check that it verifies that the record belongs to the current user. An e-mail address or GUID isn't proof of
  identity: GUIDs often end up in pages, links and API results.
- **Unused parameter**: a `hash`, `token` or `code` parameter that is never compared. Search where it's created and where
  it's checked.
- **Options from the browser**: a record from the client that is passed on to an API. The client can add options, such as
  a date, a location or a debug flag. Accept separate values, or let the page pass its options as an encrypted token.
- **Page protected, function not**: an export, search or image function that takes the URL or ID of a page returns that
  page's data without applying the web rules of that page. Pass a token that the page created.
- **Roles derived from a name**: a check such as `login LIKE "m*"` also matches other accounts. Check the complete format,
  or preferably a right or attribute.
- **Tokens that never expire** or that every user can get. Store a date in the token, and check the right both when
  creating it and when using it.
- **Development shortcuts**: tests on a URL parameter, a debug tag or an IP address that also work in production. Test
  `GetDTAPStage()`, or `dtapStage` from `@webhare/env`, or remove them.

```bash
git grep -nE '<webservice|rpcServices|<accesscheck */>|allowuntrustedparams' -- '*moduledefinition*'
git grep -nE 'FUNCTION (RPC|WCS)_|MACRO (RPC|WCS)_'
git grep -niE 'GetWebVariable\("(debug|test|intranet|preview|login|password)'
```

## Script in pages (XSS)

- Witty: `[field:none]` prints without encoding. Trace the value back to its source: HTML made by the platform from a
  rich text field is fine, HTML that was built from strings needs a closer look.
- Litty: `rawLitty(...)`. Build HTML with `litty` templates instead: they encode their values.
- HareScript that builds HTML: use `EncodeHTML` for text, `EncodeValue` for attributes and `EncodeURL` for a value in a URL.
  Encode each part before it's combined. Take care with `Substitute` on text that is encoded already.
- Browser: `innerHTML`, `insertAdjacentHTML`, `outerHTML`, `eval`, and `location.href = <value from the URL or an RPC>`.
- Links entered by users: only accept `http:` and `https:`, as `javascript:` links also work in an `href`. Use
  `validationchecks="http-url"` in forms.

```bash
git grep -nE ':none\]' -- '*.witty'
git grep -nE 'rawLitty|innerHTML|insertAdjacentHTML|outerHTML' -- '*.ts' '*.tsx' '*.es'
git grep -nE '`[^`]*<[a-z]+[^`]*\$\{' -- '*.whlib' '*.ts' '*.tsx'
```

## Redirects and requests

- A `goto`, `returnto`, `back` or `url` parameter that is used to redirect: only accept addresses with the same origin. In
  the browser, compare `new URL(value, location.href).origin` with `location.origin`, and check for `http:` or `https:`.
- A server-side request to an address the visitor chooses can reach internal servers. Only allow known hosts.
- An address from the visitor in an e-mail makes a real e-mail lead to a false site.

## Secrets and tokens

- Search for keys, passwords and salts in the source, the README, scripts and tests. Move them to the registry
  ([webhare-registry](../../webhare-registry/SKILL.md)). Refuse access if the key is empty: an empty key must never match.
- Data that only this server has to read back: `EncryptForThisServer` and `DecryptForThisServer`
  (`mod::system/lib/services.whlib`), or `encryptForThisServer` and `decryptForThisServer` from `@webhare/services`. Use a
  unique scope for every purpose. Pass `fallback` or `nullIfInvalid` to handle invalid tokens.
- `EncryptAndSignData` with a key in the source, and `MD5` or `SHA-1` of a value with a fixed text, can be made by everyone
  with the source code. Use the functions above, or an HMAC (`GetHashForString(text, "HMAC:SHA-256", key)`) if another
  system has to verify it.
- A link that may be used once: include something that changes when it's used, such as a hash of the current password
  settings.
- Store API tokens that callers send as a hash, and show them once. Random tokens don't need a slow password hash.
- Passwords and tokens in a URL end up in logs and the browser history. Accept them in a POST body or header.
- Logging: look for cookies, complete requests, tokens and personal data, also in `LogDebug` and `console` calls and in
  errors about invalid tokens.
- Webhooks: check a signature or shared secret, and compare the complete body that was signed.

```bash
git grep -niE '(password|passwd|secret|api_?key|crypt_?key|token|salt)[a-z_]* *:?= *["'"'"'`][^"'"'"'`]{8,}'
git grep -nE 'EncryptAndSignData|DecryptSignedData|GetMD5Hash|GetSHA1Hash|Encrypt\("bf'
git grep -niE '(LogDebug|console\.[a-z]+|LogError|logDebug|logError)\(.*(cookie|token|password|header)'
```

These commands print the values they find. Don't copy them.

## Limits

- Functions that send an e-mail or SMS, check a code or password, or start expensive work need a limit. Use
  `CheckRateLimit` (per account or address) and `CheckIPRateLimit` from `mod::system/lib/services.whlib`. They count per
  minute unless you set `timeperiod`.
- **Codes and passwords that can be guessed** need an exact count. `CheckRateLimit` keeps its count in a cache, so it's meant
  for reducing traffic, not for counting guesses. Count the attempts in a database table, in work with a `mutex`, and count an
  attempt *before* checking the code. Test it with requests in parallel.
- Don't assume that the login of a site limits the number of attempts. Check it.
- Consider who else is affected: a limit per account allows someone to block that account, and a limit per IP address
  affects everyone in the same office. Mail clients log in often, so only count failed logins there.
- `exemptdev` disables a limit on development servers. Say that the limit wasn't tested if you rely on it.

## Personal data

- Answers that tell whether an account, e-mail address or registration exists.
- Exports and feeds that return more fields than the page shows.
- Caches: the key must contain everything that the result depends on, eg. the user's role, but no unchecked value from the
  visitor such as the content of a cookie. Look at `GetAdhocCached` and `LocalCache`.
- `LIKE` filters with input from a visitor: `*` and `?` are wildcards.
- Changes of the e-mail address, phone number or forwarding address of an account can be used to take it over. Ask for the
  password, or notify the old address.
- A date such as "only published items" must be decided by the server.

## Dependencies

- `npm audit fix` updates within the allowed ranges. For other packages, read the changelog before a major update.
- If there's no fixed version of an indirect dependency, consider `overrides` in `package.json`, and test the code that uses
  it.
