# GraphQL over HTTP

_Current Working Draft_

**Introduction**

This specification details how GraphQL should be served and consumed over HTTP
in order to maximize interoperability between clients, servers and tools. This
specification does not override or replace the
[GraphQL specification](https://spec.graphql.org); it extends it to cover the
topic of serving GraphQL services over HTTP. If any statement or algorithm in
this specification appears to conflict with the GraphQL specification, the
behavior detailed in the GraphQL specification should be used (and an issue
raised).

The [GraphQL specification](https://spec.graphql.org) deliberately does not
specify the transport layer; however, HTTP is the most common choice when
serving GraphQL to remote clients due to its ubiquity.

**Copyright notice**

Copyright © 2022-present, GraphQL contributors

THESE MATERIALS ARE PROVIDED “AS IS”. The parties expressly disclaim any
warranties (express, implied, or otherwise), including implied warranties of
merchantability, non-infringement, fitness for a particular purpose, or title,
related to the materials. The entire risk as to implementing or otherwise using
the materials is assumed by the implementer and user. IN NO EVENT WILL THE
PARTIES BE LIABLE TO ANY OTHER PARTY FOR LOST PROFITS OR ANY FORM OF INDIRECT,
SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES OF ANY CHARACTER FROM ANY CAUSES
OF ACTION OF ANY KIND WITH RESPECT TO THIS DELIVERABLE OR ITS GOVERNING
AGREEMENT, WHETHER BASED ON BREACH OF CONTRACT, TORT (INCLUDING NEGLIGENCE), OR
OTHERWISE, AND WHETHER OR NOT THE OTHER MEMBER HAS BEEN ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.

**Conformance**

A conforming implementation of GraphQL over HTTP must fulfill all normative
requirements. Conformance requirements are described in this document via both
descriptive assertions and key words with clearly defined meanings.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in the normative portions of
this document are to be interpreted as described in
[IETF RFC 2119](https://tools.ietf.org/html/rfc2119). These key words may appear
in lowercase and still retain their meaning unless explicitly declared as
non-normative.

A conforming implementation of GraphQL over HTTP may provide additional
functionality, but must not do so where explicitly disallowed or where doing so
would otherwise result in non-conformance.

**Non-Normative Portions**

All contents of this document are normative except portions explicitly declared
as non-normative.

Examples in this document are non-normative, and are presented to aid
understanding of introduced concepts and the behavior of normative portions of
the specification. Examples are either introduced explicitly in prose (e.g. "for
example") or are set apart in example or counter-example blocks, like this:

```example
This is an example of a non-normative example.
```

```counter-example
This is an example of a non-normative counter-example.
```

Notes in this document are non-normative, and are presented to clarify intent,
draw attention to potential edge cases and pitfalls, and answer common questions
that arise during implementation. Notes are either introduced explicitly in
prose (e.g. "Note: ") or are set apart in a note block, like this:

Note: This is an example of a non-normative note.

# Overview

Though [the GraphQL specification](https://spec.graphql.org) is transport
agnostic, this GraphQL over HTTP specification aims to map GraphQL's semantics
to their HTTP equivalents, enabling us to combine the full advantages of GraphQL
with the rich feature set of HTTP.

GraphQL queries and mutations naturally mirror the request/response message
model used in HTTP, allowing us to provide a GraphQL request in an HTTP request
and a GraphQL response in an HTTP response.

:: In this document, the term _server_ refers to a GraphQL over HTTP
Specification compliant HTTP server unless the context indicates otherwise.

The role of a _server_ is to provide a _client_ access to one or more GraphQL
services over HTTP. A _server_ is not a _GraphQL service_; it is a GraphQL
service host.

:: In this document, the term _client_ refers to a GraphQL over HTTP
Specification compliant HTTP client unless the context indicates otherwise.

The role of a _client_ is to issue HTTP requests to a _server_ in order to
interact with a _GraphQL service_.

Note: GraphQL Subscriptions are beyond the scope of this specification at this
time.

# Endpoints

A client starts with the base endpoint of a GraphQL service, such as `/graphql`.
To request execution of an [ad hoc operation](#sec-Ad-hoc-operations), the
client sends the GraphQL document to that endpoint. To request execution of a
[persisted operation](#sec-Persisted-operations), the client sends its inputs to
a URL that identifies an operation already known to the service.

A _server_ MUST enable GraphQL requests to one or more GraphQL schemas.

Each GraphQL schema a _server_ provides MUST be served via one or more
endpoints.

The GraphQL schema available at a single endpoint MAY be different for different
clients. For example, alpha testers or authenticated users may have access to a
schema with additional fields.

A _server_ MAY forbid individual requests by a _client_ to any endpoint for any
reason, for example to require authentication or payment; when doing so it
SHOULD use the relevant `4xx` or `5xx` status code. This decision SHOULD NOT be
based on the contents of a well-formed _GraphQL-over-HTTP request_.

Note: The _server_ should not make authorization decisions based on any part of
the _GraphQL request_; these decisions should be made by the _GraphQL schema_
during
[GraphQL's ExecuteRequest()](<https://spec.graphql.org/draft/#ExecuteRequest()>),
allowing for a partial response to be generated.

Endpoints which accept GraphQL requests MAY also be used for other purposes, as
long as they don't conflict with the server's responsibility to handle GraphQL
requests.

## Base endpoint

:: The _base endpoint_ is the entry point for a GraphQL service (for example,
`/graphql`). A service MUST accept requests to execute ad hoc operations at its
base endpoint, expose persisted operation endpoints beneath it, or support both.
A client can use the base endpoint to
[learn which methods and features the service supports](#sec-Service-discovery).

It is a common convention to end the path component of the URL with `/graphql`,
for example:

```url example
https://example.com/graphql
```

```url example
https://product.example.com/graphql
```

```url example
https://example.com/product/graphql
```

## Persisted operation endpoints

Each persisted operation has a URL of the form
`<baseEndpoint>/operation/{documentId}/{operationName}`. For example, if the
base endpoint is `https://example.com/product/graphql`, the operation named
`GetUser` in document `123456` is at
`https://example.com/product/graphql/operation/123456/GetUser`. The path
identifies the document and operation, so the client only needs to supply the
[operation inputs](#sec-Operation-inputs).

# Ad hoc operations

:: An _ad hoc operation_ is a GraphQL operation defined in a document the client
supplies for execution. The service does not require the document to have been
registered in advance.

To request execution, the client sends the document to the base endpoint in the
{query} member of the request. For `application/graphql-request+json`, the
request body is a UTF-8 JSON object.

For [POST](#sec-POST) and [QUERY](#sec-QUERY), the request MUST carry a nonempty
body and an explicit `Content-Type`. The server MUST reject a missing or
unsupported media type before execution and SHOULD use
`415 Unsupported Media Type`.

:: A _GraphQL-over-HTTP request_ identifies one GraphQL operation and supplies
its inputs. For an ad hoc operation the request parameters are:

- {query} - (_Required_, string): The string representation of the Source Text
  of a GraphQL Document as specified in
  [the Language section of the GraphQL specification](https://spec.graphql.org/draft/#sec-Language).
- {operationName} - (string): The name of the operation to execute. Required
  when the document contains multiple operations, otherwise optional.
- {variables} - (_Optional_, map or list of maps): Values for the variables
  defined by the operation. For [variable batching](#sec-Variable-batching),
  supply a nonempty list with one map per execution.
- {extensions} - (_Optional_, map): This entry is reserved for implementers to
  extend the protocol however they see fit, as specified in
  [the Response section of the GraphQL specification](https://spec.graphql.org/draft/#sec-Response-Format).

The client uses the `Accept` header to tell the server which response formats it
can read. For a single execution the server returns a
[GraphQL result](#sec-Single-result-responses). With
[variable batching](#sec-Variable-batching), the server returns one
[result per variables map](#sec-Batch-responses).

## Example

A client requests a user's name by sending the document and one variables map to
the base endpoint. The document has one operation, so the client can omit
{operationName}.

```example
QUERY /graphql HTTP/1.1
Host: example.org
Content-Type: application/graphql-request+json
Accept: application/graphql-response+json
Content-Length: 96

{"query":"query GetUser($id: ID!) { user(id: $id) { name } }","variables":{"id":"QVBJcy5ndXJ1"}}
```

## POST

A service supporting ad hoc operations MUST accept POST requests containing a
query or mutation with `Content-Type: application/graphql-request+json`. The
base endpoint also supports the
[legacy JSON encoding](#sec-Legacy-JSON-encoding) and MAY accept additional POST
encodings. If the service does not support ad hoc operations, a POST to the base
endpoint MUST return `405 Method Not Allowed` with an `Allow` header listing the
supported methods.

## QUERY

A service supporting ad hoc queries SHOULD support the HTTP QUERY method. When
the base endpoint supports QUERY, it MUST accept
`application/graphql-request+json` and clients SHOULD use QUERY for query
operations.

QUERY has the safe and idempotent semantics defined by
[RFC 10008](https://httpwg.org/specs/rfc10008.html). If an endpoint accepts
QUERY but the selected operation is not a query, the server MUST halt execution
and respond with `422`. If QUERY is unavailable at the target, the server
returns `405` with `Allow`. Reuse of a cached QUERY response must account for
the request content as well as the target URL.

## Legacy GET requests

The GET encoding for ad hoc operations is deprecated. Servers MAY support it at
the base endpoint. Clients SHOULD use it only when it is supported and QUERY is
unavailable. It accepts a single variables map.

For this encoding, the _GraphQL-over-HTTP request_ parameters MUST be provided
in the query component of the request URL, encoded in the
`application/x-www-form-urlencoded` format as specified by the
[WHATWG URLSearchParams class](https://url.spec.whatwg.org/#interface-urlsearchparams).

The {query} parameter MUST be the string representation of the source text of
the document as specified in
[the Language section of the GraphQL specification](https://spec.graphql.org/draft/#sec-Language).

The {operationName} parameter, if present, must be a string.

Each of the {variables} and {extensions} parameters, if present and not the
empty string, MUST be encoded as a JSON string.

The {operationName} parameter, if present and not the empty string, represents
the name of the operation to be executed within the {query} as a string.

Specifying the empty string for optional request parameters is equivalent to not
specifying them at all.

Note: In the final URL all of these parameters will appear in the query
component of the request URL as URL-encoded values due to the WHATWG
URLSearchParams encoding specified above.

Note: By the above, `operationName=null` represents an operation with the name
`"null"` (such as `query null { __typename }`). If a literal `null` is desired,
either omit {operationName} or set it to the empty string.

GET requests MUST NOT be used for executing mutation operations. If the values
of {query} and {operationName} indicate that a mutation operation is to be
executed, the server MUST respond with an appropriate `4xx` status code and halt
execution; status code `405` (Method Not Allowed) is RECOMMENDED. This
restriction is necessary to conform with the long-established semantics of safe
methods within HTTP.

Note: If status code `405` is used then the `Allow` header must be included as
required by [IETF RFC 9110](https://httpwg.org/specs/rfc9110.html#status.405).

### Example

If we wanted to execute the following GraphQL query:

```raw graphql example
query($id: ID!){user(id:$id){name}}
```

With the following query variables:

```raw json example
{"id":"QVBJcy5ndXJ1"}
```

This request could be sent via an HTTP GET as follows:

```url example
https://example.com/graphql?query=query(%24id%3A%20ID!)%7Buser(id%3A%24id)%7Bname%7D%7D&variables=%7B%22id%22%3A%22QVBJcy5ndXJ1%22%7D
```

## Request members

Note: When comparing a _GraphQL-over-HTTP request_ against the term
["request"](https://spec.graphql.org/draft/#request) in the GraphQL
specification you should note the _GraphQL schema_ and "initial value" are not
included in the GraphQL-over-HTTP _request_; they are handled by the _server_
based on the endpoint used.

Note: Be aware that `query` is a misleading parameter name as its value is a
string describing one or more operations, each of which may be a query or
mutation. A better name would have been `document`, but the term `query` is well
established.

Note: Depending on the serialization format used, values of the aforementioned
parameters can be encoded differently but their names and semantics must stay
the same.

Note: An HTTP request that encodes parameters of the same names but of the wrong
type, or that omits required parameters, is not a well-formed _GraphQL-over-HTTP
request_.

Note: So long as it is a string, {query} does not have to parse or validate to
be part of a well-formed _GraphQL-over-HTTP request_.

A server MUST reject a body whose shape does not match its declared media type,
including a top-level array. The following member rules also apply to the
[inputs for a persisted operation](#sec-Persisted-operations).

All other property names are reserved for future expansion. Implementers MUST
NOT add additional properties to the request object; additional information
should instead use other means, for example HTTP headers or an
implementer-scoped entry in the {extensions} object.

Servers receiving a request with additional properties MUST ignore properties
they do not understand.

Specifying `null` for optional request parameters is equivalent to not
specifying them at all.

## Legacy JSON encoding

A base endpoint that accepts requests to execute ad hoc operations MUST continue
to support `application/json` for POST. This deprecated encoding represents the
same request members as a JSON object, with {variables} restricted to a single
map. Servers MUST reject a variables array with this media type.

## Variable batching

:: A request uses _variable batching_ when its {variables} member is a nonempty
array of maps. Each map supplies the variable values for one execution of the
same operation. Clients can use variable batching with either
`application/graphql-request+json` or
`application/graphql-operation-input+json`. A single-element array is a batch.
An omitted {variables} member or a single map requests one ordinary result.

Two [service capabilities](#sec-Service-capabilities) describe variable
batching:

- `graphql.http.query.variableBatching` gives the advertised maximum number of
  variables maps in a batch for a query operation.
- `graphql.http.mutation.variableBatching` gives the corresponding maximum for a
  mutation operation.

Each value MUST be a string of ASCII decimal digits beginning with a digit from
1 to 9. Clients MUST ignore an invalid value for that capability. Clients SHOULD
stay within the advertised limit. A server MAY accept larger batches and MAY
reject a batch within its advertised limit, for example because of its cost or
size. An absent capability makes no claim of support. Clients MUST establish
support for variable batching through service capabilities or out-of-band
configuration before using it.

For example, a client may need the stock of products from several vendors:

```graphql example
query ($vendorId: ID!, $productId: ID!) {
  vendor(id: $vendorId) {
    id
    name
    stock(productId: $productId) {
      count
      nextDeliveryDue
      product {
        id
        name
      }
    }
  }
}
```

To execute the operation once for each vendor and product pair in one HTTP
request, the client could include
`"variables": [{"vendorId":"A","productId":"1"},{"vendorId":"B","productId":"2"}]`
in the request object.

Before executing any entry in a batch, the server MUST check the entire request
shape (including that every array element is a map), resolve the document, apply
the same [document validation rules](#sec-Validation) as for a single execution,
select the operation, and check method, batch support, and response negotiation.
A failure at any of these stages rejects the whole request. A server that does
not support batching for the selected operation MUST reject a variables array
before execution. If the server rejects the batch because of its entry count or
an unsupported combination of inputs, it SHOULD use `422`; if the request body
is too large it SHOULD use `413`.

For an accepted batch the server MUST execute the selected operation
independently for each map, including coercing that entry's variables. A
coercion failure yields a GraphQL request error result for that entry alone. The
server MAY schedule executions in any order, including concurrently. Servers
SHOULD serialize executions of mutations to limit concurrency. Clients MUST NOT
rely on execution order, timing, or atomicity across entries.

Note: Within each execution, GraphQL execution semantics continue to apply.
Servers may share batching mechanisms, such as batch resolvers, across
executions where it is safe to do so.

# Persisted operations

:: A _persisted operation_ is a GraphQL operation defined within a _persisted
document_.

:: A _persisted document_ is a GraphQL
[`ExecutableDocument`](https://spec.graphql.org/draft/#ExecutableDocument)
registered with the service in advance. The server uses the
[document identifier](#sec-Document-identifiers) in the request URL to retrieve
it.

Persisted documents offer several benefits:

- **Smaller requests.** The client sends the document identifier in place of the
  full source text on each request. For large GraphQL documents, this can
  substantially reduce bandwidth usage.
- **Stable operation URLs.** The same operation appears under the same URL in
  logs and traces, making it easier to follow a failing request or measure
  latency per operation. HTTP tooling can also apply per-operation cache
  policies and rate limits without parsing the request body.
- **Optional operation allow-list.** A service can restrict execution to
  operations in documents approved at deployment time by controlling which
  documents are registered and disabling ad hoc execution.

:: A _persisted operation endpoint_ is an endpoint beneath the _base endpoint_
at which a client can request execution of one _persisted operation_. The client
sends the request to `<baseEndpoint>/operation/{documentId}/{operationName}`.
The {documentId} identifies the document. The {operationName} selects the
operation within that document, using `-` for an anonymous operation.

## Registering a document

To use a persisted document, the client must know its identifier and the server
must be able to retrieve the document using that identifier. How they achieve
this is implementation-specific. For example, documents may be registered in a
trusted store at deployment time. A client can obtain server-assigned
identifiers from a deployment manifest. When the service
[advertises the SHA-256 scheme](#sec-Service-capabilities), tooling can instead
hash the document source and construct the URL for each operation directly. For
the compact anonymous query in the
[identifier examples](#sec-SHA-256-hex-document-identifiers), the resulting path
is:

```example
/graphql/operation/sha256:71f7dc5758652baac68e4a10c50be732b741c892ade2883a99358f52b555286b/-
```

Constructing the URL does not register the document. To automate registration,
deployment tooling also needs to know which registration protocol the service
uses and how to access it. That information can be supplied by additional
service capabilities defined by that protocol or by deployment configuration.

## Selecting an operation

To form the endpoint URL, append `operation`, the document identifier, and the
operation name to the base endpoint's path, using a single slash between
segments. For example, `/graphql/operation/123456/GetUser` selects the operation
named `GetUser` in document `123456`. The final segment MUST be the exact
GraphQL operation name, or `-` for an anonymous operation. A single named
operation still requires its name in the URL. For example,
`/graphql/operation/654321/-` selects the anonymous operation in document
`654321`.

When processing an execution request, the server MUST resolve the identifier to
a persisted document and select the operation indicated by the final path
segment from that document. It MUST return `404 Not Found` if the identifier or
selected operation does not exist, including when `-` identifies no anonymous
operation.

The path ending in `/operation` is reserved for future use. A server exposing no
collection there SHOULD return `404` for a GET of that path. Knowledge of an
operation URL does not confer permission to execute it.

## Operation inputs

A persisted operation endpoint MUST accept only
`application/graphql-operation-input+json` as the request media type for POST
and QUERY. Both methods require a nonempty body and an explicit `Content-Type`.
Even when the operation needs no inputs, the client sends `{}` as the body.

The body of an `application/graphql-operation-input+json` request is a UTF-8
JSON object containing the inputs for the operation identified by the URL:

- {variables} is an optional map, or a nonempty list of maps for
  [variable batching](#sec-Variable-batching).
- {extensions} is an optional map with the same meaning as for an
  [ad hoc operation](#sec-Ad-hoc-operations).

The server obtains {query} from the persisted document and {operationName} from
the final path segment. The request body MUST omit both members; the server MUST
reject either member, even if its value matches the URL or is `null`, before
executing the operation. Status code `422` SHOULD be used.

## POST to a persisted operation

A persisted operation endpoint MUST support POST. For example, the following
request invokes a persisted mutation without variables:

```example
POST /graphql/operation/987654/MarkAsRead HTTP/1.1
Host: example.org
Content-Type: application/graphql-operation-input+json
Content-Length: 2
Accept: application/graphql-response+json

{}
```

## QUERY to a persisted operation

An endpoint for a persisted query SHOULD support [QUERY](#sec-QUERY), with the
same method selection and caching rules as for an ad hoc query. For example,
suppose the persisted document identified by `123456` defines a query named
`GetUser` with a required `$id: ID!` variable. The client can request execution
with multiple sets of variables:

```example
QUERY /graphql/operation/123456/GetUser HTTP/1.1
Host: example.org
Content-Length: 29
Content-Type: application/graphql-operation-input+json
Accept: application/graphql-batch-response, application/graphql-response+json

{"variables":[{},{"id":"B"}]}
```

## Document identifiers

:: A _document identifier_ is a string that uniquely identifies a persisted
document within a service.

Note: Even if the selection sets are identical, whitespace changes may change
the locations reported in errors and thus require distinct identifiers.

Within a service, a _document identifier_ MUST NOT be reassigned to different
source text. Identifiers are case-sensitive. Clients MUST use the identifier
characters literally in the path segment. The first character MUST NOT be a
period or colon.

A _document identifier_ must either be a _prefixed document identifier_ or a
_custom document identifier_.

A _document identifier_ must only contain colons (`:`) and characters that are
defined as
[`unreserved` in RFC3986](https://datatracker.ietf.org/doc/html/rfc3986#section-2.3)
(alphanumeric characters (`A-Z`, `a-z`, `0-9`), dashes (`-`), periods (`.`),
underscores (`_`), and tildes (`~`)).

DocumentIdentifier ::

- PrefixedDocumentIdentifier
- CustomDocumentIdentifier

PrefixedDocumentIdentifier ::

- InitialCharacter UnreservedCharacter\* PrefixedDocumentIdentifierContinue+

PrefixedDocumentIdentifierContinue ::

- Colon UnreservedCharacter\*

CustomDocumentIdentifier ::

- InitialCharacter UnreservedCharacter\* [lookahead != Colon]

InitialCharacter ::

- Letter
- Digit
- `-`
- `_`
- `~`

UnreservedCharacter ::

- Letter
- Digit
- `-`
- `.`
- `_`
- `~`

Letter :: one of

- `A` `B` `C` `D` `E` `F` `G` `H` `I` `J` `K` `L` `M`
- `N` `O` `P` `Q` `R` `S` `T` `U` `V` `W` `X` `Y` `Z`
- `a` `b` `c` `d` `e` `f` `g` `h` `i` `j` `k` `l` `m`
- `n` `o` `p` `q` `r` `s` `t` `u` `v` `w` `x` `y` `z`

Digit :: one of

- `0` `1` `2` `3` `4` `5` `6` `7` `8` `9`

Colon :: `:`

### Prefixed document identifiers

:: A _prefixed document identifier_ is a document identifier that contains at
least one colon symbol (`:`). The text before the first colon symbol is called
the {prefix}, and the text after it is called the {payload}. The {prefix}
identifies the method of identification used. Applications may use their own
identification methods by ensuring that the prefix starts `x-`; otherwise, all
prefixes are reserved for standardization. For example,
`x-hive:app~1.0.0~123456` uses a private scheme.

### SHA-256 hex document identifiers

:: A _SHA256 hex document identifier_ is a _prefixed document identifier_ where
{prefix} is `sha256` and {payload} is 64 hexadecimal characters (in lower case).

The payload of a _SHA256 hex document identifier_ must be produced via the
lower-case hexadecimal encoding of the SHA256 hash (as specified in
[RFC4634](https://datatracker.ietf.org/doc/html/rfc4634)) of the Source Text of
the GraphQL Document (as specified in
[the Language section of the GraphQL specification](https://spec.graphql.org/draft/#sec-Language))
encoded using the UTF-8 character set.

A service which supports persisted operations SHOULD support the _SHA256 hex
document identifier_ so clients can derive the identifier from the document
source.

#### Example

The following GraphQL query (with no trailing newline):

```graphql example
query ($id: ID!) {
  user(id: $id) {
    name
  }
}
```

Would have the following _SHA256 hex document identifier_:

```example
sha256:7dba4bd717b41f10434822356a93c32b1fb4907b983e854300ad839f84cdcd6e
```

Whereas the same query with all optional whitespace omitted:

```raw graphql example
query($id:ID!){user(id:$id){name}}
```

Would have this different _SHA256 hex document identifier_:

```example
sha256:71f7dc5758652baac68e4a10c50be732b741c892ade2883a99358f52b555286b
```

A persisted document may contain multiple (named) operations and fragments too;
so the following GraphQL document (with no trailing newline):

```graphql example
query UserName($id: ID!) {
  user(id: $id) {
    name
  }
}

query FriendsNames($id: ID!) {
  user(id: $id) {
    ...User
    friends {
      ...User
    }
  }
}

fragment User on User {
  id
  name
}
```

Would have the following _SHA256 hex document identifier_:

```example
sha256:517c56d2ba0779653b7698881207f749509f331bdaccbe951a82c378bc869556
```

### Custom document identifiers

:: A _custom document identifier_ is a document identifier that contains no
colon symbols (`:`). The meaning of a custom document identifier is
implementation specific.

For example, a service can assign the identifier `123456` to a document when it
is registered. Clients treat this identifier as opaque.

# Response

When a server receives a well-formed _GraphQL-over-HTTP request_, it must return
a well-formed _GraphQL-over-HTTP response_.

:: A _GraphQL-over-HTTP response_ is formed of the encoded _GraphQL result_ or
batch results along with the relevant headers and status code.

:: A _GraphQL result_ describes the result of parsing, validating, and (if
successful) executing the requested operation, and any errors encountered during
the request. If execution occurred then the GraphQL result represents a _GraphQL
execution result_, otherwise (for example, in the case of parse or validation
failure) it represents a _GraphQL request error result_.

A server must comply with
[IETF RFC 9110](https://httpwg.org/specs/rfc9110.html).

Note: Detailing the requirements of HTTP, such as
[requiring support for GET and HEAD verbs](https://httpwg.org/specs/rfc9110.html#method.overview)
is beyond the scope of this specification. Please refer to IETF RFC 9110 for
such requirements.

A server MUST indicate the media type of the response with a `Content-Type`
header, and SHOULD indicate the encoding (e.g.
`application/graphql-response+json; charset=utf-8`).

## Single-result responses

For a single execution, the body of the server's response MUST follow the
requirements for either a _GraphQL execution result_ or a _GraphQL request error
result_, encoded directly in the chosen media type.

A server MUST support responses using the `application/graphql-response+json`
media type. It encodes a GraphQL result as a UTF-8 JSON object with the
following members:

- {data} - (_Optional_, _Nullable_, map): the result of the execution of the
  requested operation if present. That result may be null if execution errors
  prevented the formation of data. Absent when a
  [request error](https://spec.graphql.org/draft/#request-error) happened.
- {errors} - (_Optional_, list): a list of
  [errors](https://spec.graphql.org/draft/#sec-Errors) as specified in the
  GraphQL specification. Present and nonempty if any errors occurred.
- {extensions} - an optional object (map) reserved for implementers to extend
  the protocol however they see fit, as specified in
  [the Response section of the GraphQL specification](https://spec.graphql.org/draft/#sec-Response-Format).

### Example results

A successful response to the
[ad hoc operation example](#sec-Ad-hoc-operations.Example) carries this header:

```headers example
Content-Type: application/graphql-response+json
```

And a body containing {data}:

```json example
{
  "data": {
    "user": {
      "name": "Luke"
    }
  }
}
```

A partial response would also contain {errors}:

```json example
{
  "data": {
    "user": {
      "name": null
    }
  },
  "errors": [
    {
      "message": "An error occurred resolving field 'name'",
      "path": ["user", "name"]
    }
  ]
}
```

If we wanted to send an invalid query:

```raw graphql example
query {
  someInvalidField
}
```

The response would not contain any {data}:

```json example
{
  "errors": [
    {
      "message": "Cannot request 'someInvalidField' on type 'Query'"
    }
  ]
}
```

## Batch responses

Servers supporting variable batching MUST offer two response formats:
`application/graphql-batch-response` delivers one JSON result per line, and
`application/graphql-batch-response+json` encodes the indexed results as a JSON
array. The server MUST choose an acceptable batch representation according to
the client's `Accept` preferences before execution. If neither type is
acceptable, the server MUST reject the batch with `406`. When rejecting a batch
as a whole, a server producing a GraphQL request error result MUST encode it as
`application/graphql-response+json`, even if the client accepted only batch
media types. Clients must inspect the actual response media type.

For an accepted batch the HTTP status MUST be
[`207 Multi-Status`](https://www.rfc-editor.org/rfc/rfc4918.html#section-11.1),
including when all entries succeed or all fail. Both batch representations
encode exactly one result object per variables map, in any order. Each object
contains the members of its GraphQL result and the following required integers:

- {variablesIndex} is the zero-based index of the map in the request's
  {variables} array.
- {statusCode} is the HTTP status code for this result under the
  [single-result status rules](#sec-Status-Codes), as if that entry had been
  requested alone with `application/graphql-response+json`.

The member {requestIndex} is reserved for future use and MUST be omitted. When
decoding either batch representation, clients MUST ignore unrecognized members.
They MUST treat a duplicate, out-of-range, or missing index as an invalid or
incomplete response. Absence of a result after an interrupted response does not
establish that its mutation was never executed.

### application/graphql-batch-response

Encode each result as a single UTF-8 JSON object on its own line, as in
[JSON Lines](https://jsonlines.org/). End each record with LF; clients MUST also
accept CRLF. A server MAY flush spaces, tabs, or carriage returns before the
next object to keep the connection active. Every terminated line MUST contain a
result; a whitespace-only line is invalid. HTTP chunk boundaries have no
significance. For the batch in
[QUERY to a persisted operation](#sec-QUERY-to-a-persisted-operation), the
second result might arrive first:

```example
{"variablesIndex":1,"statusCode":200,"data":{"user":{"name":"B"}}}
{"variablesIndex":0,"statusCode":422,"errors":[{"message":"Variable $id is required."}]}
```

### application/graphql-batch-response+json

Encode the indexed result objects as a top-level UTF-8 JSON array. Servers MAY
write entries as they become available. Clients may also parse the complete body
as one JSON value:

```json example
[
  {
    "variablesIndex": 1,
    "statusCode": 200,
    "data": {
      "user": {
        "name": "B"
      }
    }
  },
  {
    "variablesIndex": 0,
    "statusCode": 422,
    "errors": [
      {
        "message": "Variable $id is required."
      }
    ]
  }
]
```

## Content negotiation

A client MUST indicate the media types that it supports in responses using the
`Accept` HTTP header; this header is specified in
[IETF RFC 9110](https://httpwg.org/specs/rfc9110.html#field.accept).

Note: If a client does not supply the `Accept` header then the server may
respond with an error, or with any content type it chooses (including serving a
valid GraphQL response under a media type of its choosing). To ensure your
client gets something useful, it needs to indicate the media types it supports.

For a single execution the client MUST include
`application/graphql-response+json` in `Accept`. When using variable batching,
it MUST accept at least one batch response media type and SHOULD also accept
`application/graphql-response+json` for a request-wide error.

:: A _legacy client_ is a client that does not support responses using the
`application/graphql-response+json` media type, and thus does not conform to
this specification.

For a single execution, if it is not known that the server supports
`application/graphql-response+json`, the client SHOULD set the `Accept` header
to `application/graphql-response+json, application/json;q=0.9`.

:: A _legacy server_ is a server that does not support responses using the
`application/graphql-response+json` media type, and thus does not conform to
this specification.

For requests using variable batching, apply
[Batch responses](#sec-Batch-responses) instead of the single-result negotiation
rules below.

If an `Accept` header is provided, the server MUST respect the given `Accept`
header and attempt to encode the response in the highest priority media type
listed that is supported by the server.

In alignment with the
[IETF RFC 9110 Content Negotiation](https://httpwg.org/specs/rfc9110.html#content.negotiation),
when the request includes an `Accept` header and no supported media type is
acceptable according to that header, the server MUST either:

1. Respond with a `406 Not Acceptable` status code and stop processing the
   request; OR
1. Disregard the `Accept` header and respond with the server's choice of media
   type.

If the `Accept` header does not indicate support for one of the server's
preferred media types but does indicate support for `application/json`, as may
be the case for a _legacy client_, the request SHOULD be performed following the
requirements of this specification as if the request had specified
`Accept: application/graphql-response+json`, except any response that produces a
`2xx` status code should replace the `Content-Type` header with
`Content-Type: application/json`.

Note: This recommendation uses this specification's full range of HTTP status
codes while maximizing _legacy client_ compatibility for successful and
partially successful requests. HTTP responses could originate from non-GraphQL
intermediary servers and middleware handling failures (HTTP `4xx` and `5xx`), so
clients typically can only rely on a response to be from GraphQL either when it
is successful (HTTP `2xx`) or when it explicitly declares it is a
GraphQL-over-HTTP response (`Content-Type: application/graphql-response+json`).

If the `Accept` header is present but does not indicate support for any of the
server's supported media types or `application/json`, the server SHOULD respond
with `406 Not Acceptable`.

Note: It is unlikely that a client can process a response that does not match
one of the media types it has requested, hence `406 Not Acceptable` being the
recommended response. However, the server authors may know better about the
specific clients consuming their endpoint, thus both approaches are permitted.

## Validation

Validation of a well-formed _GraphQL-over-HTTP request_ SHOULD apply all the
[validation rules](https://spec.graphql.org/draft/#sec-Validation) specified by
the GraphQL specification.

Document validation is independent of the supplied variable values and the
number of variables maps. In accordance with
[GraphQL request validation](https://spec.graphql.org/September2025/#sec-Validating-Requests),
a server MAY skip request-time validation when the unchanged document is known
to have been validated previously. For example, a service may validate a
document at registration and use that result for both single and batched
executions of its persisted operations. The server still coerces the variables
for each execution.

The server MAY, at its discretion, apply additional validation rules.

Note: Examples of additional validation rules the server may apply include depth
limit, complexity limit, etc.

## Execution

Execution of a _GraphQL-over-HTTP request_ follows
[GraphQL's ExecuteRequest()](<https://spec.graphql.org/draft/#ExecuteRequest()>)
algorithm.

## Status Codes

The status rules below apply to a single result, and to each {statusCode} in an
accepted batch. The HTTP status for the accepted batch is `207`.

Clients should process a response using the `application/graphql-response+json`
media type as a well-formed _GraphQL-over-HTTP response_ independent of the HTTP
status code.

Note: With `application/graphql-response+json`, clients know the response is
well-formed and should determine the detailed status of the response from the
response body alone, allowing server authors to adopt more appropriate status
codes without impacting behavior of existing clients. Intermediary servers and
services may use the status code to determine the status of the
_GraphQL-over-HTTP response_ without needing to process the response body; this
is useful in request logs, developer tooling, anomaly and intrusion detection,
metrics and observability, API gateways, and more.

In the case of errors that completely prevent the generation of a well-formed
_GraphQL-over-HTTP response_, the server SHOULD respond with the appropriate
HTTP `4xx` or `5xx` status code depending on the concrete error condition, and
MUST NOT use the `application/graphql-response+json` media type.

If the _GraphQL result_ contains the {data} entry and it is not {null}, then the
server MUST reply with a `2xx` status code.

If the _GraphQL result_ contains the {data} entry and does not contain the
{errors} entry, then the server SHOULD reply with a `200` status code.

Note: There are no circumstances where the GraphQL specification allows a
_GraphQL result_ to have {data} as {null} without {errors} being present.

If the _GraphQL result_ contains both the {data} entry (even if it is {null})
and the {errors} entry, then the server SHOULD reply with a `294` status code.

Note: The result of executing a GraphQL operation may contain partial data as
well as encountered errors. Errors that happen during execution of the GraphQL
operation typically become part of the result, as long as the server is still
able to produce a well-formed _GraphQL-over-HTTP response_. For details of why
status code `294` is recommended, see [Partial success](#sec-Partial-success).
Using `4xx` and `5xx` status codes in this situation is not appropriate: since
no _GraphQL request error_ has occurred it is seen as a "partial response" or
"partial success".

If the _GraphQL result_ does not contain the {data} entry then it represents a
_GraphQL request error result_ and the server MUST reply with an appropriate
`4xx` or `5xx` status code:

- If the failure is due to an issue in the request itself, the appropriate `4xx`
  status code should be used:
  - If a mutation is attempted via the `GET` verb, status code `405` SHOULD be
    used.
  - If QUERY is supported at the target but the selected operation is a
    mutation, status code `422` MUST be used.
  - If the request uses an unsupported HTTP method, status code `405` SHOULD be
    used.
  - If the `Content-Type` of the request is not supported, status code `415`
    SHOULD be used.
  - If none of the media types in the `Accept` header are supported and the
    `Accept` header does not include `application/json`, then status code `406`
    SHOULD be used.
  - If the client did not produce a request within the time that the server was
    prepared to wait, status code `408` SHOULD be used.
  - If the size of the URI was too large, status code `414` SHOULD be used (and
    the client should consider using `QUERY` instead).
  - If the size of the request headers (or any one header) was too large, status
    code `431` SHOULD be used.
  - If the size of the request body was too large, status code `413` SHOULD be
    used.
  - If the JSON body of the request could not be parsed, status code `400`
    SHOULD be used.
  - If the request is not a well-formed _GraphQL-over-HTTP request_, status code
    `422` SHOULD be used.
  - If the GraphQL document in the request cannot be parsed, status code `400`
    SHOULD be used.
  - If the request does not pass GraphQL validation, status code `422` SHOULD be
    used.
  - If the operation to execute cannot be unambiguously determined, status code
    `422` SHOULD be used.
  - If the variable values cannot be coerced to match the operation's variable
    definitions, status code `422` SHOULD be used.
  - If the client is not permitted to issue the GraphQL request, then the server
    SHOULD reply with `401`, `403`, or a similar appropriate status code.
  - If the server cannot process the request due to being a short and stout
    ceramic vessel, status code `418` SHOULD be used.
- When the server is the reason for failure, the appropriate `5xx` status code
  should be used. For example, if the server is not able to execute requests at
  this time due to maintenance or load-shedding, then status code `503` SHOULD
  be used.

Note: The GraphQL specification indicates that the only situation in which the
_GraphQL result_ does not include the {data} entry is one in which the {errors}
entry is populated.

Note: Implementers should be careful to always comply with the HTTP spec, for
example when using status code `405` the `Allow` header MUST be specified, as
required by [RFC 9110](https://httpwg.org/specs/rfc9110.html#status.405).

### Examples

The following examples provide guidance on how to deal with specific error
cases:

**JSON parsing failure**

For example, a POST request body of `NONSENSE` or `{"query":` (note: invalid
JSON).

Requests that the server cannot interpret should result in status code `400`
(Bad Request).

**Invalid parameters**

For example, a POST request body of `{"qeury": "{__typename}"}` (note: typo) or
`{"query": "query Q ($i:Int!) { q(i: $i) }", "variables": [7]}` (note: invalid
shape for `variables`).

A request that does not constitute a well-formed _GraphQL-over-HTTP request_
SHOULD result in status code `422` (Unprocessable Content).

**Document parsing failure**

For example, a POST request body of `{"query": "{"}`.

Requests where the _GraphQL document_ cannot be parsed should result in status
code `400` (Bad Request).

**Document validation failure**

If a request fails _GraphQL validation_, the server SHOULD return a status code
of `422` (Unprocessable Content) without proceeding to GraphQL execution.

**Operation cannot be determined**

If [GetOperation()](<https://spec.graphql.org/draft/#GetOperation()>) raises a
_GraphQL request error_, the server SHOULD NOT execute the request and SHOULD
return a status code of `422` (Unprocessable Content).

**Variable coercion failure**

If
[CoerceVariableValues()](<https://spec.graphql.org/draft/#CoerceVariableValues()>)
raises a _GraphQL request error_, the server SHOULD NOT execute the request and
SHOULD return a status code of `422` (Unprocessable Content).

**Field errors encountered during execution**

If execution produces both {data} and {errors}, the server SHOULD use `294` for
the result, including when a _GraphQL execution error_ is raised during
[GraphQL's ExecuteQuery()](<https://spec.graphql.org/draft/#ExecuteQuery()>) or
[GraphQL's ExecuteMutation()](<https://spec.graphql.org/draft/#ExecuteMutation()>).

<!--
When we add support for subscriptions,
[GraphQL's MapSourceToResponseEvent()](<https://spec.graphql.org/draft/#MapSourceToResponseEvent()>)
should be added to the above.
-->

Note: The GraphQL specification
[differentiates execution errors from request errors](https://spec.graphql.org/draft/#sec-Handling-Field-Errors)
and refers to the situation wherein a _GraphQL execution error_ occurs as a
partial response; it still indicates successful execution.

# Service discovery

A client can ask an endpoint which HTTP methods and request formats it accepts.
At the base endpoint, the client may also find a link to a document describing
features of the service as a whole.

## OPTIONS

A server MUST support OPTIONS at the base endpoint and at each persisted
operation endpoint. A successful OPTIONS response MUST include `Allow` with the
methods supported at the target. Where POST is supported for execution, it MUST
include [`Accept-Post`](https://www.w3.org/TR/ldp/#header-accept-post) with the
request media types accepted for POST. Where QUERY is supported, it MUST include
[`Accept-Query`](https://www.rfc-editor.org/rfc/rfc10008.html#section-3) with
the request media types accepted for QUERY. Advertise QUERY only where the
deployed service, including its intermediaries, supports it and the target
allows query operations. An endpoint for a mutation or subscription MUST NOT
advertise QUERY.

The service's access policy also applies to OPTIONS requests. A service MAY
conceal a private operation with the same `404` it uses for an unknown
operation. Earlier versions of this specification did not require OPTIONS.
Clients MUST use configuration supplied separately, for example at deployment
time, for any information they need but cannot obtain from the service.

## Service capabilities

A service capability describes a feature that clients can use, such as support
for persisted operations. A service MAY publish its capabilities in a JSON
document that clients can retrieve with HTTP GET
(`Content-Type: application/json`). If it does, a successful OPTIONS response at
the base endpoint MUST include a `Link` header identifying the document using
the relation `https://http-spec.graphql.org/rel/capabilities`. The link target
is a URI reference as specified in
[RFC 8288](https://www.rfc-editor.org/rfc/rfc8288.html#section-3.1) and may be
on a different origin. For example:

```headers example
Allow: OPTIONS, POST, QUERY
Accept-Post: application/graphql-request+json, application/json
Accept-Query: application/graphql-request+json
Link: <https://cdn.example.org/capabilities.json>; rel="https://http-spec.graphql.org/rel/capabilities"
```

The document MUST encode the service-wide set of capabilities, including those
contributed by the GraphQL engine, HTTP implementation, and developer
configuration, according to the
[GraphQL service capabilities proposal](https://github.com/graphql/graphql-spec/pull/1208/files/289f6896f25baf22e431f2b9cd97c421d0412765).
Each unique, case-sensitive capability name is a JSON object member name. A
capability declared without a value maps to the JSON boolean `true`. A
capability with a string value maps to that exact JSON string, including the
empty string. Clients MUST ignore capabilities they do not understand. A client
retrieving the document from another origin MUST NOT forward credentials
supplied for the GraphQL endpoint.

```json example
{
  "graphql.fragmentArguments": true,
  "graphql.http.adhocOperations": true,
  "graphql.http.persistedOperations": true,
  "graphql.http.persistedOperations.sha256": true,
  "graphql.http.query.variableBatching": "10",
  "graphql.http.mutation.variableBatching": "5"
}
```

The following service capabilities describe the request forms available:

- `graphql.http.adhocOperations` indicates that the base endpoint accepts
  requests to execute ad hoc operations.
- `graphql.http.persistedOperations` indicates support for the
  [persisted operation endpoints](#sec-Persisted-operations).
- `graphql.http.persistedOperations.sha256` indicates that the service supports
  the [SHA-256 identifier scheme](#sec-SHA-256-hex-document-identifiers) for
  persisted documents.

These capabilities have no string value and are represented by `true`. They
describe the service without listing individual operations.
[Variable batching](#sec-Variable-batching) defines the batching capabilities.

# Media types

The GraphQL specification allows for many
[serialization formats to be implemented](https://spec.graphql.org/draft/#sec-Serialization-Format).
Servers and clients MUST support JSON and MAY support other, additional
serialization formats.

Note: Allowing other media types, particularly on requests, can be insecure.

The following are the officially recognized GraphQL media types:

| Name                                       | Description                                                                   |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| `application/graphql-request+json`         | [Request for an ad hoc operation](#sec-Ad-hoc-operations)                     |
| `application/graphql-operation-input+json` | [Inputs for a persisted operation](#sec-Operation-inputs)                     |
| `application/json`                         | [Legacy request for an ad hoc operation](#sec-Legacy-JSON-encoding)           |
| `application/graphql-response+json`        | [Single GraphQL result](#sec-Single-result-responses)                         |
| `application/graphql-batch-response`       | [Newline-delimited batch results](#sec-application-graphql-batch-response)    |
| `application/graphql-batch-response+json`  | [Batch results in a JSON array](#sec-application-graphql-batch-response-json) |

If the media type in a `Content-Type` or `Accept` header does not include
encoding information and matches one of the officially recognized GraphQL media
types, then `utf-8` MUST be assumed (e.g. for header
`Content-Type: application/graphql-response+json`, UTF-8 encoding would be
assumed).

# Non-normative notes

This section of the specification is non-normative, even where the words and
phrases specified in [IETF RFC 2119](https://tools.ietf.org/html/rfc2119) are
used.

## Partial success

The result of executing a GraphQL operation may contain partial data as well as
encountered errors. Errors that happen during execution of the GraphQL operation
typically become part of the result, as long as the server is still able to
produce a well-formed _GraphQL-over-HTTP response_.

Using `4xx` and `5xx` status codes when {data} is present and non-null is not
appropriate; since no _GraphQL request error_ has occurred it is seen as a
"partial response" or "partial success".

There's currently not an approved official HTTP status code to use for a
"partial success". Contenders include `203 Non-Authoritative information` (which
indicates the response has been transformed), `206 Partial Content` (which
requires the `Range` header), and WebDAV's status code `207 Multi-Status` (which
"provides status for multiple _independent_ operations"). None of those quite
fit a single GraphQL execution, so we recommend using the custom code
`294 Partial Success`. Since we are defining the code ourselves, rather than the
IETF, we only recommend its usage alongside the
`application/graphql-response+json` media type which makes the meaning explicit.

Note: This status code is not to help clients, who should ignore the status code
of a response when receiving the `application/graphql-response+json` media type,
but allows servers to indicate partial success such that intermediaries that do
not implement this specification may still track the not-fully-successful
request (for example, for observability).

[IETF RFC 9110](https://httpwg.org/specs/rfc9110.html) requires HTTP clients
that do not recognize a status code to treat it as equivalent to the `x00`
status code of its class. Therefore, although it is not yet registered with
IANA, HTTP clients that don't explicitly recognize status code
`294 Partial Success` must treat it as equivalent to `200 OK` (notwithstanding
that `294` does not appear in the list of status codes that are
[heuristically cacheable](https://httpwg.org/specs/rfc9110.html#overview.of.status.codes)).

Note: Infrastructure may apply specific behaviors based on a fixed list of
status codes; because `294` is unlikely to appear in such lists by default,
`294` might be handled differently from `200`. Implementers should verify that
clients, servers, and intermediaries behave as intended for every status code in
use, including `294`, particularly with respect to caching and header handling.

## Security

This specification focuses solely on the intersection of GraphQL and HTTP.
General concerns of either technology, including security concerns, are out of
scope, except where their interaction introduces additional considerations.

### HTTP

Implementers are expected to have a solid understanding of the security
implications of exposing a service over HTTP, and are responsible for
implementing relevant mitigations and solutions. This specification will not
repeat standard HTTP best practices such as not using `GET` for requests with
side effects, safe logging of requests without revealing sensitive information,
ensuring all connections are encrypted via HTTPS, placing limits on the length
of incoming data, implementing rate limits, authorization and authentication
security, request tracing, intrusion detection, and so on.

An OPTIONS response describes the target's methods; browser access still depends
on the service's CORS policy. For authorized cross-origin browser discovery,
expose the discovery headers (`Allow`, `Accept-Post`, `Accept-Query`, and
`Link`) via `Access-Control-Expose-Headers` as appropriate. A cross-origin
capabilities document also needs its own CORS policy for browser access.
Configure access and caching of capability documents according to their intended
audience.

Account for every execution in a batch when enforcing cost, rate, and
concurrency limits. A single HTTP request may execute many mutations.

### GraphQL

Implementers are further expected to have a solid understanding of the security
implications of running a GraphQL service and are responsible for implementing
relevant mitigations and solutions there. For example, they may: limit the size
and token count of GraphQL documents; ensure document validity; limit the number
of errors a response may return; limit information revealed via errors; enforce
validation and execution timeouts and pagination limits; implement query depth
and complexity limits; implement authentication and authorization; apply rate
limits to critical logic; and so on.

### Exercise caution

Where this specification leaves flexibility for the implementer, the implementer
should be very cautious when exercising this freedom. Implementers must make
themselves aware of and account for the security implications of their choices;
while many alternative choices can be secured, securing them is outside of the
scope of this specification.

For example, this specification allows alternative media types to be used to
encode the request body; however, media types such as `multipart/form-data` or
`application/x-www-form-urlencoded` may result in the request being treated by a
browser as a "simple request", which does not require a "preflight", thereby
opening the server up to Cross-Site Request Forgery (CSRF/XSRF) attacks. The
GraphQL JSON request media types require a "preflight" check when issued
cross-domain. See
[CORS protocol](https://fetch.spec.whatwg.org/#http-cors-protocol) in the WHATWG
Fetch spec for more details on this.

Note: One approach used by the community to mitigate CSRF risks is to ensure a
request is not "simple" by requiring a custom header—such as
`GraphQL-Require-Preflight`—is included. The presence of a custom header forces
browsers to enact a "preflight" check, thereby adding an additional layer of
security. (This is not a standard header, and many alternative headers could
serve the same purpose. This is presented merely as an example of a pattern seen
in the community.)

Further extending this example, using `multipart/form-data` may allow large
values to be referenced multiple times in a GraphQL operation, potentially
causing the GraphQL service to process a much larger GraphQL request than the
HTTP request size would suggest.

### Other resources

For more detailed security considerations, please refer to
[IETF RFC 9110](https://httpwg.org/specs/rfc9110.html),
[IETF RFC 6454](https://tools.ietf.org/html/rfc6454), other relevant RFCs, and
other resources such as [OWASP](https://owasp.org).

## Future compatibility

Supporting formats not described by this specification may have potential
conflicts with future versions of this specification as ongoing development aims
to standardize and ensure the security and interoperability of GraphQL over HTTP
while accounting for its growing feature set. For this reason, it is recommended
to adhere to the officially recognized formats outlined here.
