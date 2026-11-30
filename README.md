# Java String

[![Build](https://github.com/SvenWoltmann/java-string/actions/workflows/build.yml/badge.svg)](https://github.com/SvenWoltmann/java-string/actions/workflows/build.yml)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=SvenWoltmann_java-string&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=SvenWoltmann_java-string)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=SvenWoltmann_java-string&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=SvenWoltmann_java-string)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=SvenWoltmann_java-string&metric=security_rating)](https://sonarcloud.io/dashboard?id=SvenWoltmann_java-string)

The code of the HappyCoders.eu articles on strings in Java – one package per article.

## Articles

| Article | Package |
|---|---|
| Java String: Methods, Examples, and How It Works ([English](https://www.happycoders.eu/java/java-string/), [German](https://www.happycoders.eu/de/java/java-string/)) | `eu.happycoders.string.basics.en` (English), `eu.happycoders.string.basics` (German), `eu.happycoders.string.benchmark` (both) |

## Running the code

The code uses Java 25 language features and needs Java 25 or newer. Build it with `mvn package`.

## Java String – `eu.happycoders.string`

The examples of the article are in `eu.happycoders.string.basics`, one class per section with a `main()` method that prints the outputs shown in the article (`Intro`, then `Ch1Creating` to `Ch11Internals`). These classes belong to the German article. The English article uses the same classes in `eu.happycoders.string.basics.en`, with English text wherever the German text is not the point of the example. The `equalsFoldCase()` example is not among them: the method exists since Java 26, and the repository stays on Java 25.

Memory measurements in `eu.happycoders.string.benchmark` (not JMH; class histograms after a full garbage collection):

* `CompactStringsMemory` – 1,000,000 distinct strings of 20 characters, once Latin-1 only, once with a euro sign
* `EqualStringsMemory` – 1,000,000 strings with 1,000 distinct values: as created (`plain`, optionally with `-XX:+UseStringDeduplication`) and interned (`intern`)

```
java -Xmx4g -cp target/benchmarks.jar eu.happycoders.string.benchmark.CompactStringsMemory
java -Xmx4g -XX:NativeMemoryTracking=summary -XX:+UseG1GC -XX:+UseStringDeduplication -cp target/benchmarks.jar eu.happycoders.string.benchmark.EqualStringsMemory plain
java -Xmx4g -XX:NativeMemoryTracking=summary -XX:+UseG1GC -cp target/benchmarks.jar eu.happycoders.string.benchmark.EqualStringsMemory intern
```

JMH benchmarks in the same package (`jmh-jdk27.json` is the first run of 2026-11-25, before the `settled` parameter existed, so its `intern()` figures correspond to `settled=false`; `jmh-jdk27-intern-settled.json` is the rerun of `intern()` with `settled=true` on 2026-11-26):

* `InternBenchmark` – `intern()` against `ConcurrentHashMap.putIfAbsent()` on strings that are already known
* `EqualsBenchmark` – `equals()` against `==`

```
java -jar target/benchmarks.jar "string.benchmark.(Intern|Equals)Benchmark" -rf json -rff results/string/apple-m5-pro/jmh-jdk27.json
java -jar target/benchmarks.jar "InternBenchmark.intern" -p settled=true -rf json -rff results/string/apple-m5-pro/jmh-jdk27-intern-settled.json
```

Results (JDK 27, Apple M5 Pro): `results/string/apple-m5-pro/`
