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

## 2. Map the entry points

List what can be reached from outside before reading any implementation. Look for:

| Entry point | Where to look | Who can reach it |
| --- | --- | --- |
| JSON-RPC and other webservices | `<webservice>` in `moduledefinition.xml` | **Everyone**, unless it has `requirewhaccount` or an `<accesscheck>` with a check in it. An empty `<accesscheck />` doesn't protect a webservice. With a `prefix` such as `RPC_`, all public functions with that prefix are available |
| Typed RPC services | `rpcServices` in `moduledefinition.yml` | Everyone, unless `filter` or the function itself checks access |
| OpenAPI services | `openApiServices` and the security handlers in the specification | See each operation; look for operations without security |
| MCP tools | `mcpTools`, `mcpServers` in `moduledefinition.yml` | Users of the server's schema. They run with the identity of that user |
| Form functions | `RPC_*` members of form objects (`EXTEND FormBase`) | Everyone who can open the form. `RPC_*` functions can be called directly, in any order and with any value |
| Widget and page functions | `WCS_*` functions, page `onRenderContent` and `GetPageBody` | Visitors of the page |
| Scripts in the web root | `*.shtml` in `web/`, `webdesigns/` and in web rules | Everyone, unless a web rule restricts it. Look in particular for debug and test pages |
| Backend applications | `<application>` in `moduledefinition.xml` | An empty `<accesscheck />` allows every user with a login. With `allowuntrustedparams="true"` the parameters come from a URL that someone else may have made |
| Other protocols and callbacks | webhooks, payment callbacks, login customizers, LDAP and mail hooks | Often everyone |

Also list what a module *doesn't* reach: a finding in code without a caller is worth a line, not an alarm.

## 3. Trace the input

For every entry point, follow the parameters to where they're used. Go through the checks in
[references/checks.md](references/checks.md): it lists the patterns to search for in HareScript, Witty and TypeScript, and
the building block that solves each problem.

Don't rely on searches alone. The most serious problems are usually logic: a function that receives a hash and never
checks it, or that trusts an ID, e-mail address or option sent by the browser. Those only show up when you read the
function.

Ask these questions for every function that can be reached:

1. Who may call this, and where is that checked? A check on the page doesn't protect the function it calls.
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
- Say what you couldn't determine from the code, eg. whether a registry key is set in production.

**Never copy a secret into the report**, a commit message, an issue or the chat. Give the file and line.

## 5. Report

Per finding: an ID (`<module abbreviation>-<number>`), severity, one line summary, location, scenario and a suggested
fix. Mention how it was verified (by reading the code, or tested on a development server).

| Severity | Use for |
| --- | --- |
| high | Someone without an account, or any user, can take over an account, run script in another user's session, or read or change personal data |
| medium | The same, but only with an extra condition (access to the source code, a known GUID, a user who clicks a link), or abuse that costs money |
| low | Limited impact, defense in depth, or only for users who are trusted already |
| info | No problem now, but easy to get wrong later |

End the report with:

- The findings of high severity together, and the patterns that occur in several modules.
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
