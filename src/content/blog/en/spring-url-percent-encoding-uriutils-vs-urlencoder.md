---
title: 'URL Percent-Encoding in Spring: Why UriComponentsBuilder, URLEncoder, and UriUtils Behave Differently'
description: 'Feed the same value to three tools and you get three different URLs, because there were two URL encoding standards. Measured on Spring 6.2 and Java 25, with the one choice that survives whichever decoder the receiver uses.'
pubDate: '2026-12-25T17:15:00+09:00'
updatedDate: '2026-12-25T17:15:00+09:00'
category: tech
subcategory: 'Spring'
tags: ['url-encoding', 'percent-encoding', 'uriutils', 'urlencoder', 'uricomponentsbuilder', 'rfc-3986', 'rest-client', 'spring', 'java']
---

## What happens when a query parameter value contains `+`

This happened to me on a server-to-server API call. I built the URL with `UriComponentsBuilder`, Spring's standard tool, and the receiving side logged the `+` as **a space**.

At first I assumed I had forgotten to encode something. But when I followed the source, `UriComponentsBuilder` was working correctly. It follows RFC 3986 faithfully, and that is exactly why it left the `+` alone.

The receiver was decoding with a different standard. That standard is `application/x-www-form-urlencoded`, usually called form encoding, defined in 1995 by the HTML 2.0 specification, [RFC 1866](https://www.rfc-editor.org/rfc/rfc1866.txt). It reached the web ten years before RFC 3986, the current URI standard.

This post is what I worked out while choosing between `UriComponentsBuilder`, `java.net.URLEncoder`, and `UriUtils`. All results come from running the code on Spring 6.2.8 and Java 25.

## What URL percent-encoding is

A URL is a string with structure. A handful of characters do the job of dividing it up.

```text
https://api.example.com/search?q=spring&page=2#top
```

| Character | Role |
|---|---|
| `/` | Separates path segments |
| `?` | Starts the query |
| `&` | Separates parameters |
| `=` | Separates a key from its value |
| `#` | Starts the fragment |

Because these characters decide the structure, a value that contains one of them breaks the structure of the URL.

```text
Search term: a=1&b=2

Appended as is    ?q=a=1&b=2          splits into two parameters, q=a=1 and b=2
Encoded           ?q=a%3D1%26b%3D2     arrives intact as the single value of q
```

Percent-encoding solves this. Each character is converted to its UTF-8 bytes, and each byte is written as `%` followed by two hexadecimal digits. `=` becomes `%3D`, `&` becomes `%26`, and a space becomes `%20`. Structural characters and characters inside a value no longer get mixed up.

That much is simple. The difficulty is the next question.

> **Which characters have to be encoded?**

Tools give different answers. Some encode `+` and some leave it alone, and each has a reason. This post is about what those reasons are and which tool to pick as a result.

## There were two URL encoding standards

This behavior is not a Spring bug. URL encoding had two different standards, and both are still in use.

| Date | Standard | What matters for this post |
|---|---|---|
| 1994-12 | [RFC 1738](https://www.rfc-editor.org/rfc/rfc1738.txt) | The first URL standard. Classifies `~` as unsafe and requires it to be encoded |
| 1995-11 | [RFC 1866](https://www.rfc-editor.org/rfc/rfc1866.txt) | HTML 2.0. Introduces `application/x-www-form-urlencoded`. **Replaces a space with `+`** and follows the RFC 1738 rules for every other character |
| 1998-08 | [RFC 2396](https://www.rfc-editor.org/rfc/rfc2396.txt) | Generic URI syntax. `~` is promoted to unreserved. A space is written only as `%20`, and there is no rule that reads `+` as a space |
| 2005-01 | [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.txt) | The current URI standard. `+` is a sub-delim, so it is legal in a query |

The table mixes "URL" and "URI", and for this post you can read them as the same thing. URI is the broader name, and a URL is a URI that identifies a location. From RFC 2396 on, the standards cover URL syntax under the name URI.

What matters here is the order. Form encoding reached the web ten years before RFC 3986, the current standard.

A form field is an input inside an HTML `<form>`. Type `spring boot` into `<input name="q">` and submit, and the browser turns the field's name and value into `q=spring+boot`. That conversion rule is form encoding, and RFC 1866 states it like this.

> The form field names and values are escaped: space characters are replaced by `+', and then reserved characters are escaped as per [URL]
>
> — RFC 1866, 8.2.1. The form-urlencoded Media Type

HTML forms started using this in 1995, and for the next ten years web servers and frameworks implemented it as the default behavior of their query string parsers. RFC 3986 arrived in 2005. Today the standard on paper is RFC 3986, but the de facto standard for reading a query string is form encoding. That is not because old implementations linger. The [WHATWG URL Standard](https://url.spec.whatwg.org/#application/x-www-form-urlencoded) still defines form encoding separately, and the browser's `URLSearchParams`, the servlet API's `getParameter`, PHP's `$_GET`, and Python's `parse_qs` all read `+` as a space.

That produces a paradox. The tool that follows the current standard, RFC 3986, most faithfully is the one that sometimes breaks in practice.

### How RFC 3986 classifies characters

RFC 3986 sorts the characters used in a URL into a few classes. Once you know them, the differences between the tools explain themselves. Below, a **component** is one of the large parts of a URL: `scheme`, `authority` (host and port), `path`, `query`, and `fragment`. A **segment** is a smaller unit, one of the pieces you get by splitting the `path` component on `/`. `/files/2026/report.pdf` is one `path` component with three segments (`files`, `2026`, `report.pdf`).

| Class | Characters | Meaning |
|---|---|---|
| `unreserved` | `A-Z` `a-z` `0-9` `-` `.` `_` `~` | Safe anywhere. There is no reason to encode them |
| `gen-delims` | `:` `/` `?` `#` `[` `]` `@` | Delimiters between components |
| `sub-delims` | `!` `$` `&` `'` `(` `)` `*` `+` `,` `;` `=` | Reserved so they can act as delimiters **inside** a component. `&` and `=`, which separate parameters inside a query, are the example |
| `reserved` | `gen-delims` + `sub-delims` | The collective name for every character reserved as a delimiter |
| `pchar` | `unreserved` + `%XX` + `sub-delims` + `:` + `@` | Characters allowed in a single path segment. The `p` in `pchar` stands for path |
| `query` | `pchar` + `/` + `?` | Characters allowed in a query string |

Of the seven `gen-delims`, only `:` and `@` are part of `pchar`. Inside a path segment those two do not divide any structure.

Reserved does not mean "must be encoded". It means "reserved so it can be used as a delimiter". The same character can be a delimiter in one place and part of a value in another.

`pchar` and `query` are sets that define which characters may appear where. They are easiest to follow against a real URL.

```text
https://example.com/files/2026/report.pdf?tag=a+b&sort=date
```

| Part | Set that applies |
|---|---|
| `files`, `2026`, `report.pdf` | Each is one **path segment**. The characters allowed inside a segment are `pchar` |
| `tag=a+b&sort=date` | The whole **query**. The allowed set is `pchar` plus `/` and `?` |

The difference between the two sets shows why the rules look the way they do.

- **Why `pchar` has no `/`**: `/` separates segments. Put one *inside* a segment and you get an extra segment, so it cannot appear there. A file name that needs a `/` has to encode it as `%2F`.
- **Why `query` is wider than `pchar`**: inside a query, `/` and `?` no longer have a structural meaning. `?q=a/b?c` is a legal URL.

This is where the problem in this post comes from. `+` belongs to `sub-delims`, `sub-delims` is part of `pchar`, and `query` allows `pchar`. So a raw `+` in a query is perfectly legal as far as RFC 3986 is concerned.

Encoders still treat `+` differently. What differs is not what an encoder is capable of but the point at which it receives the characters. Call the step that joins keys and values with delimiters such as `?`, `&`, and `=` into one URL string **assembly**. An encoder can step in before assembly or after it.

- **Before assembly, an encoder that receives only a value.** It takes a single value as a method argument, as in `UriUtils.encode("a+b", UTF_8)`. It knows every character it received is part of the value, so it can safely encode every reserved character, `+` and `&` included. `UriUtils.encode` is this kind.
- **After assembly, an encoder that receives a finished string.** It receives `?q=a+b&page=2`, keys and delimiters attached. From the string alone it cannot tell whether an `&` is a delimiter between parameters or a character that was inside a value. The information "the value runs from here to here" is lost at the moment of assembly. Encoding every reserved character would destroy the delimiters too. So this encoder encodes only the characters that can never appear in that position. `+` can appear in a query, so it stays.

One method takes a single value as its argument and still applies the second policy: `UriUtils.encodeQueryParam(value, UTF_8)`. By its name it looks like exactly the right tool for a query value, yet it lets `+` through. It comes back as a trap in the conclusion.

The `+` that survives this way leads to the incident in the introduction. Read under RFC 3986, a `+` is just the character `+`. A receiver that decodes with the form encoding rules (RFC 1866) reads the same `+` as a space. Sender and receiver both followed their own standard, and the value still arrives changed.

### A space is in none of the classes

Look at the classes again and one thing is missing: the space. It does not appear anywhere in the RFC 3986 grammar. In other words, **a space is a character that cannot be used in a URL**.

RFC 3986 also uses the space as its example of a character that needs percent-encoding.

> A percent-encoding mechanism is used to represent a data octet in a component when that octet's corresponding character is **outside the allowed set** (...) For example, "%20" is the percent-encoding for the binary octet "00100000" (ABNF: %x20), which in US-ASCII corresponds to the space character (SP).
>
> — RFC 3986, 2.1. Percent-Encoding

Where the number in `%20` comes from is easy to trace. The US-ASCII code of a space is 32 in decimal. Written as one byte that is `00100000` in binary and `20` in hexadecimal. Percent-encoding writes a byte as `%` followed by two hexadecimal digits, so a space becomes `%20`. In the same way `=` is 61 (hex `3D`), giving `%3D`, and `&` is 38 (hex `26`), giving `%26`.

This difference explains the whole measurement table in the next section.

| Character | Position in RFC 3986 | Obligation to encode | Result |
|---|---|---|---|
| Space | **Outside** the allowed set | Must be encoded | Every tool encodes it (`%20` in the RFC family, `+` in the form family) |
| `+` | `sub-delims`, **inside** the allowed set | None | Depends on each tool's policy |

There is no choice about the space, so every tool does the same thing. `+` is different. Nothing requires it to be encoded, so each tool chooses for itself. Why the three tools behave differently comes down to this.

## How the three tools differ

These results were measured on Spring Framework 6.2.8 and OpenJDK 25.0.5 Temurin. The inputs `a+b c` and `a+b&c d` each contain one space. Space handling is the heart of this post, so I mixed it in on purpose.

| Input | `URLEncoder` | `UriUtils.encode` | `UriUtils.encodeQueryParam` | `UriComponentsBuilder` literal | `UriComponentsBuilder` variable |
|---|---|---|---|---|---|
| Standard followed | Form encoding (RFC 1866) | RFC 3986 | RFC 3986 | RFC 3986 | RFC 3986 |
| `+` | `%2B` | `%2B` | `+` | `+` | `%2B` |
| Space | `+` | `%20` | `%20` | `%20` | `%20` |
| `a+b c` | `a%2Bb+c` | `a%2Bb%20c` | `a+b%20c` | `a+b%20c` | `a%2Bb%20c` |
| `a+b&c d` | `a%2Bb%26c+d` | `a%2Bb%26c%20d` | `a+b%26c%20d` | `a+b%26c%20d` | `a%2Bb%26c%20d` |
| `%20` | `%2520` | `%2520` | `%2520` | `%2520` | `%2520` |
| `~` | `%7E` | `~` | `~` | `~` | `~` |
| `*` | `*` | `%2A` | `*` | `*` | `%2A` |
| `;` | `%3B` | `%3B` | `;` | `;` | `%3B` |
| `=` | `%3D` | `%3D` | `%3D` | `%3D` | `%3D` |
| `한글` (non-ASCII) | `%ED%95%9C%EA%B8%80` | Same | Same | Same | Same |

The last two columns are the two ways of giving a value to `UriComponentsBuilder`. A **literal** is a value written in as is, as in `queryParam("foo", "a+b c")`. A **variable** reserves a slot with `queryParam("foo", "{v}")` and fills it later with `buildAndExpand("a+b c")`. The order of operations inside differs.

```text
Literal    queryParam("foo", "a+b c") → encode()
           1. Join the value first        foo=a+b c
           2. Encode the joined result    foo=a+b%20c       only the space, illegal in a query, changes; '+' passes

Variable   queryParam("foo", "{v}") → encode() → buildAndExpand("a+b c")
           1. Encode the value alone      a+b c → a%2Bb%20c   it is a value, so everything including '+'
           2. Then join                   foo=a%2Bb%20c
```

The literal is the after-assembly encoder from the previous section, and the variable is the before-assembly one. This is easy to get backwards, because passing the value straight to the method looks like the more direct way to hand over a value. Spring merges a value passed that way into the URL immediately.

What the table shows at a glance:

- `URLEncoder` turns `+` into `%2B`, but it turns a space into `+`.
- Only `UriUtils.encode` produces both `+` → `%2B` and space → `%20`.
- `UriUtils.encodeQueryParam` and a `UriComponentsBuilder` literal leave `+` as is.
- With the same `UriComponentsBuilder`, passing the value as a variable produces `%2B`. That asymmetry gets its own section below.
- `URLEncoder` leaves `*` alone and `UriUtils.encode` turns it into `%2A`. That is a counterexample to the common belief that `URLEncoder` is the most conservative. Unlike `+`, though, `*` does not break the round trip. No decoder reads `*` as another character, and `%2A` comes back as `*` in both, so it only shows a difference in encoding range.
- `~` is the reverse: only `URLEncoder` turns it into `%7E`. The round trip survives here too. `~` and `%7E` both come back as `~` in either decoder.
- Given `%20`, every tool produces `%2520`. No tool protects you from double encoding.

### The criterion is the round trip

To say which side is right, you have to check whether the receiver recovers the original. I encoded the same value both ways and decoded each result with both kinds of decoder.

| Encoder | Result | `URLDecoder` (form encoding, RFC 1866) | `UriUtils.decode` (RFC 3986) |
|---|---|---|---|
| `URLEncoder` | `a%2Bb+c` | `a+b c` recovered | `a+b+c` **broken** |
| `UriUtils.encode` | `a%2Bb%20c` | `a+b c` recovered | `a+b c` recovered |

The output of `URLEncoder` returns to the original only when the receiver is a form decoder. Send it to a peer that uses an RFC 3986 decoder and the space arrives as `+`.

The output of `UriUtils.encode` is recovered by both. `%2B` and `%20` are representations the two standards interpret the same way. Writing a space as `+`, or leaving a `+` raw, is where the interpretations split. Percent-encoded octets never split.

## Why they behave differently

The tools differ because they implement different standards, or apply the same standard over a different range.

This is a story about encoders. A decoder only has to turn `%XX` back into bytes and leave every other character alone, so the two standards ask for practically the same behavior. They split on a single character: the form decoder reads `+` as a space. Receivers therefore come in just two kinds, and if the sender percent-encodes both `+` and the space, the same value comes out whichever kind receives it.

| Tool | Standard followed | Encoding range |
|---|---|---|
| [`URLEncoder`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URLEncoder.html) | Form encoding, `x-www-form-urlencoded` (RFC 1866) | Everything except alphanumerics and `.` `-` `*` `_`. A space becomes `+` |
| [`UriUtils.encode`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/UriUtils.html) | RFC 3986 | Everything except **unreserved** |
| `UriUtils.encodeQueryParam` | RFC 3986 | Only characters not allowed in a query (plus `=` and `&`) |
| [`UriComponentsBuilder`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/UriComponentsBuilder.html) | RFC 3986 | Only characters not allowed in each component. URI variables are the exception |

The key point is that `URLEncoder` is not an implementation of RFC 3986. As its Javadoc says, the class implements the HTML form standard. A space becomes `+`, and it cannot be used for the path part of a URL, where `+` is just `+`.

The Spring tools all follow RFC 3986 but over different ranges. The [`HierarchicalUriComponents.Type`](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/util/HierarchicalUriComponents.java) enum defines the allowed characters per component.

```java
QUERY_PARAM {
    @Override
    public boolean isAllowed(int c) {
        if ('=' == c || '&' == c) {
            return false;
        }
        else {
            return (isPchar(c) || '/' == c || '?' == c);
        }
    }
},
// ...
URI {
    @Override
    public boolean isAllowed(int c) {
        return isUnreserved(c);
    }
};
```

`QUERY_PARAM` blocks only `=` and `&`, which would break parameter boundaries, and leaves the rest to `isPchar`. `+` is a sub-delim, so it passes. The `URI` type allows only unreserved characters. `UriUtils.encode` uses this `URI` type, which makes it the strictest of the three tools.

## The two asymmetries of UriComponentsBuilder

`UriComponentsBuilder` is especially confusing because the same value produces different results depending on where and how it goes in.

### 1. Literal or URI variable

```java
String value = "a+b c";

// (1) put the value in as a literal, then encode()
UriComponentsBuilder.fromUriString("https://example.com/api")
        .queryParam("foo", value)
        .encode()
        .build()
        .toUriString();
// -> ...?foo=a+b%20c       '+' unchanged

// (2) pass the value as a URI variable, then encode()
UriComponentsBuilder.fromUriString("https://example.com/api")
        .queryParam("foo", "{v}")
        .encode()
        .buildAndExpand(value)
        .toUriString();
// -> ...?foo=a%2Bb%20c     '+' -> %2B
```

Same value, same `encode()` call, different result. This is documented design. The Javadoc of `UriComponentsBuilder.encode()` says so directly.

> each URI component is encoded by replacing non-ASCII and illegal (within the URI component type) characters with escaped octets. **However URI variables are encoded more strictly, by also escaping characters with reserved meaning.**

`+` is reserved (a sub-delim). So it is encoded in a value passed as a URI variable and not encoded in a literal written into the template.

As described above, a **literal** is everything in a URI template other than placeholders such as `{v}`: the part the developer wrote out character for character. The template that code (2) builds is `https://example.com/api?foo={v}`, where `{v}` is the only variable and everything before it is literal. Code (1) has no placeholder, so the whole of `https://example.com/api?foo=a+b c`, value included, is literal.

The same query position gets two standards because Spring treats the two as different kinds of input. A template literal is part of a URL the developer wrote. The developer may have written delimiters on purpose, as in `foo=a&bar=b`, so Spring checks only whether a character is unusable in that component. For a query parameter value the standard is `Type.QUERY_PARAM`, where `+` is legal, so it stays. A URI variable is data that arrives from outside to fill one slot. Spring cannot know whether a `+` in it was meant to be read as a delimiter, so it blocks every character that could affect the structure. The standard it uses for that is `Type.URI`, which keeps only unreserved characters. **A literal is text the developer wrote knowingly, and a variable is data whose contents are unknown.** Spring trusts the first as written and does not trust the second.

That standard is fixed in the one line where `encode()` prepares the encoder for variables.

```java
// HierarchicalUriComponents.encodeTemplate
this.variableEncoder = value -> encodeUriComponent(value, charset, Type.URI);
```

Variables get `Type.URI`. It is the same standard `UriUtils.encode` uses, the strictest one, keeping only unreserved characters. Literals are encoded by component type and variables by `Type.URI`. The first asymmetry comes from this one line.

Rossen Stoyanchev, who leads Spring's web modules, gave the same explanation when closing a related issue ([#23148](https://github.com/spring-projects/spring-framework/issues/23148)): only URI variables are strongly encoded, including all reserved characters, while the literal parts of the template are only checked for the characters allowed per component.

To be treated as a variable, a value has to go through a `{v}` placeholder. The trap is that `queryParam("foo", value)` looks like code that "passes a value". To Spring, that value is part of the URI template's literal text.

Where `encode()` is called creates the same trap.

```java
builder.buildAndExpand(value).encode();   // expands the variable first -> '+' unchanged
builder.encode().buildAndExpand(value);   // encodes first -> '+' -> %2B
```

Calling `encode()` first does not encode a value that has not arrived yet. The value only arrives in `buildAndExpand()`. `encode()` just prepares for that moment.

1. **`encode()`** encodes the literal text that is already written. It also stores a function (a lambda) meaning "when a value arrives later, encode it with `Type.URI`" in the `variableEncoder` field. The line shown above, `this.variableEncoder = value -> encodeUriComponent(value, charset, Type.URI);`, is what does this.
2. **`buildAndExpand(value)`** is where the value arrives. It takes out the stored function, encodes the value with it, and puts the encoded value into the `{v}` slot to finish assembly.

This is the code for step 2.

```java
// the method buildAndExpand() calls
protected HierarchicalUriComponents expandInternal(UriTemplateVariables uriVariables) {
    PathComponent pathTo = this.path.expand(uriVariables, this.variableEncoder);    // applies the stored encoder to the value
    MultiValueMap<String, String> queryParamsTo = expandQueryParams(uriVariables);  // uses the same variableEncoder inside
    // ...
}
```

Reverse the order and the value arrives while no function has been stored. Call `buildAndExpand()` first and the value is dropped raw into the `{v}` slot and becomes part of the string. The `encode()` that follows receives a finished string, cannot tell where the value was, and has only the component rules to apply (`Type.QUERY_PARAM` for a query). `+` is legal there, so it survives. It is the same assembly story as before.

### 2. Path or query

In the second asymmetry, the same character is handled differently depending on the component.

| Input | path (literal) | path (variable) | query (literal) | query (variable) |
|---|---|---|---|---|
| `+` | `/+` | `/%2B` | `+` | `%2B` |
| `&` | `/&` | `/%26` | `%26` | `%26` |
| `=` | `/=` | `/%3D` | `%3D` | `%3D` |
| `?` | `/%3F` | `/%3F` | `?` | `%3F` |
| `/` | `/` | `/%2F` | `/` | `%2F` |
| `;` | `/;` | `/%3B` | `;` | `%3B` |

`?` becomes `%3F` in a path but passes in a query. `&` and `=` are the exact opposite. Each component has different characters that break its structure, so the behavior is consistent with the standard, but for the person using it the table is impossible to memorize.

Look at the `/` row in particular. A `/` put in as a value is not encoded and becomes a path separator. The result is nastier than it sounds. Append it with `path("/" + value)` and the slashes double into `//`, which `UriComponentsBuilder` collapses into one (`getSanitizedPath`). So the `/` you put in disappears from the result altogether. If the value was `a/b`, one segment becomes two. External input that goes into a path must be passed as a URI variable or through `UriUtils.encodePathSegment`. Both turn `/` into `%2F`.

## The default depends on the HTTP client

There is one more layer. Spring's HTTP clients use `DefaultUriBuilderFactory` internally, and the default mode differs per client. I started a local HTTP server, sent the same value, and printed the raw query the server received.

| Client | Default [`EncodingMode`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/DefaultUriBuilderFactory.EncodingMode.html) | What the server received (input `a+b c`) |
|---|---|---|
| [`RestClient`](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html#rest-restclient) | `TEMPLATE_AND_VALUES` | `foo=a%2Bb%20c` |
| `WebClient` | `TEMPLATE_AND_VALUES` | `foo=a%2Bb%20c` |
| `RestTemplate` | `URI_COMPONENT` | `foo=a+b%20c` **broken** |

The `+` in the `RestTemplate` row is the `+` from the input, sent unchanged. The space became `%20`. It is not a space that turned into `+`.

The mode names are easy to confuse. `EncodingMode.URI_COMPONENT` only sounds like the strict `Type.URI` from earlier and is in fact the loose one. It expands variables first and then encodes the finished string by component rules only. That is the `buildAndExpand().encode()` order from the previous section. The Javadoc pins down the scope.

> Expand URI variables first, and then encode the resulting URI component values, replacing *only* non-ASCII and illegal (within a given URI component type) characters, **but not characters with reserved meaning.**
>
> — `DefaultUriBuilderFactory.EncodingMode.URI_COMPONENT`

The variable is encoded after it has stopped being a variable, so `+` survives because it is reserved. `TEMPLATE_AND_VALUES` is the opposite. It encodes the template first and encodes each variable separately with `Type.URI` when it is expanded. That is the `encode().buildAndExpand()` order.

```java
restClient.get().uri(base + "/api?foo={v}", "a+b c").retrieve().body(String.class);
// server received: foo=a%2Bb%20c
```

`RestClient` and `WebClient` use `TEMPLATE_AND_VALUES`, the class default of `DefaultUriBuilderFactory`, as is. As long as you pass the template and the variables separately, you can ignore the asymmetry from the previous section. Strict encoding is applied to variables automatically.

Only `RestTemplate` differs. Its constructor overrides the mode to `URI_COMPONENT` for backward compatibility, so `+` goes out unchanged even when you pass the template and variables correctly. The comment says as much.

```java
// RestTemplate
private static DefaultUriBuilderFactory initUriTemplateHandler() {
    DefaultUriBuilderFactory uriFactory = new DefaultUriBuilderFactory();
    uriFactory.setEncodingMode(EncodingMode.URI_COMPONENT);  // for backwards compatibility..
    return uriFactory;
}
```

Backward compatibility here does not mean compatibility with form encoding (RFC 1866). It means compatibility with the URLs earlier versions of `RestTemplate` sent. `TEMPLATE_AND_VALUES` was added in 5.0.8, and `RestTemplate` is a much older class. Changing the default mode would change the bytes of outgoing URLs without a single line of application code changing. Any receiver that computes a signature over the URL or compares the string exactly would break on upgrade day. So Spring kept the old behavior as the default and only noted in the Javadoc, "As of 5.0.8, prefer using TEMPLATE_AND_VALUES".

If you hit this in legacy code, change the mode with `setUriTemplateHandler` or move to `RestClient`.

## Conclusion: UriUtils.encode(), and the trap in the same class

To sum up, when you encode a value yourself, the choice is `UriUtils.encode(value, UTF_8)`. It turns `+` into `%2B` and a space into `%20`, so the original is recovered whichever decoder the receiver uses.

There is one easy mistake, though. Every other method in the same class allows a wider range.

| `UriUtils` method | `Type` used | Input `a+b c` | Input `*` | Input `;` |
|---|---|---|---|---|
| `encode` | `URI` | `a%2Bb%20c` | `%2A` | `%3B` |
| `encodePath` | `PATH` | `a+b%20c` | `*` | `;` |
| `encodePathSegment` | `PATH_SEGMENT` | `a+b%20c` | `*` | `;` |
| `encodeQueryParam` | `QUERY_PARAM` | `a+b%20c` | `*` | `;` |
| `encodeFragment` | `FRAGMENT` | `a+b%20c` | `*` | `;` |

`UriUtils` helpfully offers a method per component. To encode a query parameter value, reaching for `encodeQueryParam` is the natural move. That choice is the trap. `encodeQueryParam` uses `Type.QUERY_PARAM`, so it lets `+` through.

Only `encode(String, Charset)` uses `Type.URI`, and `Type.URI` allows only unreserved characters. The Javadoc makes the intent clear.

> Encode all characters that are either illegal, or have any reserved meaning, anywhere within a URI, as defined in RFC 3986. This is useful to ensure that the given String will be preserved as-is and will not have any impact on the structure or meaning of the URI.

**So the one safe method is `UriUtils.encode()`.**

### Leaving `~` alone is correct behavior

Seeing `UriUtils.encode` leave `~` in the measurement table, you might suspect this tool is loose as well. It is the opposite. That is the behavior RFC 3986 asks for.

> URIs that differ in the replacement of an unreserved character with its corresponding percent-encoded US-ASCII octet are equivalent: they identify the same resource. (...) percent-encoded octets in the ranges of ALPHA, DIGIT, hyphen, period, underscore, or tilde (%7E) **should not be created by URI producers**
>
> — RFC 3986, 2.3. Unreserved Characters

`~` and `%7E` are the same URI under the standard, and the standard goes further and says not to produce `%7E`. `UriUtils.encode`, which leaves `~`, is the one following the standard. `URLEncoder`, which produces `%7E`, violates a SHOULD NOT. It behaves that way as a legacy of 1994, when RFC 1738 classified `~` as unsafe.

Sending `~` as is never stops a form decoder from reading it. A decoder changes only `%XX` and `+` and leaves every other character as received. The old rules asked the sender to encode. They never told the receiver to reject `~`.

The two are equivalent in meaning, so this rarely causes trouble in practice. It does matter wherever URLs are compared byte for byte. In request signing (HMAC), cache keys, and log matching, the two forms are different strings.

## Choosing an encoding method

```mermaid
flowchart TB
    START["External input has to go into<br/>a query value or path segment"]
    Q1{"Can the value be passed as<br/>a placeholder (URI variable)?"}
    Q2{"Who fills in the variable?"}
    A1["Pass the URL template and<br/>the variables separately. Done"]
    A2["encode() first,<br/>buildAndExpand() after"]
    A3["Encode first with<br/>UriUtils.encode(v, UTF_8),<br/>then assemble with build(true)"]
    OK["+ becomes %2B, space becomes %20<br/>Original recovered by any decoder"]

    START --> Q1
    Q1 -->|Yes| Q2
    Q1 -->|No| A3
    Q2 -->|RestClient · WebClient| A1
    Q2 -->|UriComponentsBuilder| A2
    A1 --> OK
    A2 --> OK
    A3 --> OK
```

Compressed into working rules:

1. **If you use `RestClient` or `WebClient`**, the standard call that passes the URL template and the variables separately is enough. Just do not concatenate values into the string.
2. **If you assemble with `UriComponentsBuilder` yourself**, do not put the value in with `queryParam("k", v)`. Pass it through a `{v}` placeholder and call `encode()` before `buildAndExpand()`. Take the result out with `toUri()` and pass it to `uri(URI)`. If you take it out with `toUriString()` and pass it to `uri(String)`, the string is treated as a template again and gets double-encoded. This holds for both `RestClient` and `WebClient`.

   ```java
   URI uri = UriComponentsBuilder.fromUriString("https://example.com/api")
           .queryParam("foo", "{v}")
           .encode()
           .buildAndExpand("a+b c")
           .toUri();

   restClient.get().uri(uri).retrieve().body(String.class);             // foo=a%2Bb%20c
   restClient.get().uri(uri.toString()).retrieve().body(String.class);  // foo=a%252Bb%2520c  double-encoded
   ```

3. **If you have to encode just the value**, use `UriUtils.encode(value, UTF_8)` and assemble with `build(true)`. `encodeQueryParam` in the same class lets `+` through.
4. **Do not use `URLEncoder` for URLs.** Unless you are building a form body by hand, it is the wrong tool.
5. **Keep the responsibility for encoding in one place.** No tool protects you from double encoding. Encode `%20` again and you get `%2520`.

If legacy code uses `RestTemplate`, check `EncodingMode` before rules 2 and 3. Its default is the backward-compatible mode, so `+` slips out even when the template and variables are passed correctly.

One last note. Issues pointing at `+` encoding were filed on the Spring tracker repeatedly from [2012](https://github.com/spring-projects/spring-framework/issues/14464) to [2019](https://github.com/spring-projects/spring-framework/issues/23148), and every one was closed, because it is a difference in how the standards are read.

So rather than asking why Spring was built this way, it is quicker to check first which standard the other side will use to read the URL you send.

## References

- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986.txt)
- [RFC 1866 — HTML 2.0, 8.2.1 The form-urlencoded Media Type](https://www.rfc-editor.org/rfc/rfc1866.txt)
- [WHATWG URL Standard — application/x-www-form-urlencoded](https://url.spec.whatwg.org/#application/x-www-form-urlencoded)
- [Spring Framework Reference — REST Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- [Spring Framework Reference — URI Links](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-uri-building.html)
- [HierarchicalUriComponents source](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/util/HierarchicalUriComponents.java)
- [Jim Rennie — Spring's UriComponentsBuilder encoding](https://blog.jimrennie.com/2020-04-01-uri-components-builder-encoding) — covers the same problem in the Spring 5 era and reaches the same conclusion: "`UriUtils` is the most consistent and the safest way to encode query parameters"
