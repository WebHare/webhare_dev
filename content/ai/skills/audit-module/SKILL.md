---
name: audit-module
description: Audit one or more WebHare modules for security problems - map everything that can be reached from outside (webservices, rpcServices, OpenAPI, .shtml, web rules, form RPCs, Tollium apps, MCP tools, mail and LDAP hooks), trace request input to where it's used, verify and rank the findings in a report, and optionally fix them one by one with a merge request each. Use when asked for a security scan, security audit, security review, vulnerability check or pentest-style code review of a WebHare module, to look for XSS, missing access checks, IDOR, hard-coded secrets, open redirects or missing rate limits, or to fix the findings of such an audit.
---

# Audit a module for security problems

Find what someone without the proper rights can do with a module, prove it from the code, and report it. **The audit is
read-only**: don't change code, don't send requests to a production server, and don't start fixing until the user asks
for it.

This is a review of a complete module. To review only the changes on a branch, use a regular code review.

## 1. Set the scope

1. Determine the modules to audit. Ask if it isn't clear from the request or the working directory.
1. Choose where to write the report and create it right away, eg. `SCAN.md` in the folder that contains the modules. Keep
   it out of the module's repository: it describes problems that aren't fixed yet.
1. Order the modules by risk: sites with a login and public services first, backend-only modules last.
1. Start the report with a progress table (module, status, findings) and a short note on how to resume. Update it after
   every module, so an interrupted audit can continue.
1. Record the commit (`git log -1 --format=%h`) and branch that you audited. Check whether that's the branch that is
   deployed: a checkout may be on a feature branch.
1. If the checkout isn't on the main branch, note where it branched off (`git merge-base HEAD origin/main`). Before you
   report, look at what changed on main since then in the files of your findings
   (`git log <base>..origin/main -- <paths>`): a problem may have been fixed already.

## 2. Map the entry points

List what can be reached from outside before reading any implementation. Look for:

| Entry point | Where to look | Who can reach it |
| --- | --- | --- |
| JSON-RPC and other webservices | `<webservice>` in `moduledefinition.xml` | **Everyone**, unless it has `requirewhaccount` or an `<accesscheck>` with a check in it. An empty `<accesscheck />` doesn't protect a webservice. With a `prefix` such as `RPC_`, all public functions with that prefix are available. `requirewhaccount` only establishes *who* calls: every account gets in, also with an access token that was issued for something else |
| Typed RPC services | `rpcServices` in `moduledefinition.yml` | Everyone, unless `filter` or the function itself checks access. Read what the filter really requires: one that only tests for a development server lets everyone in there |
| OpenAPI services | `openApiServices` and `x-webhare-authorization` in the specification (for the service, a path or an operation) | What the authorization function allows. That function is what's enforced, not the `security` key of the specification. One that only calls `verifyWRDAPIUser` accepts every API token of the schema, whatever its scopes |
| MCP tools | `mcpTools`, `mcpServers` in `moduledefinition.yml` | Every active account of the server's schema. Tools run with the identity of that user and each tool has to check that user's rights itself |
| Form functions | `RPC_*` members of form objects (`EXTEND FormBase`) and of form fields | Everyone who can open the form, or who has a form target from it: targets don't expire. `RPC_*` functions can be called directly, in any order and with any value, also on fields that are hidden or disabled |
| Widget and page functions | `WCS_*` functions, page `onRenderContent` and `GetPageBody` | Visitors of the page |
| Scripts in the web root | `*.shtml` in `web/`, `webdesigns/` and in web rules | Everyone, unless a web rule restricts it. Look in particular for debug and test pages. Scripts in `web/resources/` and in the `web/` folder of a webdesign are also served on other hosts of the server (under `/tollium_todd.res/` and `/.publisher/sd/`), so the login or web rules of one site don't protect them |
| Websockets | `*.whsock` in the same places | Everyone, from any website: the browser doesn't stop another site from connecting. The script has to check the login and the `Origin` header itself, and must not take the user's identity from a message |
| Routers | `<webrule>` with `router`, `handlebyscript`, `redirecttoscript` or `redirecttodir` in `moduledefinition.xml`, `webRules` in siteprofiles | Everyone, on every site for a path with `allroots:`. `root:` limits it to the backend site and `maxservertype` to eg. development servers. Read the handler for every sub path it accepts |
| Backend applications | `<application>` in `moduledefinition.xml` | An empty `<accesscheck />` allows every user with a login. With `allowuntrustedparams="true"` the parameters come from a URL that someone else may have made. The `target` and `message` that a screen receives come from the browser for every application, also without that attribute |
| Other protocols and callbacks | webhooks, payment callbacks, login customizers, LDAP and mail hooks | Often everyone |
| What the module fetches and applies | Tasks and scripts that download code, accounts, rights or settings and install them, eg. a module update or a list of administrators | Whoever controls the answer controls the server: the host it's fetched from, and everyone who can change the answer on the way if the module doesn't verify who sent it. See 'Downloads that are installed' in the checks |

Also list what a module *doesn't* reach: a finding in code without a caller is worth a line, not an alarm.

Find out how a login reaches these entry points before you read the functions, as the answer applies to all of them:
which credentials are accepted (login cookie, password, app password, access token in a header or in the URL), and what
is checked about them besides the user they belong to. See 'What a credential was issued for' in the checks.

## 3. Trace the input

For every entry point, follow the parameters to where they're used. Go through the checks in
[references/checks.md](references/checks.md): it lists the patterns to search for in HareScript, Witty and TypeScript, and
the building block that solves each problem.

Don't rely on searches alone. The most serious problems are usually logic: a function that receives a hash and never
checks it, or that trusts an ID, e-mail address or option sent by the browser. Those only show up when you read the
function.

Ask these questions for every function that can be reached:

1. Who may call this, and where is that checked? A check on the page doesn't protect the function it calls.
1. Does a failed check really stop the request? Follow what the caller of the check does with its result.
1. If the caller shows a token, app password, link or session id: what was it issued for, and is *that* checked? Who else
   can have it, and until when does it work?
1. Which values does the caller choose, and what happens if they choose another one?
1. What does the answer tell about other people, including the difference between two error messages?
1. What does a call cost (e-mail, SMS, payments, a slow query), and what limits the number of calls?
1. Is the result put in a page, URL, header, file name or log? With which encoding?

Run `npm audit --package-lock-only` in every folder with a `package-lock.json` too. For each serious result, check whether
the module uses the affected code before reporting it: most are in build tools or unused parts.

## 4. Verify each finding

Do this before a finding goes in the report:

- Read the complete path again, from the entry point to the effect. Quote file and line for both.
- Describe a concrete scenario: who does what, and what do they get? If you can't, it isn't a finding.
- Check that the platform doesn't prevent it already. Read the source of the function instead of assuming what it does.
  For example, Witty and Litty encode values by default, and form RPCs carry an encrypted target.
- Check that a "missing" check isn't done elsewhere: in a web rule, a parent object, `NEW()` or the login configuration.
- Check that it isn't fixed or being fixed already: on the main branch (see step 1) and in open merge or pull requests
  that change the same files. Mention those with the finding, and say what they leave open.
- Say what you couldn't determine from the code, eg. whether a registry key is set in production.
- Keep track of how sure you are. If you split a large audit over several agents, or read a path only once, read the
  complete path of every finding of medium or high severity a second time yourself, and mark the others as read once
  and to be reproduced before they're fixed.

**Never copy a secret into the report**, a commit message, an issue or the chat. Give the file and line.

## 5. Report

Per finding: an ID (`<module abbreviation>-<number>`), severity, one line summary, location, scenario and a suggested
fix. Mention how it was verified (read once, read twice, or tested on a development server).

| Severity | Use for |
| --- | --- |
| high | Someone without an account, or any user, can take over an account, run script in another user's session, or read or change personal data |
| medium | The same, but only with an extra condition (access to the source code, a known GUID, a user who clicks a link), or abuse that costs money |
| low | Limited impact, defense in depth, or only for users who are trusted already |
| info | No problem now, but easy to get wrong later |

End the report with:

- The findings of high severity together, and the patterns that occur in several modules. A pattern is worth more
  than its findings: it tells where to look next and which shared code to fix.
- What you checked and found to be fine. This prevents double work in the next audit.
- What you didn't review.

Tell the user about credentials in the source code separately: they have to be **replaced**, as they remain in the git
history after the fix. The same goes for tokens and passwords that ended up in logs.

## 6. Fix the findings, if asked

Don't put details of an unfixed problem in a place that more people can read than the source code. Track the findings in
a confidential issue, and describe the problem in a merge request without a ready-made attack.

1. Create the list of findings first, one line per finding, and add the merge request to each line as you go.
1. Use one branch and merge request per finding, each from an up-to-date main branch. Combine findings that change the
   same lines.
1. Read the code on the main branch again before fixing. It may differ from what was audited.
1. Reproduce the problem on a development server if possible, fix it, and test that the attack fails **and** that normal
   use still works. Include existing links, tokens and sessions: say it in the merge request if they stop working.
1. Fix the cause where it's shared. Search for the same pattern in the rest of the module and in similar modules.
1. In the merge request, list what must be done when deploying (a registry key, a right to assign, pages to republish),
   and what you couldn't test.
1. Don't make a design choice for the owner. If a fix changes how people work, eg. they have to log in or confirm their
   e-mail address, describe the options and leave the finding open.

Load the skill for the code you change, eg. [harescript-development](../harescript-development/SKILL.md),
[user-rights](../user-rights/SKILL.md), [web-rules](../web-rules/SKILL.md) or
[webhare-registry](../webhare-registry/SKILL.md), and test with [running-tests](../running-tests/SKILL.md) and
[test-users](../test-users/SKILL.md).

Remove test accounts and test data afterwards. Watch for side effects when testing on a development server: saving a
profile or registration may update an external system, and scripts that convert stored data can't be undone.

## 7. Improve this skill

An audit is also a test of these instructions. When it's done, compare what you found with what this skill and
[references/checks.md](references/checks.md) told you to look for, and propose an update to the user if:

- a finding came from an entry point that isn't in the table of step 2, or the table says something about who can reach
  it that turned out to be wrong;
- you found a kind of mistake that the checks don't describe, and that you'd expect in other modules too. One bug isn't
  a pattern: ask whether the next auditor would find it faster with a sentence here;
- a search command missed what it was meant to find, or a check sent you after something the platform prevents already.

Propose it with the report and change the skill only when the user agrees: the audit itself stays read-only. Then load
[maintaining-skills](../maintaining-skills/SKILL.md) and follow it. For this skill in particular:

1. **Describe the pattern, not the finding.** This skill is public and the problem usually isn't fixed yet. Leave out
   the module, file, function and customer, and anything else that points to where it was found. That goes for the commit
   message too: it explains why the skill changed, in the same general terms.
1. Write what to look for, why it's a problem and the building block that solves it, in the style of the existing
   checks: a bold name and a few sentences. Say who can use the problem if that isn't obvious.
1. Put it where an auditor will meet it: a new way in goes in the table of step 2, a question that applies to every
   function in the list of step 3, and everything else in the matching section of the checks. Add a section only if none
   fits, and merge with an existing check that is close instead of adding a second one.
1. Add a search command if a search can find candidates, and run it on the audited module to see that it finds the
   finding without hundreds of other lines. Say so in the check if only reading the code finds it.
1. State platform behaviour only if you verified it in the platform's source or by testing, and mention the WebHare
   version if it depends on it. Remove or correct a statement that the audit proved wrong or that a fix in the platform
   made obsolete.
1. Keep `SKILL.md` a procedure. Details and long lists belong in the checks.

