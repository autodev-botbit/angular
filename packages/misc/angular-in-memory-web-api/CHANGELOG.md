# "angular-in-memory-web-api" versions

> This in-memory-web-api exists primarily to support the Angular documentation.
> It is not supposed to emulate every possible real world web API and is not intended for production use.
>
> Most importantly, it is **_always experimental_**.

We will make breaking changes and we won't feel bad about it
because this is a development tool, not a production product.
We do try to tell you about such changes in this `CHANGELOG.md`
and we fix bugs as fast as we can.

<a id="0.11.0"></a>

## 0.11.0 (2020-05-13)

- update to support Angular v10.
- no functional changes.

<a id="0.9.0"></a>

## 0.9.0 (2019-06-20)

- update to support Angular version 8.x and forward
- no functional changes

<a id="0.8.0"></a>

## 0.8.0 (2018-12-06)

- remove `@angular/http` support
- no functional changes

**BREAKING CHANGE**
This version no longer supports any functionality for `@angular/http`. Please use
`@angular/common/http` instead.

<a id="0.7.0"></a>

## 0.7.0 (2018-10-31)

- update to support Angular v7.
- no functional changes

<a id="0.6.1"></a>

## 0.6.1 (2018-05-04)

- update to Angular and RxJS v6 releases

<a id="0.6.0"></a>

## 0.6.0 (2018-03-22)

_Migrate to Angular v6 and RxJS v6 (rc and beta)_

Note that this release is pinned to Angular "^6.0.0-rc.0" and RxJS "^6.0.0-beta.1".
Will likely update again when they are official.

**BREAKING CHANGE**
This version depends on RxJS v6 and is not backward compatible with earlier RxJS versions.

<a id="0.5.4"></a>

## 0.5.4 (2018-03-09)

Simulated HTTP error responses were not delaying the prescribed time when using RxJS `delay()`
because it was short-circuited by the ErrorResponse.
New `delayResponse` function does it right.
Should not break you unless you incorrectly expected no delay for errors.

Also, this library no longer calls RxJS `delay()` which may make testing with it easier
(Angular TestBed does not handle RxJS `delay()` well because that operator uses `interval()`).

Also fixes type error (issue #180).

<a id="0.5.3"></a>

## 0.5.3 (2018-01-06)

Can make use of `HttpParams` which yields a `request.urlWithParams`.
Added supporting `HeroService.searchHeroes(term: string)` and test.

<a id="0.5.2"></a>

## 0.5.2 (2017-12-10)

No longer modify the request data coming from client. Fixes #164

<a id="0.5.1"></a>

## 0.5.1 (2017-10-21)

Support Angular v5.

<a id="0.5.0"></a>

## 0.5.0 (2017-10-05)

**BREAKING CHANGE**: HTTP response data no longer wrapped in object w/ `data` property by default.

In this release, the `dataEncapsulation` configuration default changed from `false` to `true`. The HTTP response body holds the data values directly rather than an object that encapsulates those values, `{data: ...}`. This is a **breaking change that affects almost all existing apps!**

Changing the default to `false` is a **breaking change**. Pre-existing apps that did not set this property explicitly will be broken because they expect encapsulation and are probably mapping
the HTTP response results from the `data` property like this:

```
  .map(data => data.data as Hero[])
```

**To migrate, simply remove that line everywhere.**

If you would rather keep the web api's encapsulation, `{data: ...}`, set `dataEncapsulation` to `true` during configuration as in the following example:

```
HttpClientInMemoryWebApiModule.forRoot(HeroInMemDataService, { dataEncapsulation: true })
```

We made this change because

1. Almost everyone seems to hate the encapsulation

2. Encapsulation requires mapping to get the desired data out. With old `Http` that isn't _too_ bad because you needed to map to get data anyway (`res => res.json()`). But it is really ugly for `HttpClient` because you can't use the type HTTP method type parameter (e.g., `get<entity-type>`) and you have to map out of the data property (`.map(data => data.data as Hero[]`). That extra step requires explanations that distract from learning `HttpClient` itself.
   Now you just write `http.get<Hero[]>()` and you've got data (please add error handling).

3. While you could have turned off encapsulation with configuration as of v.0.4, to do so took yet another step that you'd have to discover and explain. A big reason for the in-mem web api is to make it easy to introduce and demonstrate HTTP operations in Angular. The _out-of-box_ experience is more important than avoiding a breaking change.

4. The [security flaw](https://stackoverflow.com/questions/3503102/what-are-top-level-json-arrays-and-why-are-they-a-security-risk)
   that prompted encapsulation seems to have been mitigated by all (almost all?) the browsers that can run an Angular (v2+) app. We don't think it's needed anymore.

5. A most real world APIs today will not encapsulate; they'll return the data in the body without extra ceremony.

<a id="0.4.6"></a>

## 0.4.6 (2017-09-13)

- improves README
- updates v0.4.0 entry in the CHANGELOG to describe essential additions to SystemJS configuration.
- no important functional changes.

<a id="0.4.5"></a>

## 0.4.5 (2017-09-11)

Feature - offer separate `HttpClientInMemoryWebApiModule` and `HttpInMemoryWebApiModule`.

closes #140

<a id="0.4.4"></a>

## 0.4.4 (2017-09-11)

closes #136

A **breaking change** if you expected `genId` to generate ids for a collection
with non-numeric `item.id`.

<a id="0.4.3"></a>

## 0.4.3 (2017-09-11)

Refactoring for clarity and to correctly reflect intent.
A **breaking change** only if your customizations depend directly and explicitly on `RequestInfo` or the `get`, `delete`, `post`, or `put` methods.

- replace all `switchMap` with `concatMap` because, in all previous uses of `switchMap`,
  I really meant to wait for the source observable to complete _before_ beginning the inner observable whereas `switchMap` starts the inner observable right away.

- restored `collection` to the `RequestInfo` interface and set it in `handleRequest_`
- `get`, `delete`, `post`, and `put` methods get the `collection` from `requestInfo`; simplifies their signatures to one parameter.

<a id="0.4.2"></a>

## 0.4.2 (2017-09-08)

- Postpones the in-memory database initialization (via `resetDb`) until the first HTTP request.

- Your `createDb` method _can_ be asynchronous.
  You may return the database object (synchronous), an observable of it, or a promise of it. Issue #113.

- fixed some rare race conditions.

<a id="0.4.1"></a>

## 0.4.1 (2017-09-08)

**Support PassThru.**

The passthru feature was broken by 0.4.0

- add passthru to both `Http` and `HttpClient`
- test passThru feature with jasmine-ajax mock-ajax plugin
  to intercept Angular's attempt to call browser's XHR
- update devDependency packages
- update karma.conf with jasmine-ajax plugin

<a id="0.4.0"></a>

## 0.4.0 (2017-09-07)

**Theme: Support `HttpClient` and add tests**.
See PR #130.

The 0.4.0 release was a major overhaul of this library.

You don't have to change your existing application _code_ if your app uses this library without customizations.

But this release's **breaking changes** affect developers who used the customization features or loaded application files with SystemJS.

**BREAKING CHANGES**: Massive refactoring.
Many low-level and customization options have changed.
Apps that stuck with defaults should be (mostly) OK.

If you're loading application files with **SystemJS** (as you would in a plunker), see the [instructions below](#v-0-4-systemjs).

- added support for `HttpClient` -> renaming of backend service classes
- added tests
- refactor existing code to support tests
- correct bugs and clarify choices as result of test
- add some configuration options
  - dataEncapsulation
  - delay
  - passThruUnknownUrl
  - apiBase
  - host
  - rootPath
- improved error handling
- better TypeScript types
- improved documentation