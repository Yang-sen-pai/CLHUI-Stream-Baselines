# Cross-level high-utility itemset mining: comparison executables

This package contains five independently runnable Java executables for the comparison methods adapted to sliding-window cross-level high-utility itemset mining with batch-dependent signed profits and a relative utility threshold. These are experimental reimplementations and adaptations of the cited methods.

## Executables and original publications

| Directory and JAR name | Search type | Original publication |
|---|---|---|
| CLHUN_final | Exact | [CLHUN (2025)](https://doi.org/10.1109/TKDE.2025.3579746) |
| SHUIM-EHO | Stochastic | [SHUIM-EHO (2025)](https://doi.org/10.1007/s10115-024-02288-z) |
| SHUIM-CS | Stochastic | [SHUIM-CS (2026)](https://doi.org/10.1007/s10115-026-02900-4) |
| TKCUN-Relative (TKCUN-R) | Exact | [TKCUN (2026)](https://doi.org/10.1007/s10115-026-02722-4) |
| TKCCLHM-Relative (TKCCLHM-R) | Exact | [TKCCLHM (2024)](https://doi.org/10.1007/s10115-023-02045-8) |

The two relative-threshold adaptations enumerate threshold-qualified patterns. Please cite the corresponding original publications when using these implementations.

## Downloads

Download Baseline-Algorithms-v1.0.0.zip and extract it to obtain the executable folders, example inputs and integrity manifest. Each JAR is also available individually in the repository root.

## Requirements and input format

Java 21 is required. From the extracted package directory, use the commands below. Three UTF-8 text inputs are required: transactions (`tid item:quantity ...`), taxonomy (`parent child`), and batch profits (`Batch n` followed by `leaf signed_integer_profit` lines, with batch numbering starting at zero). A synthetic six-transaction example is included; it requires no external dataset.

The `batchSize` option is the number of transactions per batch, `windowSize` is the number of batches per sliding window, and `relativeMinUtilRatio` is the relative threshold. Zero for `maxTransactions` or `maxWindowCount` lets the executable process its input without that limit. The window threshold is the rounded product of the relative threshold and total positive leaf utility, with a minimum of one. For the stochastic methods, `popSize`, `maxIter` and `randomSeed` control the search budget and random run. The main benchmark used seeds 20260836 through 20260840; run each exact method once for a given configuration.

## Example commands

```sh
java -Xmx6g -jar CLHUN_final/CLHUN_final.jar --transactionFile=examples/stream.txt --taxonomyFile=examples/taxonomy.txt --profitFile=examples/profit.txt --outputFile=CLHUN_final.txt --batchSize=2 --windowSize=2 --maxTransactions=0 --maxWindowCount=0 --useRelativeMinUtil=true --relativeMinUtilRatio=0.5 --window=0 --verifyExact=false
java -Xmx6g -jar SHUIM-EHO/SHUIM-EHO.jar --transactionFile=examples/stream.txt --taxonomyFile=examples/taxonomy.txt --profitFile=examples/profit.txt --outputFile=SHUIM-EHO.csv --batchSize=2 --windowSize=2 --maxTransactions=0 --maxWindowCount=0 --useRelativeMinUtil=true --relativeMinUtilRatio=0.5 --popSize=30 --maxIter=30 --randomSeed=20260836
java -Xmx6g -jar SHUIM-CS/SHUIM-CS.jar --transactionFile=examples/stream.txt --taxonomyFile=examples/taxonomy.txt --profitFile=examples/profit.txt --outputFile=SHUIM-CS.csv --batchSize=2 --windowSize=2 --maxTransactions=0 --maxWindowCount=0 --useRelativeMinUtil=true --relativeMinUtilRatio=0.5 --popSize=30 --maxIter=30 --randomSeed=20260836
java -Xmx6g -jar TKCUN-Relative/TKCUN-Relative.jar --transactionFile=examples/stream.txt --taxonomyFile=examples/taxonomy.txt --profitFile=examples/profit.txt --outputFile=TKCUN-Relative.txt --batchSize=2 --windowSize=2 --maxTransactions=0 --maxWindowCount=0 --relativeMinUtilRatio=0.5
java -Xmx3g -jar TKCCLHM-Relative/TKCCLHM-Relative.jar --transactionFile=examples/stream.txt --taxonomyFile=examples/taxonomy.txt --profitFile=examples/profit.txt --outputFile=TKCCLHM-Relative.csv --batchSize=2 --windowSize=2 --maxTransactions=0 --maxWindowCount=0 --relativeMinUtilRatio=0.5
```

The example has two processed windows with positive utility 58 and 71 and minimum utilities 29 and 36. The five packaged executables were tested on this example with Java 21 and a 512 MiB heap. All returned the itemsets and utilities in `examples/expected.csv` for this seed. Output order and runtime can vary. The stochastic methods do not guarantee exhaustive discovery on arbitrary inputs. Each executable reports its own timing and memory measurement in its console summary.

## Version and integrity

The SHA-256 manifest identifies the packaged executable versions. Timing depends on the execution environment. This distribution consists of executable binaries and example inputs.

