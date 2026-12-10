---
name: mcp-servers
description: "Add an MCP (Model Context Protocol) server and MCP tools to a WebHare module: declaring a server with mcpServers and the WRD schema of its users (wrdSchema, or primaryUserSchema for the backend users), adding tools with mcpTools and addToServers (also to other modules' servers and to WebHare's own platform:webhare backend server), tool name prefixes, implementing tools with MCPToolHandler from @webhare/mcp, adding server instructions with mcpInstructions, the /.wh/mcp/<module>/<server> endpoint and its OAuth metadata, enabling dynamic client registration with wh auth setup, migrating from addToSchemas, and testing the server with createMCPClient and an access token."
---

# WebHare MCP servers

Use this skill when a module should offer MCP tools that AI clients call over
HTTPS, authenticated as the users of a WRD schema.

Declared MCP servers (`mcpServers`, with tools using `addToServers`) were added
in WebHare 6.2.1. Before following this skill, check that the target WebHare's
`mod::platform/data/schemas/moduledefinition.schema.yml` has an `mcpServers`
section. Earlier 6.2 builds had no declared servers and used `addToSchemas`
instead: see [Migrating from addToSchemas](#migrating-from-addtoschemas). MCP
servers currently offer tools only: no resources or prompts.

## Concepts

- A module declares an **MCP server** with `mcpServers` in its
  `moduledefinition.yml`. Each server names the **WRD schema** whose users sign
  in to it.
- Any module adds **tools** to any module's server with `mcpTools`, and
  **instructions** for its clients with `mcpInstructions`. Both use
  `addToServers`, like modules contribute to each other's web designs.
- The server uses the Streamable HTTP transport (JSON responses to POSTed
  JSON-RPC messages) at `/.wh/mcp/<module>/<server>`, at the root of the host
  of the schema's identity provider, eg. `/.wh/mcp/mymodule/portal` for
  `mymodule:portal`. Being under `/.wh/` keeps it out of site access rules. The
  server checks its own Bearer tokens.
- **Authentication** is OAuth2. Access tokens are issued by the schema's
  identity provider, for this MCP server only (RFC 8707 resource indicators):
  a token for one server doesn't work on another server of the same schema.
  The server advertises that identity provider through RFC 9728 protected
  resource metadata at
  `/.well-known/oauth-protected-resource/.wh/mcp/<module>/<server>`.
- MCP clients get the server's name (`<module>:<server>`) as `serverInfo.name`
  and its `title`, if set, as `serverInfo.title`. The consent page shown when a
  user connects a client also names the server by its title.
- WebHare declares its own server, `platform:webhare`, for the users of the
  backend (the primary user management schema), at `/.wh/mcp/platform/webhare`
  on the backend. It has no tools of its own; modules can add theirs. To offer
  tools to backend users, add them to this server rather than declaring your
  own.

## 1. Make sure the schema has an identity provider

The MCP server only works if its WRD schema has an identity provider site.
Exactly one site must:

- have the `platform:identityprovider` webfeature, and
- have a wrdAuth configuration for that schema, with a login page, and be
  published with a webroot.

The OAuth2 issuer is that site's webroot (without the trailing slash). The MCP
server is only served on the issuer's host. On any other host,
`/.wh/mcp/<module>/<server>` returns 404 with a message naming the right URL.

See [siteprofiles](../siteprofiles/SKILL.md) for applying webfeatures and wrdAuth
settings. For `platform:webhare` this is already arranged: the backend is the
identity provider of the primary user management schema.

### Let the schema store OAuth2 clients

The identity provider stores registered clients as `wrdauthApplication`
entities. The schema must import the platform's definition of that type:

```xml
<schemadefinition xmlns="http://www.webhare.net/xmlns/wrd/schemadefinition" ...>
  <import definitionfile="mod::wrd/data/wrdschemas/idp.wrdschema.xml" />
  ...
</schemadefinition>
```

Apply it with `wh apply wrd`. `system:usermgmt` (the default primary user
management schema) already imports it, but a module's own schema usually
doesn't. Without it, every endpoint under
`/.wh/openid/<module>/<schema>/` (including `register`, `authorize` and
`token`) returns 404 with `{"error":"Provider not configured"}`. The
protected resource metadata and `wh auth describe` still look fine, so MCP
clients only fail when they try to register. See [wrd](../wrd/SKILL.md) for
schema definitions.

## 2. Declare the server

Skip this step if you only add tools to an existing server, such as
`platform:webhare` or another module's server.

Add the server to `mcpServers` in the module's `moduledefinition.yml`:

```yaml
mcpServers:
  portal:
    wrdSchema: customers
    title: Customer portal
```

- The key is the server's name: lowercase letters, digits and `_`. The server
  is referred to as `<module>:<name>` and offered at
  `/.wh/mcp/<module>/<name>`.
- `wrdSchema` is the WRD schema whose users sign in. Unqualified names
  (`customers`) refer to schemas of this module, `module:schema` to another
  module's.
- `primaryUserSchema: true` lets the users of the primary user management
  schema sign in instead: the users of the WebHare backend. Which schema that
  is is a setting of the installation, so the server follows it when it
  changes. Set either `wrdSchema` or `primaryUserSchema`, not both:
  `wh validate` reports a server with both or neither. You rarely need this: to
  offer tools to backend users, add them to `platform:webhare` instead.
  `primaryUserSchema` was added later in WebHare 6.2.1 than `mcpServers`
  itself: check that the `mcpServers` section of
  `mod::platform/data/schemas/moduledefinition.schema.yml` has a
  `primaryUserSchema` property before using it.
- `title` (optional) is the human readable name clients and the consent page
  show.
- Several servers may use the same schema, eg. to offer different sets of
  tools. Each gets its own URL and its own tokens.

Run `wh apply config` to make the server available.

## 3. Enable dynamic client registration

MCP clients (eg. Claude Code, VS Code Copilot) can't connect without
registering themselves (RFC 7591), so a server is only offered while dynamic
client registration is enabled for its WRD schema. Until then,
`/.wh/mcp/<module>/<server>` returns 404 with an error saying so.

A module can't turn registration on. It's a setting of the WRD schema
(`dynamicRegistration.enabled`), and enabling it is up to the admin: anyone
can then register a client with that schema's identity provider. It applies to
all servers using the schema. Registered clients must use PKCE with `S256`,
which MCP clients do.

Use `wh auth` to enable, check, or disable it. Pass the schema with `--schema`
**before** the subcommand, because it's an option of `wh auth` itself. Without
`--schema`, the command uses the primary user management schema, which is
what `platform:webhare` uses.

```bash
# Offer the schema's MCP servers and let clients register with its identity provider
wh auth --schema <schema> setup --dynamic-registrations=true

# Check: shows the issuer, the metadata URLs and "Dynamic registration: enabled"
wh auth --schema <schema> describe

# Stop offering the MCP servers and accepting new registrations
wh auth --schema <schema> setup --dynamic-registrations=false
```

`--json` (also before the subcommand) gives the same information as JSON. If
the schema has no identity provider site yet, `setup` warns that clients can't
find the registration endpoint.

Once registration is enabled, the identity provider's metadata includes a
`registration_endpoint`. Disabling it removes the endpoint from the metadata,
refuses new registrations, and makes the schema's MCP servers return 404
again, also for clients that registered earlier.

## 4. Add tools

### Declare the tool

Add it to `mcpTools` in the module's `moduledefinition.yml`:

```yaml
mcpTools:
  find_orders:
    addToServers: [portal]
    title: Find orders
    description: "Lists the signed-in customer's orders, newest first. Optionally filtered by status"
    annotations:
      readOnlyHint: true
    inputSchema:
      type: object
      properties:
        status:
          type: string
          enum: [open, shipped, cancelled]
          description: "Only return orders with this status"
      additionalProperties: false
    onCall: js/mcp-tools.ts#findOrders
```

- `addToServers` (required) lists the MCP servers offering the tool.
  Unqualified names (`portal`) refer to servers of this module and must be
  declared in its `mcpServers`, `module:server` to another module's, eg.
  `platform:webhare` for the users of the WebHare backend. A qualified server
  that doesn't exist is skipped without warning.
- The key is the tool's name: lowercase letters, digits and `_` (no `-`), at
  most 64 characters.
  - On this module's own servers, clients see that name.
  - On another module's server, clients see it with this module's name as a
    prefix, separated by a `-`: `find_orders` from `mymodule` on
    `platform:webhare` is offered as `mymodule-find_orders`. So tools from
    different modules never get the same name, and you don't need to add a
    prefix yourself.
  - The prefixed name must fit in 64 characters too.
- `description` is what the client's model uses to decide when to call the
  tool. Say what the tool does, what it returns and what its arguments mean.
- `annotations` are hints for clients: `readOnlyHint`, `destructiveHint`,
  `idempotentHint` and `openWorldHint`. Clients may use them to decide whether
  to ask the user before calling a tool, so set them accurately.
- `inputSchema` is an optional JSON Schema (2020-12) with `type: object`
  describing the arguments. Without it, the tool takes no arguments. The server
  validates the arguments against it before calling the tool, so make it as
  strict as the tool needs (`required`, `enum`, `minLength`, `pattern`,
  `additionalProperties: false`).

`wh validate` checks the name rules, the length of prefixed names, that
unqualified `addToServers` names are declared in the same file, and that
`inputSchema` is a usable schema for an object.

### Implement the tool

Implement `onCall` as an `MCPToolHandler` from `@webhare/mcp`. Its type
parameter describes the arguments, which you can rely on matching
`inputSchema`:

```ts
import type { MCPToolHandler } from "@webhare/mcp";
import { wrd } from "@webhare/wrd";

export const findOrders = (async (input, context) => {
  //A plain string tag needs a schema type: "*" for an untyped schema, or your schema's WRDSchemaLike type
  const orders = await wrd<"*">(context.wrdSchema).query("order")
    .select(["wrdId", "status", "total"])
    .where("customer", "=", context.user)
    .execute();
  const result = { orders: input.status ? orders.filter(o => o.status === input.status) : orders };
  return { content: [{ type: "text", text: JSON.stringify(result) }], structuredContent: result };
}) satisfies MCPToolHandler<{ status?: "open" | "shipped" | "cancelled" }>;
```

Use `satisfies MCPToolHandler` rather than declaring the handler with a type
annotation (`findOrders: MCPToolHandler = ...`). Both check the handler, but an
annotation widens its result to a generic object, while `satisfies` keeps the
inferred type of `structuredContent`. Tests and other TypeScript clients can
then share that type instead of repeating it (see
[Test with an access token](#7-test-with-an-access-token)).

The handler receives the arguments and a context:

- `context.server` is the server that received the call, eg. `mymodule:portal`.
- `context.wrdSchema` is the tag of that server's WRD schema (for a server with
  `primaryUserSchema`, the primary user management schema at the time of the
  call). Use it instead of hardcoding a schema tag, as a tool can be added to
  several servers with different schemas.
- `context.user` is the entity id of the calling user in that schema.
- `context.scopes` lists the access token's scopes.

Return a result:

- `content` is a list of text blocks for the client's model. Put the same data
  in `structuredContent` (an object) if it's useful to clients as JSON.
- Arguments that don't match `inputSchema` never reach the handler: the client
  gets a tool error saying what's wrong. For other failures the client's model
  should see and act on (eg. an order that doesn't exist), return
  `isError: true` with a message written for the client.
- If the tool throws, the exception is logged and the client gets
  `isError: true` with a generic "failed with an internal error" message. The
  exception's own message is never passed on, as it may reveal internal
  details.

Keep in mind:

- **Access:** every user who can sign in to a server can call every tool
  added to it. There are no per-tool scopes or rights checks yet, so check
  rights in the handler if a tool needs them (see
  [user rights](../user-rights/SKILL.md)), and only return data the calling
  user may see.
- **Other modules' servers:** any module can add tools to any server, and a
  server can't refuse them. If your tool assumes a particular schema, check
  `context.wrdSchema` and fail if it's a schema the tool doesn't support.
- **Database writes:** no work (transaction) is open when the handler is
  called. Wrap writes in `runInWork` from `@webhare/whdb`, and set the
  `readOnlyHint`/`destructiveHint` annotations to match.

### Apply and check

1. Run `wh apply config`.
1. List the server's tools with `listTools()` (see
   [Test with an access token](#7-test-with-an-access-token)). Check that the
   tool is listed under the name you expect: a typo in a qualified
   `addToServers` name silently leaves it out.
1. Call the tool with `callTool()` and check its result. If it takes
   arguments, check that invalid ones are rejected.

## 5. Add instructions

A tool's `description` can only describe that tool. Guidance that spans tools
or explains the server as a whole goes in the server's instructions: what the
server gives access to, which tool to start with, how to phrase queries, how
to treat the results. The server returns them when a client connects
(`initialize`), and clients such as Claude Code keep them in their model's
context for the whole session.

Any module can contribute instructions to any server, with `mcpInstructions`
in its `moduledefinition.yml`:

```yaml
mcpInstructions:
  orders:
    addToServers: [portal]
    instructions: |
      This server gives access to the customer portal. Use find_orders to
      look up an order before asking the user for its details.
```

- The key identifies the contribution (`<module>:<key>`) and orders it.
  Clients never see it. It must match `^[a-z_][-a-z0-9_]*$`.
- `addToServers` works as it does for tools.
- `instructions` is static text of at most 2000 characters, and may not be
  empty. Keep it short: it costs context in every session, and clients may
  truncate long instructions.
- The server joins its contributions with a blank line between them, ordered
  by module name and then by key. Other modules may contribute to the same
  server, so write a contribution that makes sense on its own and describe only
  your own module's tools. On another module's server, refer to your tools by
  their prefixed names (`mymodule-find_orders`).
- **Every user of the server gets every contribution**, also users who may
  not use the tools it describes. Keep internal details out of instructions.
- Without contributions, the server returns no `instructions`.

Run `wh apply config`, then check the result with
`(await client.initialize()).instructions` (see
[Test with an access token](#7-test-with-an-access-token)). In a test, check
that the text includes your contribution rather than comparing the whole
text, as other modules may add theirs.

## 6. Verify the endpoints

Using the issuer's host:

1. `GET https://<host>/.well-known/oauth-protected-resource/.wh/mcp/<module>/<server>`
   should return JSON with `resource` set to the exact MCP endpoint URL and
   `authorization_servers` set to the issuer.
1. The authorization server metadata should be available. If the issuer has a
   path, MCP clients look for it at
   `https://<host>/.well-known/oauth-authorization-server/<issuer path>`
   (RFC 8414), and fall back to `<issuer>/.well-known/openid-configuration`.
   Check that it has a `registration_endpoint`.
1. A POST to `https://<host>/.wh/mcp/<module>/<server>` without a token should
   return 401 with a header like this:
   `WWW-Authenticate: Bearer resource_metadata="https://<host>/.well-known/oauth-protected-resource/.wh/mcp/<module>/<server>"`.

A 404 response has a JSON `error` saying what is missing. The common causes are:

- a server that isn't declared, or whose module's configuration wasn't
  applied (`wh apply config`);
- a server whose WRD schema doesn't exist;
- dynamic client registration that isn't enabled for the schema;
- no identity provider site for the schema, or more than one;
- requesting the endpoint on a host other than the issuer's.

## 7. Test with an access token

Test the MCP server from a backend test with `createMCPClient` from
`@webhare/mcp`. It's a client for any MCP server using the Streamable HTTP
transport, so it talks to the server the way an MCP client would. Get an API
token for a user of the schema with `createFirstPartyToken` from
`@webhare/auth`, restricted to the MCP server with `resource`, and pass it as
`bearerToken`:

```ts
import * as test from "@webhare/test-backend";
import { createFirstPartyToken, getOpenIDIssuer } from "@webhare/auth";
import { throwError } from "@webhare/std";
import { createMCPClient, type MCPToolOutput } from "@webhare/mcp";
import type { findOrders } from "@mod-mymodule/js/mcp-tools";

const issuer = await getOpenIDIssuer("mymodule:customers") ?? throwError("No identity provider site");
const mcpUrl = new URL(issuer).origin + "/.wh/mcp/mymodule/portal";

const { accessToken } = await createFirstPartyToken(schema, "api", userId, { resource: mcpUrl });
const client = createMCPClient(mcpUrl, { bearerToken: accessToken });
await client.initialize(); //required before any other request

const tools = await client.listTools();
test.assert(tools.find(tool => tool.name === "find_orders"), "find_orders should be offered");

const result = await client.callTool<MCPToolOutput<typeof findOrders>>("find_orders", { status: "open" });
test.eq(undefined, result.isError);
test.eq([], result.structuredContent?.orders);
```

- `mcpUrl` is `<issuer origin>/.wh/mcp/<module>/<server>`, with the issuer of
  the server's WRD schema. For `platform:webhare` that's the backend:
  `new URL(backendConfig.backendURL).origin + "/.wh/mcp/platform/webhare"`,
  with `backendConfig` from `@webhare/services`, and the schema to create the
  token in is the primary user management schema.
- The token's `resource` must be exactly `mcpUrl`. The server answers 401 to
  a token without a resource (a plain API token for the schema) or with
  another one, including a token for another server of the same schema.
- The schema must have dynamic client registration enabled, or the server
  returns 404. In a test on a schema that doesn't have it yet, enable it with
  `updateSchemaSettings(schema, { dynamicRegistration: { enabled: true } })`
  from `@webhare/wrd`, inside `runInWork`.
- A tool added to another module's server is called by its prefixed name, eg.
  `client.callTool("mymodule-find_orders")` on `platform:webhare`.
- `initialize()` negotiates the protocol version (`2025-06-18` unless you
  pass `protocolVersion`) and sends `notifications/initialized`. Its result
  has the server's `serverInfo` and `instructions`, if any. Pass
  `clientInfo` to change the client name the server sees.
- `listTools()` returns all tools, following pagination.
- `callTool<Structured>(name, args)` types the result's `structuredContent`.
  Use `MCPToolOutput<typeof handler>` with an `import type` of the tool's
  handler to share its type: this needs the handler to be declared with
  `satisfies MCPToolHandler`. Without a type parameter, `structuredContent` is
  a `Record<string, unknown>`.
- `ping()` sends a ping, and `request(method, params)` and
  `notify(method, params)` send any other JSON-RPC request or notification.

Test failures the way a client sees them:

- A tool that fails (invalid arguments, a returned `isError`, or an exception)
  doesn't throw: `callTool` returns a result with `isError: true` and the
  message in `content[0].text`.
- A JSON-RPC error throws an `MCPProtocolError` with the error's `code`, eg.
  `-32602` for an unknown tool or non-object `arguments`, and `-32601` for an
  unknown method.
- An HTTP error throws an `MCPHTTPError` with the response's `status` and
  `headers`, eg. a 401 with a `WWW-Authenticate` header when the token is
  missing or invalid, or a 404 for an unknown server.

`test.throws` returns the exception, so you can check its details:

```ts
const unauthenticated = await test.throws(/HTTP status 401/, createMCPClient(mcpUrl).ping()) as MCPHTTPError;
test.eq(/^Bearer resource_metadata=/, unauthenticated.headers.get("www-authenticate"));

const unknownTool = await test.throws(/error -32602/, client.callTool("no_such_tool")) as MCPProtocolError;
test.eq(-32602, unknownTool.code);
```

The server accepts protocol versions `2025-11-25`, `2025-06-18` and
`2025-03-26`. It answers a JSON-RPC notification (a message without an `id`,
such as `notifications/initialized`) with 202. An authenticated GET gets 405,
since the server offers no server-to-client stream: test that with a plain
`fetch`, as the client only POSTs.

See [running tests](../running-tests/SKILL.md) to run your tests.

## Call a server's tools in-process

To use a declared server's tools from server-side code (eg. a chatbot offering
them to a model for the signed-in user), use `openMCPServer` from
`@webhare/mcp` instead of creating a token and calling the server's URL. It
was added in WebHare 6.2.1 after `mcpServers`: check that `@webhare/mcp`
exports it.

```ts
const user = await context.getRequestUser(schema); //authenticate the user yourself
const server = await openMCPServer("mymodule:portal", { user });
const tools = await server.listTools();
const result = await server.callTool("find_orders", { status: "open" });
```

- The tools run as `user`, so only pass a user you've authenticated. It
  throws if the server isn't declared, or `user` isn't an entity of the
  server's schema, is closed or has an inactive account status. That's only
  checked when opening, so open the server per request.
- No identity provider, dynamic client registration or token is needed.
- `listTools()` and `callTool()` behave as over HTTP and match
  `createMCPClient`'s signatures. `scopes` (optional) sets `context.scopes`,
  `server.instructions` has the server's instructions.

## Migrating from addToSchemas

Before declared servers, every WRD schema with dynamic registration enabled
had an implicit MCP server at `/.wh/mcp/<module>/<schema>`, and tools and
instructions were added to it with `addToSchemas`. WebHare 6.2.1 no longer
accepts `addToSchemas`: `wh validate` reports it, and such tools and
instructions aren't offered anywhere. To migrate:

1. Declare a server in `mcpServers` with `wrdSchema` set to the schema you
   added tools to. To keep a similar URL, name the server after the schema.
1. Replace `addToSchemas` with `addToServers`, naming that server. For tools
   you added to `system:usermgmt` (the backend users), add them to
   `platform:webhare` instead of declaring your own server.
1. Tool names may no longer contain `-`. Tools you add to another module's
   server are now offered as `<module>-<tool>`, so drop prefixes you added
   yourself to avoid collisions.
1. Update the MCP URL in clients and tests to `/.wh/mcp/<module>/<server>`,
   and the `resource` of tokens with it. Clients have to connect again.

## Current limitations

- Tools only: no MCP resources or prompts. Tool results can only contain text
  content (plus `structuredContent`).
- There are no OAuth scopes or rights per server or per tool yet, so every
  user who can sign in to a server can call every tool added to it. Check
  rights in the tool if needed.
- Instructions are static text, the same for every user of the server. They
  can't be built per user or filtered by rights.
- A server is only offered at `/.wh/mcp/<module>/<server>` on the host of its
  schema's identity provider. It can't be bound to other URLs or hosts, eg.
  through a siteprofile.
- Dynamic client registration is a setting of the WRD schema, so a server
  can't be offered without opening registration for the whole schema.
- Refresh tokens aren't supported, so clients have to sign in again when
  their access token expires.
- The protected resource metadata lists `scopes_supported: []`, so MCP
  clients request no scope. The schema doesn't need to be an OpenID Connect
  provider for MCP. Don't make it one (`wh auth idp-setup`) just for MCP
  clients: that also lets any registered client use the schema to sign users
  in to its own application. If a client still requests `openid email
  profile` and the schema isn't an OpenID Connect provider, `authorize`
  rejects it with `invalid_scope`.
