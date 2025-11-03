promise-utils
=============

[![Build Status](https://circleci.com/gh/blend/promise-utils.svg?style=shield)](https://circleci.com/gh/blend/promise-utils)
[![Coverage Status](https://coveralls.io/repos/github/blend/promise-utils/badge.svg?branch=master)](https://coveralls.io/github/blend/promise-utils?branch=master)
![Minzipped size](https://img.shields.io/bundlephobia/minzip/blend-promise-utils.svg)

Promise-utils is a dependency-free JavaScript/TypeScript library that
provides Lodash-like utility functions for dealing with native ES6
promises.

## Features

- **Controlled Concurrency**: Process collections with configurable parallelism (`map`, `mapLimit`, `mapSeries`)
- **Robust Error Handling**: Aggregate errors from multiple operations (`settleAll`, `all`)
- **Fault Tolerance with Async Predicates**: Retry transient failures with synchronous or asynchronous retry logic (`retry`, `until`)
  - The `isRetryable` predicate now supports async functions, enabling dynamic retry decisions based on external services, database queries, or other async operations
  - Maintains full backward compatibility with synchronous predicates
- **Performance Optimization**: Cache async operation results with TTL support (`memoize`)
- **Flow Control**: Add delays, timeouts, and event loop management (`delay`, `timeout`, `immediate`)

## Installation

```
$ npm install blend-promise-utils
```

## Usage Example

```js
const promiseUtils = require('blend-promise-utils')
const { promises: fs } = require('fs')
const request = require('request-promise-native');
const isEmpty = require('lodash.isempty');

const MS_IN_SECOND = 1000;

async function main() {
  const cachedResponse = promiseUtils.memoize(
    async (contents) => request(contents.url),
    contents => contents.url,
    15 * MS_IN_SECOND // contents could change
  );

  const fileContents = await promiseUtils.map(
    ['file1', 'file2', 'file3'],
    async fileName => {
      const rawData = await fs.readFile(fileName);
      return JSON.parse(rawData);
    },
  );

  while (true) {
    await promiseUtils.delay(150); // avoid slamming CPU

    await promiseUtils.mapSeries(
      fileContents,
      async contents => {
        const remoteData = await cachedResponse(contents);

        const { results, errors } = await promiseUtils.settleAll([
          asyncFunction1(),
          asyncFunction2(),
          asyncFunction3(),
        ]);

        if (!isEmpty(errors)) {
          throw new Error(`Unable to settle all functions: ${JSON.stringify(errors)}`);
        } else {
          return results;
        }
      }
    )
  }

  await promiseUtils.retry(flakyFunction, {
    maxAttempts: 3,
    delayMs: 150,
    isRetryable: async (err) => {
      // Check external service to determine if error is retryable
      const status = await checkServiceStatus();
      return status.isRetryable && err.code === 'ECONNRESET';
    }
  })(flakyFunctionArgument);

  await promiseUtils.timeout(longFunction, 60 * MS_IN_SECOND)(longFunctionArgument);
}

main()
```

## API

- [Documentation][2]
- [Past versions][3]

## Test

```
$ npm test
```

## Documentation

Build docs
```
$ make docs
```

Push docs to Github
```
$ make push-docs
```

## License

[MIT](LICENSE)

[1]: https://blend.github.io/promise-utils
[2]: https://blend.github.io/promise-utils/latest/
[3]: https://blend.github.io/promise-utils/versions.html
