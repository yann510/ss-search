# ss-search

This library was generated with [Nx](https://nx.dev).

## Install

- npm:

```bash
npm i ss-search
```

- Deno (JSR):

```bash
deno add jsr:@yann510/ss-search
```

## Usage

```ts
// Node / Bundlers
import { search } from 'ss-search'

// Deno
import { search } from 'jsr:@yann510/ss-search'

const results = search(
  [{ title: 'hello world' }, { title: 'bonjour monde' }],
  ['title'],
  'hello',
)
```

## Building

Run `nx build ss-search` to build the library.

## Running unit tests

Run `nx test ss-search` to execute the unit tests via [Jest](https://jestjs.io).
