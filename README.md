# Awesome Test Acceleration

A curated list of open source tools and guides for making test suites run faster, locally and in CI.

A slow test suite costs time twice: developers wait for it before they can move on, and CI machines run it again on every change. Most of that time goes on a few things that can be fixed without rewriting the tests. Tests that could run side by side run one after another; the whole suite runs when a change only touched one corner of the code; every run pays to start an interpreter, load the framework and collect tests from scratch; a few slow tests or slow database fixtures dominate the total; and flaky tests force whole pipelines to be re-run. This list collects tools for each of those problems: parallel runners, runners that stay warm between runs, test selection based on what changed, splitting suites across CI machines, faster test databases, profilers for slow tests and tools for handling flaky tests. It covers several languages, including Python, JavaScript and TypeScript, Rust, Go, Ruby and the JVM.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Parallel and distributed test runners](#parallel-and-distributed-test-runners)
- [Fast-start and warm test runners](#fast-start-and-warm-test-runners)
- [Test selection and impact analysis](#test-selection-and-impact-analysis)
- [Splitting tests across CI machines](#splitting-tests-across-ci-machines)
- [Faster test databases and services](#faster-test-databases-and-services)
- [Profiling slow tests](#profiling-slow-tests)
- [Flaky tests and re-runs](#flaky-tests-and-re-runs)
- [Guides and documentation](#guides-and-documentation)
- [Related lists](#related-lists)

## Parallel and distributed test runners

- [AVA](https://github.com/avajs/ava) - Node.js test runner that runs each test file in its own process, in parallel.
- [cargo-nextest](https://github.com/nextest-rs/nextest) - Test runner for Rust that runs each test in its own process, in parallel, and can partition a test run across CI machines.
- [ci-queue](https://github.com/Shopify/ci-queue) - Distributes Ruby and Python tests across many CI workers through a shared queue, with retries for failing tests.
- [gtest-parallel](https://github.com/google/gtest-parallel) - Script that runs GoogleTest binaries in parallel across test cases.
- [Mocha](https://github.com/mochajs/mocha) - JavaScript test framework for Node.js and the browser, with a parallel mode that runs test files in worker processes.
- [parallel_tests](https://github.com/grosser/parallel_tests) - Runs RSpec, Test::Unit, Minitest and Cucumber suites across several processes on one machine.
- [pytest-xdist](https://github.com/pytest-dev/pytest-xdist) - pytest plugin that spreads tests across several CPUs or machines.
- [test-queue](https://github.com/tmm1/test-queue) - Parallel test runner for Ruby CI environments that hands out tests from a central queue.
- [Vitest](https://github.com/vitest-dev/vitest) - Test framework built on Vite that runs test files in parallel workers and re-runs only affected tests in watch mode.

## Fast-start and warm test runners

- [rjest](https://github.com/neul-labs/rjest) - Jest-compatible test runner with a background Rust daemon that caches transforms and keeps Node.js workers warm between runs (maintained by the list authors).
- [rpytest](https://github.com/neul-labs/rpytest) - Drop-in pytest replacement written in Rust that keeps a Python daemon warm to cut start-up and collection time on repeated runs (maintained by the list authors).
- [Spring](https://github.com/rails/spring) - Rails application preloader that keeps the app in memory so tests and other commands start faster.
- [uvu](https://github.com/lukeed/uvu) - Lightweight test runner for Node.js and the browser with a small start-up cost.

## Test selection and impact analysis

- [Ekstazi](https://github.com/gliga/ekstazi) - Regression test selection tool for Java that runs only the tests affected by code changes since the last run.
- [Nx](https://github.com/nrwl/nx) - Monorepo build tool that runs tests only for projects affected by a change and caches their results.
- [pytest-picked](https://github.com/anapaulagomes/pytest-picked) - pytest plugin that runs tests related to files changed according to Git.
- [pytest-testmon](https://github.com/tarpas/pytest-testmon) - pytest plugin that tracks which code each test executes and selects only tests affected by changed files.

## Splitting tests across CI machines

- [cypress-split](https://github.com/bahmutov/cypress-split) - Splits Cypress spec files across parallel CI machines.
- [Knapsack](https://github.com/KnapsackPro/knapsack) - Ruby gem that splits tests across parallel CI nodes based on recorded test timings.
- [pytest-split](https://github.com/jerry-git/pytest-split) - pytest plugin that splits a suite into sub-suites of roughly equal run time based on stored durations.

## Faster test databases and services

- [pgtestdb](https://github.com/peterldowns/pgtestdb) - Go library that gives each test its own PostgreSQL database cloned from a migrated template, so tests can run in parallel.
- [pytest-postgresql](https://github.com/dbfixtures/pytest-postgresql) - pytest plugin that provides PostgreSQL fixtures, with template databases to speed up per-test setup.
- [Testcontainers for Go](https://github.com/testcontainers/testcontainers-go) - Go library for starting throwaway containers such as databases and message brokers from tests.
- [Testcontainers for Java](https://github.com/testcontainers/testcontainers-java) - Java library for running throwaway containers from JUnit tests, with an option to reuse containers between runs.
- [Testcontainers for Python](https://github.com/testcontainers/testcontainers-python) - Python library for starting throwaway Docker containers from tests.

## Profiling slow tests

- [pytest-plugins](https://github.com/man-group/pytest-plugins) - Collection of pytest plugins that includes pytest-profiling, which profiles test runs and draws call graphs.
- [TestProf](https://github.com/test-prof/test-prof) - Toolbox for finding and fixing slow parts of Ruby test suites, such as expensive factories and fixtures.

## Flaky tests and re-runs

- [flaky](https://github.com/box/flaky) - pytest and nose plugin that re-runs tests marked as flaky instead of failing the whole run.
- [gotestsum](https://github.com/gotestyourself/gotestsum) - Runner for go test with readable output, JUnit XML and an option to re-run only failed tests.
- [pytest-randomly](https://github.com/pytest-dev/pytest-randomly) - pytest plugin that shuffles test order and resets random seeds, which exposes tests that depend on each other before they are run in parallel.
- [pytest-rerunfailures](https://github.com/pytest-dev/pytest-rerunfailures) - pytest plugin that re-runs failed tests a set number of times.
- [Test Retry Gradle plugin](https://github.com/gradle/test-retry-gradle-plugin) - Gradle plugin that retries failed tests so one flaky test does not fail the build.

## Guides and documentation

- [Bazel test encyclopedia](https://bazel.build/reference/test-encyclopedia) - Reference for how Bazel runs, shards and caches tests.
- [Go command: test caching](https://pkg.go.dev/cmd/go) - Documentation of the go command, including how go test caches results of unchanged packages.
- [Gradle performance guide](https://docs.gradle.org/current/userguide/performance.html) - Gradle guide that covers parallel test execution and forking options.
- [Jest CLI options](https://jestjs.io/docs/cli) - Jest's reference for options such as shard, onlyChanged and maxWorkers.
- [JUnit parallel execution](https://docs.junit.org/current/user-guide/#writing-tests-parallel-execution) - JUnit user guide section on running tests in parallel.
- [Maven Surefire fork and parallel options](https://maven.apache.org/surefire/maven-surefire-plugin/examples/fork-options-and-parallel-execution.html) - Surefire documentation on running JVM tests in parallel and in forked processes.
- [nextest partitioning](https://nexte.st/docs/ci-features/partitioning/) - Guide to splitting a Rust test run across CI jobs with cargo-nextest.
- [Playwright sharding](https://playwright.dev/docs/test-sharding) - Guide to splitting Playwright tests across machines and merging the reports.
- [pytest-xdist documentation](https://pytest-xdist.readthedocs.io/en/stable/) - Documentation for distributing pytest runs, including scheduling modes.
- [Vitest improving performance](https://vitest.dev/guide/improving-performance) - Vitest guide to isolation, pools and sharding settings that affect run time.

## Related lists

- [Awesome Jest](https://github.com/jest-community/awesome-jest) - Curated list of Jest packages and resources.
- [Awesome pytest](https://github.com/augustogoulart/awesome-pytest) - Curated list of pytest plugins and resources.
- [Awesome Testing](https://github.com/TheJambo/awesome-testing) - Curated list of software testing resources.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Neul Labs, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
