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
  A query record that is passed on to `RunQuery` lets the caller choose the output columns and filters, and so read
  every attribute of the type, including password hashes and keys.
- **Names from the browser**: the name of a catalog, WRD schema, site, resource path, library or login provider that the
  function opens. The caller can pass another one than the page does. Take the name from the server's configuration or
  from an encrypted token, and check whether another function of the module already requires such a token for the same
  data: the one that doesn't makes it pointless.
- **File names from the caller**: a name or path from the request that is joined to a folder (`MergePath`, `join`) and
  then read, written or removed. Both resolve `../`, so the result can be outside the folder. This also goes for a part
  of the URL path that is decoded after the path was split: `%2F` has become a `/` by then. A caller with a valid key
  or login can do this too, so a check of the credential doesn't solve it. Accept a fixed set of characters only (eg.
  letters, digits and `-`), or resolve the path and check that it's still inside the folder. A hash of the name is
  safe as a file name.
- **Downloads that are installed**: a task that fetches a module, accounts, rights or settings and applies them. Check
  what proves who sent the answer: a connection that verifies the server's certificate, and for code preferably a
  signature that is verified with a public key in the module. A secret in the URL only tells the other side who asks.
  Only reading the tasks finds these.
- **Fields that aren't shown**: `RPC_*` functions of a form field can be called when the field is hidden or disabled.
  Hiding a field isn't an access check.
- **Page protected, function not**: an export, search or image function that takes the URL or ID of a page returns that
  page's data without applying the web rules of that page. Pass a token that the page created.
- **Roles derived from a name**: a check such as `login LIKE "m*"` also matches other accounts. Check the complete format,
  or preferably a right or attribute.
- **Tokens that never expire** or that every user can get. Store a date in the token, and check the right both when
  creating it and when using it.
- **Development shortcuts**: tests on a URL parameter, a debug tag or an IP address that also work in production. Test
  `GetDTAPStage()`, or `dtapStage` from `@webhare/env`, or remove them.
- **Only for development, but for everyone there**: a service that reads logs, republishes files or opens files in an
  editor and only tests the DTAP stage. Development servers can often be reached by others, and a page the developer
  visits can call a service on their own machine. Require a login or a signed token that expires too. Also look for test
  pages and test providers (eg. for payments) that have no stage check at all.
- **Anyone can write**: functions without a login that write to a log or create sessions, files or database rows need a
  limit on size and number.

```bash
git grep -nE '<webservice|rpcServices|openApiServices|mcpTools|<accesscheck */>|allowuntrustedparams' -- '*moduledefinition*'
git grep -nE '<webrule|router=|handlebyscript|redirecttoscript|redirecttodir' -- '*moduledefinition.xml'
git grep -nE 'x-webhare-authorization|^ *security:' -- '*.yml' '*.yaml'
git ls-files '*.shtml' '*.whsock'
git grep -nE 'FUNCTION (RPC|WCS)_|MACRO (RPC|WCS)_'
git grep -niE 'GetWebVariable\("(debug|test|intranet|preview|login|password)'
git grep -nE 'MergePath\(|[sS]toreDiskFile\(|GetDiskResource\(|DeleteDiskFile\('
```

## What a credential was issued for

A function that finds a valid login often stops there. Ask what the credential was issued for.

- **Access tokens have scopes**, and a token for one purpose (eg. exporting data) belongs to a user who may have far more
  rights. A webservice with `requirewhaccount` gives its functions the user, not the scopes. A function that checks
  `HasRight` only then does everything that user may do, for every token of that user. Check that functions that change
  or install something, or hand out another credential, also require a scope that fits.
- **`verifyWRDAPIUser`** (`@webhare/openapi-service`) verifies that the token is an API token of the site's WRD schema and
  returns its `scopes`. It doesn't require any. The authorization function of the API has to compare them, and to check
  the user's rights.
- **Tokens can be bound to a resource**, such as an MCP server. Check that an API refuses tokens for another resource,
  and that a verifier that is given no resource refuses tokens that have one.
- **App passwords have a purpose.** Check that the code that accepts one passes its own purpose, and that it doesn't
  accept an access token or the account password as an alternative: that skips the purpose, or the second factor.
- **One credential in exchange for another**: a function that returns a password, token, login link or reset link for
  the current user. The new one may live longer, do more, or skip the second factor. Require the right that using it
  needs, and don't store it in a form that can be read back.
- **Tokens that create tokens**: check that the new token can't have more scopes, a later expiry or another owner than
  the one used to create it.
- **Consent**: if the module is an OAuth client or uses the platform as a provider, check for which requests the user is
  asked for permission. A token without scopes still opens every API that doesn't ask for one.

```bash
git grep -nE 'verifyWRDAPIUser|verifyAccessToken|VerifyAPIAccessToken|TryOAuthLogin|TryAppPasswordLogin|TryAppLogin'
git grep -niE 'scopes?\b.*(includes|IN )|requireScopes'
git grep -nE 'CreateAppPassword|createFirstPartyToken|GenerateOAuthAccessToken|CreatePasswordResetLink'
```

## Ids and tokens as the only credential

A random or encrypted value can't be guessed, but that only says who *can't* use it. For every session id, link id,
`state`, upload or download token and encrypted link that gives access by itself, check:

- **Who gets to see it?** Whoever started the flow, the other party (an identity or payment provider), an external
  host it's passed to, and everything that stores URLs: access logs, the browser history, referrers.
- **Is it bound** to the browser (a cookie that is compared) or to the user that it was made for? If not, whoever starts
  a login or payment and lets someone else complete it can use the result. Check this for every flow that leaves the
  site and returns.
- **Can it be used twice**, and until when? Look for sessions that are never closed and for tokens without a date.
  Check the expiry test itself: compare the time in the token plus the period with the current time, as the reverse
  never expires.
- **Does it still work on another site or host** of the same server than the one it was made for?

## Requests from another site

- The browser sends cookies and cached Basic credentials along with requests that another site starts. Functions that
  rely on them and change something need a check of the `Origin` header or a token from the page.
- `GET` requests that change something: logout links, a `method` or `action` URL variable that overrides the HTTP
  method, debug settings. An image tag on another site is enough to call them.
- JSON-RPC webservices accept a `text/plain` body, which a form or script on another site can send without the browser
  asking the server first. Don't count on the content type to keep other sites out.
- Websockets are never checked by the browser: see the entry points.
- A comparison of origins has to include the scheme and port, not just the host name.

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
- Don't assume that the login of a site limits the number of attempts. Check it. Check every way to log in, not just
  the login form: Basic authentication, app passwords, password-protected links and previews, and accounts that are
  compared to a list instead of the user database.
- A check of the account's status (disabled, expired) has to come before the answer tells whether the password was right.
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
