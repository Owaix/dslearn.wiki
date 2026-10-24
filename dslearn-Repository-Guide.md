# dslearn Repository Guide

`dslearn` is a JavaScript and TypeScript library of data structures, with runnable examples and documentation for learning how the structures work and when to use them.

## Data Structures

The package exports 13 structures:

- **Linear:** `LinkedList`, `DoublyLinkedList`, `Stack`, `Queue`, `Deque`
- **Hash-based:** `HashTable`, `PriorityQueue`, `DisjointSet`
- **Trees and strings:** `BinarySearchTree`, `MinHeap`, `MaxHeap`, `Trie`
- **Graphs:** `Graph`

The public exports are collected in [`src/index.ts`](https://github.com/Owaix/dslearn/blob/master/src/index.ts). See the [README](https://github.com/Owaix/dslearn/blob/master/README.md) for each structure's API, return values, edge cases, and complexity.

## Install and Use

Install the published package:

```sh
npm install dslearn
```

Import the structures you need:

```ts
import { Graph, MinHeap, Queue } from "dslearn";

const arrivals = new Queue<string>();
arrivals.enqueue("ticket-1");

const deadlines = new MinHeap<number>();
deadlines.insert(30);

const routes = new Graph<string>();
routes.addEdge("helpdesk", "server-room");
```

The library supports Node.js 18 and newer. Development and test scripts require Node.js 20 or newer.

## Repository Layout

- `src/` contains the TypeScript implementations and public exports.
- `tests/` contains the Vitest unit tests.
- `examples/` contains runnable examples, including a support-desk simulation using all 13 structures.
- `docs/` contains the learning path and contribution and publishing guides.
- `website/` contains the static documentation site and its build script.
- `benchmarks/` contains informational performance comparisons.

## Development

Install dependencies and run the full validation suite:

```sh
npm ci
npm run validate
```

`npm run validate` checks formatting and lint, runs the tests, and builds the TypeScript package.

To run the examples after building:

```sh
npm run build
node examples/all-structures.mjs
npm run learn
```

To build and preview the website:

```sh
npm ci --prefix website
npm run build --prefix website
node website/serve.mjs
```

The documentation site is generated into `website/public/`. Its source content comes from the README and Markdown files in `docs/`.

## Contributing

Keep changes focused, add tests for new or changed public behavior, and run `npm run validate` before opening a pull request. See [CONTRIBUTING.md](https://github.com/Owaix/dslearn/blob/master/CONTRIBUTING.md) for the repository workflow.
