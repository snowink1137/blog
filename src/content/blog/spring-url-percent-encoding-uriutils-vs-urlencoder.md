---
title: 'Spring의 URL 퍼센트 인코딩: UriComponentsBuilder, URLEncoder, UriUtils는 왜 다르게 동작할까?'
description: '같은 값을 넣어도 세 도구가 각각 다른 URL을 만든다. URL 인코딩 표준이 두 가지 존재했기 때문이다. Spring 6.2와 Java 25로 직접 실행해 차이를 확인하고, 수신 측이 어떤 디코더를 쓰든 안전한 선택을 정리했다.'
pubDate: '2026-12-25T17:15:00+09:00'
updatedDate: '2026-12-25T17:15:00+09:00'
category: tech
subcategory: 'Spring'
tags: ['url-encoding', 'percent-encoding', 'uriutils', 'urlencoder', 'uricomponentsbuilder', 'rfc-3986', 'rest-client', 'spring', 'java']
---

## 쿼리 파라미터 값에 `+` 가 들어 있으면 어떻게 될까

서버 간 API 호출에서 실제로 겪은 일입니다. Spring 표준 도구인 `UriComponentsBuilder` 로 URL을 만들어 보냈는데, 수신 측 로그에는 `+` 가 **공백으로 바뀌어** 찍혀 있었습니다.

처음엔 제가 인코딩을 빠뜨린 줄 알았습니다. 그런데 소스를 따라가 보니 `UriComponentsBuilder` 는 제대로 동작하고 있었습니다. RFC 3986을 충실히 따랐기 때문에 `+` 를 건드리지 않은 거였죠.

수신 측은 RFC 3986이 아닌 다른 표준으로 디코딩하고 있었습니다. 그 다른 표준은 HTML 2.0 규격인 [RFC 1866](https://www.rfc-editor.org/rfc/rfc1866.txt)이 1995년에 정한 `application/x-www-form-urlencoded`, 흔히 폼 인코딩이라고 부르는 방식입니다. 현행 URI 표준인 RFC 3986보다 10년 먼저 웹에 깔린 쪽이죠.

이 글은 그때 `UriComponentsBuilder` · `java.net.URLEncoder` · `UriUtils` 사이에서 고민했던 내용을 정리한 것입니다. 기준은 Spring 6.2.8 + Java 25 환경에서 실행한 결과입니다.

## URL 퍼센트 인코딩이란 무엇인가

URL은 구조를 가진 문자열입니다. 몇몇 문자가 구조를 나누는 역할을 맡고 있습니다.

```text
https://api.example.com/search?q=spring&page=2#top
```

| 문자 | 역할 |
|---|---|
| `/` | 경로 구분 |
| `?` | 쿼리 시작 |
| `&` | 파라미터 구분 |
| `=` | 키와 값 구분 |
| `#` | 프래그먼트 시작 |

이 문자들이 구조를 결정하기 때문에 값 안에 이런 문자가 들어가면 URL의 구조가 깨집니다.

```text
검색어: a=1&b=2

그냥 붙이면   ?q=a=1&b=2          q=a=1 과 b=2, 두 파라미터로 쪼개진다
인코딩하면    ?q=a%3D1%26b%3D2     q 하나의 값으로 온전히 전달된다
```

퍼센트 인코딩은 이 문제를 해결하는 방법입니다. 문자를 UTF-8 바이트로 바꾸고 각 바이트를 `%` + 16진수 두 자리로 표현합니다. `=` 는 `%3D`, `&` 는 `%26`, 공백은 `%20` 이 됩니다. 이러면 구조를 나누는 문자와 값에 담긴 문자가 섞이지 않습니다.

여기까지는 간단합니다. 문제는 그 다음입니다.

> **어떤 문자를 인코딩해야 하는가?**

그런데 도구마다 답이 다릅니다. 어떤 도구는 `+` 를 인코딩하고 어떤 도구는 그냥 둡니다. 둘 다 각자의 근거가 있습니다. 이 글은 그 근거가 무엇이고 그래서 어떤 도구를 골라야 하는지에 대한 이야기입니다.

## URL 인코딩 표준은 두 가지가 존재했다

이 동작은 Spring의 버그가 아닙니다. URL 인코딩에는 서로 다른 두 가지 표준이 존재했고 둘 다 지금도 쓰이고 있습니다.

| 시점 | 표준 | 이 글과 관련된 내용 |
|---|---|---|
| 1994-12 | [RFC 1738](https://www.rfc-editor.org/rfc/rfc1738.txt) | URL 최초 표준. `~` 를 unsafe로 분류하고 반드시 인코딩하라고 규정 |
| 1995-11 | [RFC 1866](https://www.rfc-editor.org/rfc/rfc1866.txt) | HTML 2.0. `application/x-www-form-urlencoded` 등장. **공백을 `+` 로 치환**하고 나머지 문자는 RFC 1738 규칙을 그대로 따른다 |
| 1998-08 | [RFC 2396](https://www.rfc-editor.org/rfc/rfc2396.txt) | URI 일반 문법. `~` 가 unreserved로 승격. 공백은 `%20` 으로만 쓰고 `+` 를 공백으로 읽는 규칙은 없다 |
| 2005-01 | [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.txt) | 현행 URI 표준. `+` 는 sub-delim이라 쿼리에서 합법 |

표에 URL과 URI가 섞여 나오는데 이 글에서는 같은 것으로 읽어도 됩니다. URI가 더 넓은 이름이고 URL은 그중 위치를 가리키는 것을 말합니다. RFC 2396부터는 표준 문서가 URL 문법까지 URI라는 이름으로 묶어 다룹니다. 둘의 차이는 [URL / URI / URN 차이점](https://inpa.tistory.com/entry/WEB-%F0%9F%8C%90-URL-URI-%EC%B0%A8%EC%9D%B4)에 자세히 정리돼 있습니다.

여기서 중요한 건 순서입니다. 폼 인코딩은 현행 표준인 RFC 3986보다 10년 먼저 웹에 깔렸습니다.

폼 필드는 HTML `<form>` 안의 입력 칸입니다. `<input name="q">` 에 `spring boot` 를 입력하고 제출하면 브라우저가 칸의 이름과 값을 `q=spring+boot` 로 만들어 보냅니다. 이 변환 규칙이 폼 인코딩이고 RFC 1866의 원문은 이렇게 말합니다.

> The form field names and values are escaped: space characters are replaced by `+', and then reserved characters are escaped as per [URL]
>
> 폼 필드의 이름과 값은 이스케이프된다. 공백 문자는 `+` 로 치환되고, 그 다음 reserved 문자가 [URL] 규정에 따라 이스케이프된다.
>
> — RFC 1866, 8.2.1. The form-urlencoded Media Type

1995년에 HTML 폼이 이 방식을 쓰기 시작했고 이후 10년간 웹 서버와 프레임워크들이 쿼리 문자열 파서의 기본 동작으로 이걸 구현했습니다. RFC 3986이 나온 건 2005년입니다. 현재 문서상의 표준은 RFC 3986이지만 쿼리 문자열을 읽는 쪽의 디팩토 표준은 폼 인코딩입니다. 옛 구현이 남아 있어서 그런 게 아닙니다. 지금도 [WHATWG URL Standard](https://url.spec.whatwg.org/#application/x-www-form-urlencoded)가 폼 인코딩을 따로 규정하고 있고, 브라우저의 `URLSearchParams`, 서블릿의 `getParameter`, PHP의 `$_GET`, Python의 `parse_qs` 가 모두 `+` 를 공백으로 읽습니다.

그래서 이런 역설이 생깁니다. 현행 표준인 RFC 3986을 가장 충실히 따르는 도구가 현실에서는 오히려 깨지는 경우가 생깁니다.

### RFC 3986의 문자 분류

RFC 3986은 URL에 쓰이는 문자를 몇 갈래로 나눕니다. 이 분류를 알면 도구들의 차이가 바로 설명됩니다. 아래에서 **컴포넌트**는 `scheme` · `authority`(호스트·포트) · `path` · `query` · `fragment` 처럼 URL을 이루는 큰 조각을 말합니다. **세그먼트**는 그보다 작은 단위로, `path` 컴포넌트를 `/` 로 자른 조각 하나하나입니다. `/files/2026/report.pdf` 는 `path` 컴포넌트 하나에 세그먼트 셋(`files` · `2026` · `report.pdf`)인 셈입니다.

| 분류 | 포함 문자 | 뜻 |
|---|---|---|
| `unreserved` | `A-Z` `a-z` `0-9` `-` `.` `_` `~` | 어디에 써도 안전한 문자. 인코딩할 이유가 없다 |
| `gen-delims` | `:` `/` `?` `#` `[` `]` `@` | 컴포넌트끼리를 나누는 구분자 |
| `sub-delims` | `!` `$` `&` `'` `(` `)` `*` `+` `,` `;` `=` | 한 컴포넌트 **안에서** 구분자로 쓸 수 있게 예약된 문자. 쿼리 안에서 파라미터를 나누는 `&` 와 `=` 가 이 경우다 |
| `reserved` | `gen-delims` + `sub-delims` | 구분자로 예약된 문자 전체를 합쳐 부르는 이름 |
| `pchar` | `unreserved` + `%XX` + `sub-delims` + `:` + `@` | 경로 세그먼트 하나에 들어갈 수 있는 문자. `pchar` 의 `p` 는 path다 |
| `query` | `pchar` + `/` + `?` | 쿼리 문자열에 쓸 수 있는 문자 |

`gen-delims` 일곱 글자 중 `pchar` 에 들어가는 건 `:` 와 `@` 뿐입니다. 경로 세그먼트 안에서는 이 두 글자가 구조를 나누지 않기 때문입니다.

reserved 는 "반드시 인코딩해야 한다"는 뜻이 아닙니다. "구분자로 쓸 수 있게 예약돼 있다"는 뜻입니다. 같은 문자가 구분자로 쓰일 수도 있고 값의 일부로 쓰일 수도 있습니다.

`pchar` 와 `query` 는 "어디에 쓸 수 있는 문자인지"를 정의한 집합입니다. 실제 URL에 하나씩 맞춰 보면 쉽습니다.

```text
https://example.com/files/2026/report.pdf?tag=a+b&sort=date
```

| 부분 | 적용되는 집합 |
|---|---|
| `files` · `2026` · `report.pdf` | 각각 하나의 **경로 세그먼트**. 세그먼트 안에 들어갈 수 있는 문자가 `pchar` |
| `tag=a+b&sort=date` | **쿼리** 전체. `pchar` 에 `/` 와 `?` 를 더한 집합이 허용된다 |

두 집합의 차이를 보면 규칙이 왜 이렇게 생겼는지 보입니다.

- **`pchar` 에 `/` 가 없는 이유**: `/` 는 세그먼트를 나누는 문자입니다. 세그먼트 *안*에 들어가면 조각이 하나 더 생겨 버리니 들어갈 수 없습니다. 파일명에 `/` 가 필요하면 `%2F` 로 인코딩해야 합니다.
- **`query` 가 `pchar` 보다 넓은 이유**: 쿼리 안에서는 `/` 와 `?` 가 더 이상 구조적 의미를 갖지 않습니다. `?q=a/b?c` 는 합법적인 URL입니다.

바로 여기서 이 글의 문제가 나옵니다. `+` 는 `sub-delims` 에 속하고 `sub-delims` 는 `pchar` 에 포함되며 `query` 는 `pchar` 를 허용합니다. 즉 쿼리에 `+` 가 날것으로 들어 있어도 RFC 3986 입장에서는 완벽히 합법입니다.

그런데 인코더마다 `+` 를 다르게 다룹니다. 갈리는 건 인코더의 능력이 아니라 인코더가 글자를 받는 시점입니다. 키와 값에 `?` `&` `=` 같은 구분자를 붙여 URL 문자열 하나로 합치는 일을 **조립**이라고 하면, 인코더는 조립 전에 끼어들 수도 있고 조립 후에 끼어들 수도 있습니다.

- **조립 전, 값만 받는 인코더.** `UriUtils.encode("a+b", UTF_8)` 처럼 메서드 인자로 값 하나를 받습니다. 받은 글자가 전부 값이라는 걸 아니까 `+` 든 `&` 든 reserved 문자를 모두 인코딩해도 안전합니다. `UriUtils.encode` 가 이쪽입니다.
- **조립 후, 완성된 문자열을 받는 인코더.** 키와 구분자까지 붙은 `?q=a+b&page=2` 를 받습니다. 이 안의 `&` 가 파라미터를 나누는 구분자인지 값에 들어 있던 글자인지는 문자열만 봐서는 알 수 없습니다. 조립하는 순간 "여기부터 여기까지가 값"이라는 정보가 사라지기 때문입니다. reserved 문자를 전부 인코딩하면 구분자까지 망가집니다. 따라서 이 인코더는 그 자리에 아예 올 수 없는 글자만 인코딩합니다. `+` 는 쿼리에 올 수 있는 글자라 그대로 남습니다.

메서드 인자로 값 하나만 받으면서도 굳이 두 번째 정책을 쓰는 메서드가 하나 있습니다. `UriUtils.encodeQueryParam(value, UTF_8)` 입니다. 이름만 보면 쿼리 값을 인코딩하는 데 딱 맞아 보이는데 `+` 를 통과시킵니다. 결론에서 함정으로 다시 다룹니다.

이렇게 남은 `+` 가 서론의 사고로 이어집니다. RFC 3986으로 읽으면 `+` 는 그냥 `+` 글자입니다. 그런데 받는 쪽이 폼 인코딩(RFC 1866) 규칙으로 디코딩하면 같은 `+` 를 공백으로 읽습니다. 보내는 쪽도 받는 쪽도 자기 표준은 지켰는데 값은 달라져서 도착합니다.

### 공백은 어느 분류에도 없다

위 분류를 다시 보면 한 가지가 빠져 있습니다. 공백입니다. RFC 3986의 문법 어디에도 공백이 등장하지 않습니다. 즉 **공백은 URL에 쓸 수 없는 문자**입니다.

RFC 3986도 퍼센트 인코딩이 필요한 문자의 예로 공백을 듭니다.

> A percent-encoding mechanism is used to represent a data octet in a component when that octet's corresponding character is **outside the allowed set** (...) For example, "%20" is the percent-encoding for the binary octet "00100000" (ABNF: %x20), which in US-ASCII corresponds to the space character (SP).
>
> 퍼센트 인코딩은 어떤 옥텟에 대응하는 문자가 **허용 집합 밖**에 있을 때, 그 데이터 옥텟을 컴포넌트 안에서 표현하기 위해 쓰인다. 예를 들어 `%20` 은 이진 옥텟 `00100000`(ABNF: %x20)의 퍼센트 인코딩이며, US-ASCII에서 이 옥텟은 공백 문자(SP)에 해당한다.
>
> — RFC 3986, 2.1. Percent-Encoding

`%20` 이라는 숫자가 어디서 나오는지는 따라가 보면 단순합니다. 공백의 US-ASCII 코드는 10진수로 32입니다. 이걸 바이트 하나로 적으면 이진수 `00100000` 이고 16진수로는 `20` 입니다. 퍼센트 인코딩은 바이트 하나를 `%` 뒤 16진수 두 자리로 적는 규칙이니 공백은 `%20` 이 됩니다. 같은 식으로 `=` 는 61(16진수 `3D`)이라 `%3D`, `&` 는 38(`26`)이라 `%26` 입니다.

이 차이가 다음 절의 실측 표를 전부 설명해 줍니다.

| 문자 | RFC 3986에서의 위치 | 인코딩 의무 | 그래서 |
|---|---|---|---|
| 공백 | 허용 집합 **밖** | 반드시 인코딩해야 한다 | 모든 도구가 인코딩한다 (RFC 계열은 `%20`, 폼 계열은 `+`) |
| `+` | `sub-delims`, 허용 집합 **안** | 의무가 없다 | 도구의 정책에 따라 갈린다 |

공백은 선택의 여지가 없으니 모든 도구가 같은 일을 합니다. `+` 는 다릅니다. 의무가 없으니 도구마다 다른 선택을 합니다. 세 도구가 왜 다르게 동작하는지는 결국 이 차이로 요약됩니다.

## 세 도구는 어떻게 다른가

아래는 Spring Framework 6.2.8 / OpenJDK 25.0.5 Temurin 환경에서 테스트한 결과입니다. 입력 `a+b c` 와 `a+b&c d` 에는 중간에 공백이 한 칸씩 들어 있습니다. 공백 처리가 이 글의 핵심이라 일부러 섞었습니다.

| 입력 | `URLEncoder` | `UriUtils.encode` | `UriUtils.encodeQueryParam` | `UriComponentsBuilder` 리터럴 | `UriComponentsBuilder` 변수 |
|---|---|---|---|---|---|
| 따르는 표준 | 폼 인코딩 (RFC 1866) | RFC 3986 | RFC 3986 | RFC 3986 | RFC 3986 |
| `+` | `%2B` | `%2B` | `+` | `+` | `%2B` |
| 공백 | `+` | `%20` | `%20` | `%20` | `%20` |
| `a+b c` | `a%2Bb+c` | `a%2Bb%20c` | `a+b%20c` | `a+b%20c` | `a%2Bb%20c` |
| `a+b&c d` | `a%2Bb%26c+d` | `a%2Bb%26c%20d` | `a+b%26c%20d` | `a+b%26c%20d` | `a%2Bb%26c%20d` |
| `%20` | `%2520` | `%2520` | `%2520` | `%2520` | `%2520` |
| `~` | `%7E` | `~` | `~` | `~` | `~` |
| `*` | `*` | `%2A` | `*` | `*` | `%2A` |
| `;` | `%3B` | `%3B` | `;` | `;` | `%3B` |
| `=` | `%3D` | `%3D` | `%3D` | `%3D` | `%3D` |
| 한글 | `%ED%95%9C%EA%B8%80` | 왼쪽과 같음 | 왼쪽과 같음 | 왼쪽과 같음 | 왼쪽과 같음 |

뒤의 두 열은 `UriComponentsBuilder` 에 값을 넣는 두 가지 방식입니다. **리터럴**은 `queryParam("foo", "a+b c")` 처럼 값을 문자 그대로 적어 넣는 것이고, **변수**는 `queryParam("foo", "{v}")` 로 자리만 잡아 두고 `buildAndExpand("a+b c")` 로 나중에 채우는 것입니다. 안에서 일어나는 순서가 다릅니다.

```text
리터럴   queryParam("foo", "a+b c") → encode()
         1. 값을 먼저 합친다        foo=a+b c
         2. 합친 것을 인코딩한다     foo=a+b%20c       쿼리에 올 수 없는 공백만 바뀌고 '+' 는 통과

변수     queryParam("foo", "{v}") → encode() → buildAndExpand("a+b c")
         1. 값만 따로 인코딩한다     a+b c → a%2Bb%20c   값이니까 '+' 까지 전부
         2. 그 다음에 합친다        foo=a%2Bb%20c
```

리터럴이 앞 절의 조립 후 인코더, 변수가 조립 전 인코더입니다. 메서드에 값을 넘기는 모양은 리터럴 쪽이 더 직접적이라 헷갈리기 쉬운데, Spring은 그렇게 넘겨받은 값을 곧바로 URL의 일부로 합쳐 버립니다.

표에서 바로 읽히는 것들입니다.

- `URLEncoder` 는 `+` 를 `%2B` 로 바꿔 주지만 공백을 `+` 로 바꿉니다.
- `UriUtils.encode` 만 `+` → `%2B`, 공백 → `%20` 을 동시에 만족합니다.
- `UriUtils.encodeQueryParam` 과 `UriComponentsBuilder` 리터럴은 `+` 를 그대로 둡니다.
- 같은 `UriComponentsBuilder` 인데 값을 변수로 넘기면 `%2B` 가 나옵니다. 이 비대칭은 따로 다룰 가치가 있습니다.
- `*` 는 `URLEncoder` 는 손대지 않고 `UriUtils.encode` 는 `%2A` 로 바꿉니다. "URLEncoder가 가장 보수적"이라는 통념의 반례입니다. 다만 `*` 는 `+` 와 달리 복원이 깨지지 않습니다. `*` 를 다른 글자로 읽는 디코더가 없고 `%2A` 도 양쪽에서 `*` 로 돌아오니, 인코딩 범위의 차이만 드러내는 문자입니다.
- `~` 는 반대로 `URLEncoder` 만 `%7E` 로 바꿉니다. 이쪽도 복원은 깨지지 않습니다. `~` 와 `%7E` 는 어느 디코더에서든 `~` 로 돌아옵니다.
- `%20` 을 넣으면 어느 도구든 `%2520` 을 만듭니다. 이중 인코딩을 막아 주는 도구는 없습니다.

### 기준은 복원 결과다

어느 쪽이 맞다고 말하려면 수신 측에서 원본이 복원되는지를 봐야 합니다. 같은 값을 두 방식으로 인코딩하고 두 종류의 디코더로 각각 풀어 봤습니다.

| 인코딩 | 결과 | `URLDecoder` (폼 인코딩, RFC 1866) | `UriUtils.decode` (RFC 3986) |
|---|---|---|---|
| `URLEncoder` | `a%2Bb+c` | `a+b c` 복원됨 | `a+b+c` **깨짐** |
| `UriUtils.encode` | `a%2Bb%20c` | `a+b c` 복원됨 | `a+b c` 복원됨 |

`URLEncoder` 의 출력은 수신 측이 폼 디코더일 때만 원본으로 돌아옵니다. RFC 3986 디코더를 쓰는 상대에게 보내면 공백이 `+` 로 변해 도착합니다.

`UriUtils.encode` 의 출력은 양쪽 모두에서 복원됩니다. `%2B` 와 `%20` 은 두 표준이 해석을 공유하는 표현이기 때문입니다. 공백을 `+` 로 쓰거나 `+` 를 날것으로 두는 순간 해석이 갈리지만 퍼센트 인코딩된 옥텟은 갈리지 않습니다.

## 왜 다르게 동작하는가

차이는 각 도구가 다른 표준을 구현했거나 같은 표준을 다른 범위로 적용하기 때문입니다.

이건 인코더 쪽 이야기입니다. 디코더는 `%XX` 를 바이트로 되돌리고 나머지 글자는 그대로 두면 할 일이 끝나서 두 표준이 요구하는 동작이 사실상 같습니다. 갈리는 건 `+` 한 글자, 폼 디코더가 그걸 공백으로 읽는다는 것뿐입니다. 그래서 받는 쪽은 사실상 두 종류로만 나뉘고, 보내는 쪽에서 `+` 와 공백을 퍼센트 인코딩해 두면 어느 쪽에 도착하든 같은 값이 나옵니다.

| 도구 | 따르는 표준 | 인코딩 범위 |
|---|---|---|
| [`URLEncoder`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URLEncoder.html) | 폼 인코딩 `x-www-form-urlencoded` (RFC 1866) | 영숫자와 `.` `-` `*` `_` 외 전부. 공백은 `+` |
| [`UriUtils.encode`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/UriUtils.html) | RFC 3986 | **unreserved만** 남기고 전부 |
| `UriUtils.encodeQueryParam` | RFC 3986 | 쿼리에서 허용되지 않는 문자만 (여기에 `=` `&` 추가) |
| [`UriComponentsBuilder`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/UriComponentsBuilder.html) | RFC 3986 | 컴포넌트별로 허용되지 않는 문자만. 단 URI 변수는 예외 |

`URLEncoder` 가 RFC 3986의 구현이 아니라는 점이 핵심입니다. Javadoc이 밝히듯 이 클래스는 HTML 폼 표준의 구현입니다. 공백이 `+` 가 되고 URL의 경로 부분에는 쓸 수 없습니다. 경로에서 `+` 는 그냥 `+` 니까요.

Spring 쪽은 모두 RFC 3986을 따르지만 적용 범위가 다릅니다. [`HierarchicalUriComponents.Type`](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/util/HierarchicalUriComponents.java) 열거형이 컴포넌트별 허용 문자를 정의합니다.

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

`QUERY_PARAM` 은 파라미터 경계를 깨뜨리는 `=` 와 `&` 만 막고 나머지는 `isPchar` 에 맡깁니다. `+` 는 sub-delim이라 통과합니다. 반면 `URI` 타입은 unreserved만 허용합니다. `UriUtils.encode` 가 쓰는 게 이 `URI` 타입이고 그래서 세 도구 중 가장 엄격합니다.

## UriComponentsBuilder의 두 가지 비대칭

`UriComponentsBuilder` 가 유독 혼란스러운 건 같은 값이라도 어디에, 어떻게 들어가는지에 따라 결과가 달라지기 때문입니다.

### 1. 리터럴로 넣느냐, URI 변수로 넘기느냐

```java
String value = "a+b c";

// (1) 값을 리터럴로 넣고 encode()
UriComponentsBuilder.fromUriString("https://example.com/api")
        .queryParam("foo", value)
        .encode()
        .build()
        .toUriString();
// -> ...?foo=a+b%20c       '+' 그대로

// (2) 값을 URI 변수로 넘기고 encode()
UriComponentsBuilder.fromUriString("https://example.com/api")
        .queryParam("foo", "{v}")
        .encode()
        .buildAndExpand(value)
        .toUriString();
// -> ...?foo=a%2Bb%20c     '+' -> %2B
```

같은 값, 같은 `encode()` 호출인데 결과가 다릅니다. 문서화된 설계입니다. `UriComponentsBuilder.encode()` 의 Javadoc이 직접 설명합니다.

> each URI component is encoded by replacing non-ASCII and illegal (within the URI component type) characters with escaped octets. **However URI variables are encoded more strictly, by also escaping characters with reserved meaning.**
>
> 각 URI 컴포넌트는 비ASCII 문자와 (해당 URI 컴포넌트 타입에서) 허용되지 않는 문자를 이스케이프된 옥텟으로 바꿔 인코딩된다. **단 URI 변수는 더 엄격하게 인코딩되며, reserved 의미를 가진 문자까지 이스케이프한다.**

`+` 는 reserved(sub-delim)입니다. 그래서 URI 변수로 넘긴 값에서는 인코딩되고 템플릿에 직접 박힌 리터럴에서는 인코딩되지 않습니다.

앞에서 본 대로 **리터럴**은 URI 템플릿에서 `{v}` 같은 플레이스홀더를 뺀 나머지, 개발자가 문자 그대로 적어 넣은 부분입니다. 위 (2)번 코드가 만드는 템플릿은 `https://example.com/api?foo={v}` 이고 `{v}` 하나만 변수, 앞의 전부가 리터럴입니다. (1)번은 플레이스홀더가 없으니 값까지 포함한 `https://example.com/api?foo=a+b c` 전체가 리터럴입니다.

같은 쿼리 자리인데 기준이 갈리는 건 Spring이 둘을 다른 종류의 입력으로 보기 때문입니다. 템플릿 리터럴은 개발자가 직접 쓴 URL의 일부입니다. `foo=a&bar=b` 처럼 구분자를 의도해서 적을 수 있으니 Spring은 "이 컴포넌트에서 못 쓰는 문자인가"만 확인합니다. 쿼리 파라미터 값이라면 `Type.QUERY_PARAM` 기준이고 `+` 는 거기서 합법이라 그대로 남습니다. 반면 URI 변수는 밖에서 들어와 슬롯 하나를 채우는 데이터입니다. 그 안의 `+` 가 구분자로 읽히길 의도한 것인지 Spring은 알 수 없으니 구조에 영향을 줄 수 있는 문자를 전부 막습니다. 이때 쓰는 기준이 unreserved만 남기는 `Type.URI` 입니다. **리터럴은 개발자가 알고 쓴 글자, 변수는 무엇이 들어올지 모르는 데이터** — 앞의 것은 그대로 믿고 뒤의 것은 믿지 않는 쪽으로 기준이 갈립니다.

`encode()` 가 변수용 인코더를 미리 만들어 두는 한 줄에 그 기준이 박혀 있습니다.

```java
// HierarchicalUriComponents.encodeTemplate
this.variableEncoder = value -> encodeUriComponent(value, charset, Type.URI);
```

변수에 걸리는 건 `Type.URI` 입니다. `UriUtils.encode` 가 쓰는 것과 같은, unreserved만 남기는 가장 엄격한 기준이죠. 리터럴은 컴포넌트 타입으로, 변수는 `Type.URI` 로. 첫 번째 비대칭은 이 한 줄에서 나옵니다.

Spring 웹 모듈을 이끄는 Rossen Stoyanchev도 관련 이슈([#23148](https://github.com/spring-projects/spring-framework/issues/23148))를 닫으며 같은 설명을 남겼습니다. URI 변수만 reserved 문자까지 강하게 인코딩하고, 템플릿의 리터럴 부분은 컴포넌트별 허용 문자인지만 검사한다는 것입니다.

변수 대접을 받으려면 `{v}` 플레이스홀더를 거쳐야 합니다. 함정은 `queryParam("foo", value)` 가 직관적으로는 "값을 넘기는" 코드처럼 보인다는 데 있습니다. Spring 입장에서 그 값은 URI 템플릿의 리터럴 일부입니다.

`encode()` 의 호출 위치도 같은 함정을 만듭니다.

```java
builder.buildAndExpand(value).encode();   // 변수를 먼저 펼침 -> '+' 그대로
builder.encode().buildAndExpand(value);   // 인코딩을 먼저 걸음 -> '+' -> %2B
```

`encode()` 를 먼저 부른다고 해서 아직 오지도 않은 값을 인코딩하는 건 아닙니다. 값은 `buildAndExpand()` 에서야 들어옵니다. `encode()` 는 그때 쓸 준비를 해 둘 뿐입니다.

1. **`encode()`** 는 이미 적혀 있는 리터럴을 인코딩합니다. 그리고 "나중에 값이 오면 `Type.URI` 로 인코딩하라"는 함수(람다)를 `variableEncoder` 필드에 넣어 둡니다. 위에서 본 `this.variableEncoder = value -> encodeUriComponent(value, charset, Type.URI);` 한 줄이 이 일을 합니다.
2. **`buildAndExpand(값)`** 에서 값이 들어옵니다. 넣어 둔 함수를 꺼내 값을 인코딩하고, 인코딩된 값을 `{v}` 자리에 끼워 조립을 끝냅니다.

2번에 해당하는 코드입니다.

```java
// buildAndExpand() 가 호출하는 메서드
protected HierarchicalUriComponents expandInternal(UriTemplateVariables uriVariables) {
    PathComponent pathTo = this.path.expand(uriVariables, this.variableEncoder);    // 보관해 둔 인코더를 값에 적용
    MultiValueMap<String, String> queryParamsTo = expandQueryParams(uriVariables);  // 안에서 같은 variableEncoder 를 쓴다
    // ...
}
```

순서를 뒤집으면 넣어 둔 함수가 없는 상태에서 값이 들어옵니다. `buildAndExpand()` 를 먼저 부르면 값은 `{v}` 자리에 날것으로 꽂혀 문자열의 일부가 됩니다. 뒤이어 부르는 `encode()` 는 완성된 문자열을 받을 뿐이라 어디까지가 값이었는지 알 수 없고, 쓸 수 있는 기준은 컴포넌트 규칙(쿼리라면 `Type.QUERY_PARAM`)뿐입니다. `+` 는 거기서 합법이라 그대로 살아남습니다. 앞에서 본 조립 이야기가 여기서도 그대로입니다.

### 2. path냐 query냐

두 번째 비대칭에서는 컴포넌트에 따라 같은 문자의 처리가 달라집니다.

| 입력 | path (리터럴) | path (변수) | query (리터럴) | query (변수) |
|---|---|---|---|---|
| `+` | `/+` | `/%2B` | `+` | `%2B` |
| `&` | `/&` | `/%26` | `%26` | `%26` |
| `=` | `/=` | `/%3D` | `%3D` | `%3D` |
| `?` | `/%3F` | `/%3F` | `?` | `%3F` |
| `/` | `/` | `/%2F` | `/` | `%2F` |
| `;` | `/;` | `/%3B` | `;` | `%3B` |

`?` 는 path에서 `%3F` 로 바뀌지만 query에서는 통과합니다. `&` 와 `=` 는 정반대입니다. 컴포넌트마다 구조를 깨뜨리는 문자가 다르니 표준상으로는 일관된 동작인데 쓰는 사람 입장에서는 외울 수 없는 표가 됩니다.

특히 `/` 행을 보세요. 값으로 넣은 `/` 는 인코딩되지 않고 그대로 경로 구분자가 됩니다. 결과는 생각보다 고약합니다. `path("/" + value)` 로 붙이면 슬래시가 겹쳐 `//` 가 되는데 `UriComponentsBuilder` 는 겹친 슬래시를 하나로 줄입니다(`getSanitizedPath`). 그래서 입력한 `/` 는 결과에서 아예 사라집니다. 값이 `a/b` 였다면 세그먼트가 하나에서 둘로 늘어납니다. 경로에 외부 입력을 넣을 때는 반드시 URI 변수로 넘기거나 `UriUtils.encodePathSegment` 를 거쳐야 합니다. 둘 다 `/` 를 `%2F` 로 바꿔 줍니다.

## HTTP 클라이언트에 따라 기본값이 다르다

한 겹이 더 있습니다. Spring의 HTTP 클라이언트들은 내부적으로 `DefaultUriBuilderFactory` 를 쓰는데 클라이언트마다 기본 모드가 다릅니다. 로컬 HTTP 서버를 띄워 같은 값을 보내고 서버가 받은 raw query를 그대로 찍어 봤습니다.

| 클라이언트 | 기본 [`EncodingMode`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/DefaultUriBuilderFactory.EncodingMode.html) | 서버가 받은 값 (입력 `a+b c`) |
|---|---|---|
| [`RestClient`](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html#rest-restclient) | `TEMPLATE_AND_VALUES` | `foo=a%2Bb%20c` |
| `WebClient` | `TEMPLATE_AND_VALUES` | `foo=a%2Bb%20c` |
| `RestTemplate` | `URI_COMPONENT` | `foo=a+b%20c` **깨짐** |

`RestTemplate` 행의 `+` 는 입력에 있던 `+` 가 그대로 나간 것입니다. 공백은 `%20` 이 됐고, 공백이 `+` 로 바뀐 게 아닙니다.

모드 이름이 헷갈리기 쉽습니다. `EncodingMode.URI_COMPONENT` 는 앞에서 본 엄격한 `Type.URI` 와 이름만 비슷하고 실제로는 느슨한 쪽입니다. 변수를 먼저 펼친 다음 완성된 문자열을 컴포넌트 기준으로만 인코딩합니다. 앞 절의 `buildAndExpand().encode()` 순서와 같습니다. Javadoc이 범위를 못 박아 둡니다.

> Expand URI variables first, and then encode the resulting URI component values, replacing *only* non-ASCII and illegal (within a given URI component type) characters, **but not characters with reserved meaning.**
>
> URI 변수를 먼저 펼친 뒤 그 결과로 나온 URI 컴포넌트 값에서 비ASCII 문자와 (해당 URI 컴포넌트 타입에서) 허용되지 않는 문자만 바꾼다. **reserved 의미를 가진 문자는 바꾸지 않는다.**
>
> — `DefaultUriBuilderFactory.EncodingMode.URI_COMPONENT`

변수가 변수 자격을 잃은 뒤에 인코딩되니 `+` 는 reserved라는 이유로 살아남습니다. `TEMPLATE_AND_VALUES` 는 반대입니다. 템플릿을 먼저 인코딩하고 변수는 펼칠 때 `Type.URI` 로 따로 인코딩합니다. `encode().buildAndExpand()` 순서입니다.

```java
restClient.get().uri(base + "/api?foo={v}", "a+b c").retrieve().body(String.class);
// 서버가 받은 값: foo=a%2Bb%20c
```

`RestClient` 와 `WebClient` 는 `DefaultUriBuilderFactory` 의 클래스 기본값인 `TEMPLATE_AND_VALUES` 를 그대로 씁니다. 템플릿과 변수를 나눠 넘기기만 하면 앞 절의 비대칭을 신경 쓸 필요가 없습니다. 변수에 엄격한 인코딩이 자동으로 걸리니까요.

`RestTemplate` 만 다릅니다. 생성자에서 하위 호환을 위해 `URI_COMPONENT` 로 덮어쓰기 때문에 템플릿과 변수를 올바르게 나눠 넘겨도 `+` 가 그대로 나갑니다. 주석까지 그렇게 달려 있습니다.

```java
// RestTemplate
private static DefaultUriBuilderFactory initUriTemplateHandler() {
    DefaultUriBuilderFactory uriFactory = new DefaultUriBuilderFactory();
    uriFactory.setEncodingMode(EncodingMode.URI_COMPONENT);  // for backwards compatibility..
    return uriFactory;
}
```

여기서 하위 호환은 폼 인코딩(RFC 1866)과의 호환이 아닙니다. 예전 버전 `RestTemplate` 이 내보내던 URL과의 호환입니다. `TEMPLATE_AND_VALUES` 는 5.0.8에 추가된 모드이고 `RestTemplate` 은 그보다 훨씬 오래된 클래스입니다. 기본 모드를 바꾸면 애플리케이션 코드가 한 줄도 달라지지 않았는데 나가는 URL의 바이트가 달라집니다. URL로 서명을 계산하거나 문자열을 그대로 비교하는 수신 측이 있으면 업그레이드하는 날 깨지죠. 그래서 Spring은 옛 동작을 기본값으로 남겨 두고 Javadoc에 "As of 5.0.8, prefer using TEMPLATE_AND_VALUES" 라고만 적어 뒀습니다.

레거시 코드에서 이 문제를 만났다면 `setUriTemplateHandler` 로 모드를 바꾸거나 `RestClient` 로 옮기면 됩니다.

## 결론: UriUtils.encode(), 그리고 같은 클래스의 함정

정리하면 직접 인코딩할 때의 선택은 `UriUtils.encode(value, UTF_8)` 입니다. `+` 를 `%2B` 로, 공백을 `%20` 으로 만들어 주니 수신 측이 어떤 디코더를 쓰더라도 원본이 그대로 복원됩니다.

그런데 실수하기 쉬운 함정이 하나 있습니다. 같은 클래스의 다른 메서드들은 전부 허용 범위가 넓습니다.

| `UriUtils` 메서드 | 쓰는 `Type` | 입력 `a+b c` | 입력 `*` | 입력 `;` |
|---|---|---|---|---|
| `encode` | `URI` | `a%2Bb%20c` | `%2A` | `%3B` |
| `encodePath` | `PATH` | `a+b%20c` | `*` | `;` |
| `encodePathSegment` | `PATH_SEGMENT` | `a+b%20c` | `*` | `;` |
| `encodeQueryParam` | `QUERY_PARAM` | `a+b%20c` | `*` | `;` |
| `encodeFragment` | `FRAGMENT` | `a+b%20c` | `*` | `;` |

`UriUtils` 에는 컴포넌트별 메서드가 친절하게 준비돼 있습니다. 쿼리 파라미터 값을 인코딩하려면 `encodeQueryParam` 을 고르는 게 자연스럽죠. 그런데 바로 그 선택이 함정입니다. `encodeQueryParam` 은 `Type.QUERY_PARAM` 을 쓰니 `+` 를 통과시킵니다.

`encode(String, Charset)` 만 `Type.URI` 를 쓰고 `Type.URI` 는 unreserved만 허용합니다. Javadoc의 설명이 의도를 분명히 합니다.

> Encode all characters that are either illegal, or have any reserved meaning, anywhere within a URI, as defined in RFC 3986. This is useful to ensure that the given String will be preserved as-is and will not have any impact on the structure or meaning of the URI.
>
> RFC 3986이 정의한 대로, URI 안 어디에서든 불법이거나 reserved 의미를 가진 문자를 전부 인코딩한다. 주어진 문자열이 그대로 보존되고 URI의 구조나 의미에 아무 영향을 주지 않도록 하는 데 유용하다.

**따라서 안전한 메서드는 `UriUtils.encode()` 하나입니다.**

### `~` 를 그대로 두는 건 올바른 동작이다

실측 표에서 `UriUtils.encode` 가 `~` 를 남긴 걸 보면 이 도구도 느슨한 게 아닌지 의심이 들 수 있습니다. 반대입니다. 그게 RFC 3986이 요구하는 동작입니다.

> URIs that differ in the replacement of an unreserved character with its corresponding percent-encoded US-ASCII octet are equivalent: they identify the same resource. (...) percent-encoded octets in the ranges of ALPHA, DIGIT, hyphen, period, underscore, or tilde (%7E) **should not be created by URI producers**
>
> unreserved 문자를 그에 대응하는 퍼센트 인코딩된 US-ASCII 옥텟으로 바꾼 것만 다른 URI들은 동등하다. 같은 리소스를 가리킨다. (...) ALPHA, DIGIT, 하이픈, 마침표, 밑줄, 틸드(%7E) 범위의 퍼센트 인코딩된 옥텟은 **URI를 만드는 쪽이 생성해서는 안 된다**
>
> — RFC 3986, 2.3. Unreserved Characters

`~` 와 `%7E` 는 표준상 같은 URI이고 표준은 더 나아가 `%7E` 를 만들지 말라고 합니다. `~` 를 남기는 `UriUtils.encode` 가 표준을 지키는 쪽입니다. `%7E` 를 만드는 `URLEncoder` 는 SHOULD NOT을 어깁니다. `URLEncoder` 가 그렇게 동작하는 건 1994년 RFC 1738이 `~` 를 unsafe로 분류했던 시절의 유산입니다.

`~` 를 그대로 보내도 폼 디코더가 못 읽는 일은 없습니다. 디코더는 `%XX` 와 `+` 만 바꾸고 나머지 글자는 받은 그대로 두기 때문입니다. 옛 규칙은 보내는 쪽에 인코딩을 요구했을 뿐, 받는 쪽이 `~` 를 거부하라고 한 적은 없습니다.

의미상 둘이 동등하니 실무에서 문제가 되는 일은 드뭅니다. 다만 URL을 바이트 단위로 비교하는 곳에서는 다릅니다. 요청 서명(HMAC) 계산, 캐시 키, 로그 매칭 같은 데서는 두 표현이 서로 다른 문자열입니다.

## 인코딩 방법 선택 가이드

```mermaid
flowchart TB
    START["쿼리 값·경로 세그먼트에<br/>외부 입력을 넣어야 한다"]
    Q1{"값을 플레이스홀더<br/>(URI 변수)로 넘길 수 있는가?"}
    Q2{"변수를 누가 채우는가?"}
    A1["URL 템플릿과 변수를<br/>나눠서 넘기면 끝"]
    A2["encode() 먼저,<br/>buildAndExpand() 나중"]
    A3["UriUtils.encode(v, UTF_8) 로<br/>먼저 인코딩하고<br/>build(true) 로 조립"]
    OK["+ 는 %2B, 공백은 %20<br/>어떤 디코더에서도 원본 복원"]

    START --> Q1
    Q1 -->|Yes| Q2
    Q1 -->|No| A3
    Q2 -->|RestClient · WebClient| A1
    Q2 -->|UriComponentsBuilder| A2
    A1 --> OK
    A2 --> OK
    A3 --> OK
```

실무 규칙으로 압축하면 이렇습니다.

1. **`RestClient` 나 `WebClient` 를 쓴다면** URL 템플릿과 변수를 나눠 넘기는 정석 호출만으로 충분합니다. 값을 문자열 연결로 붙이지만 마세요.
2. **`UriComponentsBuilder` 로 직접 조립한다면** 값을 `queryParam("k", v)` 로 박지 말고 `{v}` 플레이스홀더로 넘기고 `encode()` 를 `buildAndExpand()` 보다 먼저 호출합니다. 이렇게 만든 결과는 `toUri()` 로 꺼내 `uri(URI)` 에 넘깁니다. `toUriString()` 으로 꺼내 `uri(String)` 에 넘기면 문자열이 다시 템플릿으로 취급돼 이중 인코딩됩니다. `RestClient` 와 `WebClient` 둘 다 그렇습니다.

   ```java
   URI uri = UriComponentsBuilder.fromUriString("https://example.com/api")
           .queryParam("foo", "{v}")
           .encode()
           .buildAndExpand("a+b c")
           .toUri();

   restClient.get().uri(uri).retrieve().body(String.class);             // foo=a%2Bb%20c
   restClient.get().uri(uri.toString()).retrieve().body(String.class);  // foo=a%252Bb%2520c  이중 인코딩
   ```

3. **값만 따로 인코딩해야 한다면** `UriUtils.encode(value, UTF_8)` 를 쓰고 `build(true)` 로 조립합니다. 같은 클래스의 `encodeQueryParam` 은 `+` 를 통과시킵니다.
4. **`URLEncoder` 는 URL에 쓰지 않습니다.** 폼 바디를 손으로 만드는 경우가 아니라면 맞지 않습니다.
5. **인코딩 책임은 한 곳에만 둡니다.** 어떤 도구도 이중 인코딩을 막아 주지 않습니다. `%20` 을 다시 인코딩하면 `%2520` 이 됩니다.

레거시 코드에서 `RestTemplate` 을 쓰고 있다면 2·3번보다 `EncodingMode` 를 먼저 확인하세요. 기본값이 하위 호환 모드라 템플릿과 변수를 올바르게 나눠 넘겨도 `+` 가 빠져나갑니다.

마지막으로 덧붙이면, `+` 인코딩을 지적하는 이슈가 Spring 트래커에 [2012년](https://github.com/spring-projects/spring-framework/issues/14464)부터 [2019년](https://github.com/spring-projects/spring-framework/issues/23148)까지 반복해서 올라왔고 전부 닫혔습니다. 표준 해석의 차이이기 때문입니다.

그러니 "Spring이 왜 이렇게 만들었나"를 묻는 대신, 내가 보내는 URL을 상대가 어떤 표준으로 읽을 것인가를 먼저 확인하는 편이 빠릅니다.

## 참고 자료

- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986.txt)
- [RFC 1866 — HTML 2.0, 8.2.1 The form-urlencoded Media Type](https://www.rfc-editor.org/rfc/rfc1866.txt)
- [WHATWG URL Standard — application/x-www-form-urlencoded](https://url.spec.whatwg.org/#application/x-www-form-urlencoded)
- [Spring Framework Reference — REST Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- [Spring Framework Reference — URI Links](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-uri-building.html)
- [HierarchicalUriComponents 소스](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/util/HierarchicalUriComponents.java)
- [Inpa Dev — URL / URI / URN 차이점](https://inpa.tistory.com/entry/WEB-%F0%9F%8C%90-URL-URI-%EC%B0%A8%EC%9D%B4)
- [Jim Rennie — Spring's UriComponentsBuilder encoding](https://blog.jimrennie.com/2020-04-01-uri-components-builder-encoding) — 같은 문제를 Spring 5 시절에 정리한 글. "`UriUtils` 가 가장 일관적이며 쿼리 파라미터를 인코딩하는 가장 안전한 방법"이라는 결론도 이 글과 같다
