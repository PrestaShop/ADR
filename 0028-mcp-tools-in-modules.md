# 28. MCP tools in modules: declaration, naming and employee permissions

Date: 2026-12-16

## Status

In discussion

Related to [0023 - CQRS API guidelines](0023-cqrs-api-guidelines.md): the Admin API authorizes an API client with scopes; this ADR covers tools that act on behalf of a back-office employee.

Related to [0024 - Refactoring of PrestaShop context](0024-context-refacto.md): the calling employee is given to tools through the context.

## Context

Merchants increasingly manage their shop from an AI assistant (Claude, ChatGPT, Mistral...) connected through the [Model Context Protocol](https://modelcontextprotocol.io) (MCP). An MCP server installed on the shop publishes **tools**, which the assistant calls on behalf of the merchant: search products, update a price, read an order, reply to a customer thread...

Several MCP servers exist for PrestaShop: `ps_mcp_server`, the MCP server module of PrestaShop SA, and community servers, also distributed as modules. More may come. Each of them lets other modules publish tools in its own way: its own attributes, its own hooks, its own right identifiers.

This leads to the following problems:

- **Module authors have to choose.** A module that wants to be usable from an assistant must target one server, or implement the same tool once per server. Most of them do neither.
- **Native modules cannot take part.** A native module (`productcomments`, `ps_emailsubscription`...) cannot reasonably depend on one particular server, which leaves them without MCP tools.
- **Servers ship other modules' tools.** To fill the gap, servers implement tools for popular third-party modules themselves, which means maintaining code that belongs to another project and lags behind its releases.
- **Access control is not consistent.** Some servers authorize calls with a webservice key, others as a back-office employee, with their own right identifiers. A merchant cannot predict what an assistant is allowed to do, and the same module is exposed differently depending on the server.

This ADR rests on two principles:

1. The MCP code of a module lives **in that module**, not in the MCP server.
2. Modules and servers share **one contract**, so that a module written once works with every server.

### Out of scope

- How an MCP server is distributed, licensed or authenticates the employee (OAuth, access keys...). This ADR only assumes that, when a tool runs, the server knows which employee is calling and on which shop.
- Tools exposed through the Admin API with an API client (ADR 0023), which keep their scopes.
- Detailed error formats, dry-run conventions, prompts and resources, which may be covered by later ADRs. A7 only sets the minimum a module needs to behave the same on every server.

## Decision

The key words MUST, MUST NOT, SHOULD and MAY are to be read as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

A **module** is any PrestaShop module, native or not, that publishes MCP tools. A **server** is any module or service that exposes a shop to MCP clients and publishes the tools of modules.

The `_meta` keys defined by this contract use the `org.prestashop-project/` prefix, following the reverse DNS convention of the MCP specification. Servers MAY leave them in the `_meta` of `tools/list`.

### A. How a module adds a tool

#### A1. Declaration with attributes

A module declares a tool with the `#[McpTool]` attribute of the [MCP PHP SDK](https://github.com/modelcontextprotocol/php-sdk), on a public method or on an invokable class. The input schema is inferred from the parameter types and `@param` descriptions, and MAY be completed with `#[Schema]` on the method or on a parameter.

```php
// modules/mymodule/src/Mcp/ReportTools.php
namespace MyModule\Mcp;

use Mcp\Schema\ToolAnnotations;
use Mcp\Server\Capability\Attribute\McpTool;

final class ReportTools
{
    /**
     * @param string $month Month as YYYY-MM.
     */
    #[McpTool(
        name: 'report_get',
        description: 'Returns the sales report of one month.',
        annotations: new ToolAnnotations(readOnlyHint: true),
        meta: [
            'org.prestashop-project/contract_version' => '1.0',
            'org.prestashop-project/permissions' => [['tab' => 'AdminStats', 'permission' => 'read']],
        ],
    )]
    public function reportGet(string $month): array
    {
        // ...
    }
}
```

The SDK is experimental until its first major release and has already moved its attributes once. Servers read the attributes through reflection, by class name:

- Servers MUST recognize the attributes under every class name listed here. Adding a name to this list is a minor version of the contract.

  | Attribute | SDK up to 0.9 | SDK 0.10 and later |
  |---|---|---|
  | Tool | `Mcp\Capability\Attribute\McpTool` | `Mcp\Server\Capability\Attribute\McpTool` |
  | Schema | `Mcp\Capability\Attribute\Schema` | `Mcp\Server\Capability\Attribute\Schema` |

- Reading the arguments of an attribute evaluates the objects they build, such as `Mcp\Schema\ToolAnnotations`. Neither the module nor the shop has to install the SDK, so servers MUST provide a fallback for these classes when the SDK is not loaded.
- `org.prestashop-project/contract_version` gives the version of this contract the tool targets. Servers MUST NOT publish a tool whose major version they do not implement.

Attributes require PHP 8.0, and objects in their arguments (`new ToolAnnotations(...)`) PHP 8.1. On PHP 7, a file containing a multi-line attribute does not even parse. A module that supports PHP versions older than 8.1 declares its tools through the hook (A2), and keeps its attributes out of the files those versions load.

#### A2. Declaration with a hook

A module that supports PHP 7 (PrestaShop 1.7 and 8) or PHP 8.0 registers its tools through the `actionMcpRegisterTools` hook, which **returns** them:

```php
public function hookActionMcpRegisterTools(array $params): array
{
    if (strtok($params['contract_version'] ?? '', '.') !== '1') {
        return [];
    }

    return [
        [
            'name' => 'report_get',
            'title' => 'Sales report',
            'description' => 'Returns the sales report of one month.',
            'inputSchema' => [
                'type' => 'object',
                'properties' => ['month' => ['type' => 'string', 'description' => 'Month as YYYY-MM.']],
                'required' => ['month'],
            ],
            'annotations' => ['readOnlyHint' => true],
            '_meta' => [
                'org.prestashop-project/permissions' => [['tab' => 'AdminStats', 'permission' => 'read']],
            ],
            'handler' => [\MyModule\Mcp\ReportTools::class, 'reportGet'],
        ],
    ];
}
```

- Servers MUST call the hook with `$array_return = true`. `Hook::exec()` then keys the result by module name: the server knows which module declared each tool, and a module cannot alter the tools of another.
- The payload is made of plain arrays: the module depends on no class of any server. The keys mirror the MCP `Tool` object, plus `handler`.
- `handler` is a **pair** of a class name and a method name, not a PHP callable: on PHP 8, `is_callable()` returns `false` for a non-static method given this way. The server builds the class as A4 describes. Unlike a closure, the pair can be cached.
- `$params['contract_version']` is the version of this contract (`'1.0'`). The minor number grows when the contract grows without breaking anything, the major number only when it breaks. A module SHOULD check the major number.
- When a module both implements the hook and declares attributes, servers MUST use the hook only.
- Servers MAY offer their own, richer extension points. A module that uses them is only portable to that server.

#### A3. Discovery

- A module opts in by declaring `public function isMcpCompliant(): bool` returning `true` in its main file (`mymodule.php`).
- Servers MUST only publish the tools of modules that are installed, enabled on the current shop and opted in.
- Servers MUST look for attributes in the module's `src/` directory. They MAY skip `vendor/`, `tests/` and other non-source directories, and MAY cache the result per module version.
- A module that uses Composer ships its `vendor/autoload.php`, which servers MUST load when it exists.
- Servers MUST isolate loading errors module by module: a class whose parent or interface is missing, or an invalid declaration, is logged with the module name and skips that module (or that tool), never the tools of other modules.
- Some errors cannot be caught, such as a method signature incompatible with the installed core. Modules SHOULD keep their tool classes in `src/Mcp/` and free of such dependencies.

#### A4. Instantiation

- A tool declared on a static method is called as is.
- Otherwise the server builds the class with `new` and **no argument**. A tool class MUST NOT have required constructor parameters: it fetches the services it needs inside the method.
- A server MAY inject constructor dependencies, but a tool that requires it is not portable.

#### A5. Naming

- `<module>` is the technical name of the module in lower case, with hyphens replaced by underscores. The core allows upper case letters and hyphens in module names (`Validate::isModuleName()`), MCP clients work best with snake case.
- The name published to the MCP client is `<module>_<name>`, where `<name>` is the declared name in snake case, or the method name converted to snake case when the attribute gives none. The published name MUST match `^[a-z0-9_]{1,64}$`; a longer one is refused.
- The server adds the prefix, and MUST NOT add it twice when the declared name already starts with `<module>_`.
- A server's own tools MUST NOT use a name starting with the normalized name of an installed module followed by `_`, except the server's own module name.
- Collisions remain possible, but rare: module `foo` with tool `bar_baz` and module `foo_bar` with tool `baz` both give `foo_bar_baz`. When two tools get the same name, the server MUST publish the tool of the module installed first (lowest `id_module`), refuse the other one, and log both module names. A module installed later can therefore never take over the name of a tool already in use.
- The title and description are written in English. The description says when to use the tool and what it returns: assistants pick tools from it.

#### A6. Read or write

- `readOnlyHint: true` marks a tool that changes nothing.
- Without it, servers MUST treat the tool as a write, and as destructive unless `destructiveHint: false`, as the MCP specification defines.
- Part B uses this flag.

#### A7. Calling a tool

- **Arguments.** Servers MUST validate the arguments against `inputSchema` before calling the tool (at least `type`, `required`, `enum`, `additionalProperties`, the length and range bounds and `pattern`), and return a tool error without calling it when they do not match.
- **Passing.** A tool declared with an attribute receives its arguments **by name**, matched to its parameters; a parameter without a matching argument gets its default value. A hook handler receives one `array` of arguments, keyed by name.
- **Result.** A tool returns an array, an object with public properties or a `JsonSerializable`, which the server sends as JSON, or a scalar or a list, which the server sends as `{"result": ...}`. Servers MAY accept more types; a tool that returns them is not portable.
- **Failures.** A tool reports a failure the assistant should see by throwing an exception whose short class name ends with `ToolCallException` (`Mcp\Server\Exception\ToolCallException` in the SDK): servers MUST return its message to the client as a tool error (`isError: true`). Any other exception becomes a tool error without technical details; servers MUST log it with the module name and MUST NOT send its message or stack trace to the client.

### B. Permissions based on the current employee

#### B1. Principle

A tool acts **on behalf of a back-office employee**, with no more rights than that employee has in the back office. A tool is available to a call only if **all** of the following allow it:

1. the server's settings (a merchant may disable a module's tools);
2. what the employee granted to the MCP client (OAuth scopes or equivalent);
3. the **employee's profile**, as configured in Advanced Parameters > Team > Permissions;
4. the **employee's shops**: the employee must be allowed on the shop of the call (`Employee::hasAuthOnShop()`).

- Servers MUST check this on every call, not only when the client connects: a profile or a shop association can change at any time.
- A tool the employee may not use MUST NOT be listed in `tools/list` and MUST NOT run.
- A super administrator passes the profile check, as in the back office.
- A tool published after the employee granted access to a client (a module installed later, for instance) SHOULD NOT become available to that client without a new grant.

#### B2. Declaring the permissions of a tool

A tool declares what it needs with the existing permission model of the back office: a tab and a permission among `read`, `create`, `update` and `delete`, under the `org.prestashop-project/permissions` key of its meta:

```php
'org.prestashop-project/permissions' => [
    ['tab' => 'AdminOrders', 'permission' => 'read'],
    ['tab' => 'AdminCustomerThreads', 'permission' => 'update'],
],
```

- `tab` is the class name of a back-office tab: the module's own or a native one.
- All the listed permissions are required. There is no "or", and permissions do not depend on the arguments: a tool that creates or updates depending on its arguments requires both `create` and `update`.
- If the tab does not exist on the shop, only super administrators pass.
- No right identifier specific to a server is involved: every server translates the declaration into a check against the employee's profile, the same way the back office does.

#### B3. Default when nothing is declared

A tool without `org.prestashop-project/permissions` is only available to **super administrators**. The server cannot tell what such a tool reads or writes, so any other default could expose orders or customers to an employee who may not see them. Module authors declare their permissions to open their tools to other employees.

#### B4. Personal data

- A module MUST declare `org.prestashop-project/personal_data: true` on a tool that may return personal data of customers (names, e-mail addresses, postal addresses, phone numbers). Servers cannot check the output, so this relies on the module.
- Servers MUST then also require the employee's `read` permission on `AdminCustomers`, and MAY require an explicit grant from the employee to the client.
- This is stricter than the back office, where an order page already shows the customer: the output of a tool leaves the shop for a third-party assistant, so access to customer data has to be a deliberate permission of the employee, not a side effect of another one.

#### B5. Execution context

Servers usually answer MCP calls from a front controller. Before calling a tool, servers MUST set the context of the call:

- `Context::getContext()->employee`: the calling employee;
- `Context::getContext()->shop` and `Shop::setContext(Shop::CONTEXT_SHOP, $idShop)`: the shop of the call;
- `Context::getContext()->language`: the language of the call.

This legacy context is the portable baseline: a tool checks finer permissions with `Access::isGranted()` and the employee's profile, and hooks, logs and object history see the right employee. Modules need no interface from any server to know who is calling.

On PrestaShop 9 and later, the sub-contexts of ADR 0024 (`EmployeeContext`...) are not registered in the legacy front container. A tool MUST NOT rely on them, nor on any service registered only in the back-office container.

#### B6. Servers that do not authorize employees yet

A server that does not authorize calls as an employee MUST NOT list or run a tool that declares `org.prestashop-project/permissions` or `org.prestashop-project/personal_data`, nor any write tool. Otherwise a tool would run without the check its author declared.

## Consequences

**Module authors**
- One declaration works with every compliant server, on every PrestaShop version the module supports.
- Access to their tools is expressed with the permission model they already use for their back-office pages. Until they declare it, only super administrators can use their tools.

**Native modules**
- They can ship MCP tools without depending on any server, so assistants can use them whichever server the merchant installed.

**MCP servers**
- They read the attributes of A1 and the hook of A2, apply the naming of A5 and the calling rules of A7.
- They check the declared permissions against the employee's profile and shops on every call, and set the context of B5.
- They no longer need to ship tools for third-party modules.
- Their own extension points and right identifiers remain possible, as extensions of this contract.
- Mintfull Agency, which maintains the community server `mintymcpserver`, proposes it as a reference implementation, with a conformance test suite.

**Core**
- The core references `actionMcpRegisterTools` in its hook list and documents the contract on devdocs.

## Alternatives considered

- **Each server ships the tools of other modules.** This is what happens today for popular modules: the code is maintained several times, and lags behind the module's releases.
- **One extension API per server.** Module authors have to pick a server, and native modules cannot depend on any of them.
- **An attribute owned by this contract**, with scalar and array arguments only. It is not affected by changes of the SDK and parses without any class, but it adds a class to distribute (and stubs for static analysis), and moves modules away from the attribute the MCP ecosystem uses.
- **`<module>-<tool>` names, with a hyphen as separator.** They rule out collisions, but mix two separators in tool names and change the names already published by servers that use underscores. With A5, collisions are rare, refused and logged.
- **The module's own permissions as default** (`view` to read, `configure` to write). A tool that reads orders would be available to any employee allowed to view the module, which merchants rarely restrict.
- **Right identifiers defined by each server** (OAuth scopes named after the server, custom right names). A module would declare its rights once per server. Tabs and CRUD permissions already exist on every shop and are what merchants manage.
- **A webservice key as the basis of access.** A key does not say who acts, so the audit trail is lost, and webservice resources do not match back-office tabs.
- **Admin API scopes (ADR 0023).** They authorize an API client, not an employee, and are only defined for core resources.
- **A shared Composer package of interfaces** (caller context, tool registry). It would give every module a hard dependency and a version to keep in sync across servers. B5 gives the caller through the core, and A2 uses plain arrays.
- **Two separate ADRs** for the declaration and the permissions. Part B relies on part A (read or write flag, declaration format), and a module needs both to be portable.

## Open questions

1. **Prefix of the meta keys.** `org.prestashop-project/` follows the domain of the open source project. Is it the right owner for this contract?
2. **List of SDK class names (A1).** Where is it kept up to date between two versions of this ADR: in the ADR itself, or on devdocs?
