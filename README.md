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


<!-- happycoders-resources:start -->
<!-- Generated from happycoders-website-astro/data/github-readme by scripts/content/sync-github-readmes.mjs. Edit there, not here. -->

## <br>Additional Resources

### <br>Java Versions PDF Cheat Sheet

**Stay up-to-date** with the latest Java features with this **free** [PDF Cheat Sheet](https://www.happycoders.eu/java-versions/)!

[<img src="/img/java-versions-cheat-sheet-mockup.png" alt="Java Versions PDF Cheat Sheet Mockup" width="468">](https://www.happycoders.eu/java-versions/)

* Avoid lengthy research with this **concise overview of all Java versions from Java 10 to Java 27**.
* **Discover the innovative features** of each new Java version, summarized on a single page.
* **Impress your team** with your up-to-date knowledge of the latest Java version.

👉 [Download the free Java Versions PDF](https://www.happycoders.eu/java-versions/)<br>

_(Hier geht's zur deutschen Version &rarr; [Java-Versionen PDF](https://www.happycoders.eu/de/java-versionen/))_


### <br>The Big O Cheat Sheet

With this **free** [1-page PDF cheat sheet](https://www.happycoders.eu/big-o-cheat-sheet/), you'll always have the **7 most important complexity classes** at a glance.

[<img src="/img/big-o-cheat-sheet-mockup.png" alt="Big O PDF Cheat Sheet Mockup" width="304">](https://www.happycoders.eu/big-o-cheat-sheet/)

* **Always choose the most efficient data structures** and thus increase the performance of your applications.
* **Be prepared for technical interviews** and confidently present your algorithm knowledge.
* **Become a sought-after problem solver** and be known for systematically tackling complex problems.

👉 [Download the free Big O Cheat Sheet](https://www.happycoders.eu/big-o-cheat-sheet/)<br>

_(Hier geht's zur deutschen Version &rarr; [O-Notation Cheat Sheet](https://www.happycoders.eu/de/o-notation-cheat-sheet/))_


### <br>HappyCoders Newsletter
👉 Want to stay on top of modern Java?
Sign up for the [HappyCoders newsletter](https://www.happycoders.eu/newsletter/) – Modern Java: new versions & features, performance, and JVM insights – once a month.

_(Hier geht's zur deutschen Version &rarr; [HappyCoders-Newsletter deutsch](https://www.happycoders.eu/de/newsletter/))_


### <br>🇩🇪 An alle Java-Entwickler:innen, die durch fundierte Kenntnisse über Datenstrukturen besseren Code schreiben wollen

Trage dich jetzt unverbindlich auf die [Warteliste](https://www.happycoders.eu/de/mastering-data-structures-warteliste/) von „Mastering Data Structures in Java“ ein, und erhalte das beste Angebot!

[<img src="/img/mastering-data-structures-product-mockup.png" alt="Mastering Data Structures Mockup" width="640">](https://www.happycoders.eu/de/mastering-data-structures-warteliste/)

👉 [Zur Warteliste](https://www.happycoders.eu/de/mastering-data-structures-warteliste/)
<!-- happycoders-resources:end -->
