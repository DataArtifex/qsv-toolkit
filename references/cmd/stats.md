# qsv stats

<small>v30.0.0</small>

```text
Compute summary statistics & infers data types for each column in a CSV.

IMPORTANT: `stats` is heavily optimized for speed. It ASSUMES the CSV is well-formed & UTF-8 encoded.
This allows it to employ numerous performance optimizations (skip repetitive UTF-8 validation, skip
bounds checks, cache results, etc.) that may result in undefined behavior if the CSV is not well-formed.
All these optimizations are GUARANTEED to work with well-formed CSVs.
If you encounter problems generating stats, use `qsv validate` FIRST to confirm the CSV is valid.

NOTE: For MAXIMUM PERFORMANCE, create an index for the CSV first with 'qsv index' to enable multithreading,
or set --cache-threshold option or set the QSV_AUTOINDEX_SIZE environment variable to automatically
create an index when the file size is greater than the specified size (in bytes).

Summary stats include sum, min/max/range, sort order/sortiness, min/max/sum/avg/stddev/variance/cv length,
mean, standard error of the mean (SEM), geometric mean, harmonic mean, stddev, variance, coefficient of
variation (CV), nullcount, n_negative, n_zero, n_positive, max_precision, sparsity,
Median Absolute Deviation (MAD), quartiles, lower/upper inner/outer fences, skewness, median,
cardinality/uniqueness ratio, mode/s & "antimode/s" & percentiles.

Note that some stats require loading the entire file into memory, so they must be enabled explicitly.

By default, the following "streaming" statistics are reported for *every* column:
  sum, min/max/range values, sort order/"sortiness", min/max/sum/avg/stddev/variance/cv length, mean, sem,
  geometric_mean, harmonic_mean,stddev, variance, cv, nullcount, n_negative, n_zero, n_positive,
  max_precision & sparsity.

The default set of statistics corresponds to ones that can be computed efficiently on a stream of data
(i.e., constant memory) and works with arbitrarily large CSVs.

The following additional "non-streaming, advanced" statistics require loading the entire file into memory:
cardinality/uniqueness ratio, modes/antimodes, median, MAD, quartiles and its related measures
(q1, q2, q3, IQR, lower/upper fences & skewness) and percentiles.

When computing "non-streaming" statistics, a memory-aware chunking algorithm is used to dynamically
calculate chunk size based on available memory & record sampling. This SHOULD help process arbitrarily
large "real-world" files by creating smaller chunks that fit in available memory.
However, there is still a chance that the command will run out of memory if the cardinality of
several columns is very high.

Chunk size is dynamically calculated based on the number of logical CPUs detected.
You can override this behavior by setting the QSV_STATS_CHUNK_MEMORY_MB environment variable
(set to 0 for dynamic sizing, or a positive number for a fixed memory limit per chunk,
or -1 for CPU-based chunking (1 chunk = records/number of CPUs)).

"Antimode" is the least frequently occurring non-zero value and is the opposite of mode.
It returns "*ALL" if all the values are unique (with --weight, if all the values are unique
AND have the same weight), and only returns a preview of the first
10 antimodes, truncating after 100 characters (configurable with QSV_ANTIMODES_LEN).

If you need all the antimode values of a column, run the `frequency` command with --limit set
to zero. The resulting frequency table will have all the "antimode" values.

Summary statistics for dates are also computed when --infer-dates is enabled, with DateTime
results in rfc3339 format and Date results in "yyyy-mm-dd" format in the UTC timezone.
Date range, stddev, variance, MAD & IQR are returned in days, not timestamp milliseconds.

Each column's data type is also inferred (NULL, Integer, String, Float, Date, DateTime and
Boolean with --infer-boolean option).
For String data types, it also determines if the column is all ASCII characters.
Unlike the sniff command, stats' data type inferences are GUARANTEED, as the entire file
is scanned, and not just sampled.

Note that the Date and DateTime data types are only inferred with the --infer-dates option
as its an expensive operation to match a date candidate against 19 possible date formats,
with each format, having several variants.

The date formats recognized and its sub-variants along with examples can be found at
https://github.com/dathere/qsv-dateparser?tab=readme-ov-file#accepted-date-formats.

Computing statistics on a large file can be made MUCH faster if you create an index for it
first with 'qsv index' to enable multithreading. With an index, the file is split into chunks
and each chunk is processed in parallel.

As stats is a central command in qsv, and can be expensive to compute, `stats` caches results
in <FILESTEM>.stats.csv & if the --stats-jsonl option is used, <FILESTEM>.stats.csv.data.jsonl
(e.g., qsv stats nyc311.csv will create nyc311.stats.csv; adding --stats-jsonl also creates
nyc311.stats.csv.data.jsonl).
The arguments used to generate the cached stats are saved in <FILESTEM>.stats.csv.json.

If stats have already been computed for the input file with similar arguments and the file
hasn't changed, the stats will be loaded from the cache instead of recomputing it.

These cached stats are also used by other qsv commands (currently `describegpt`, `frequency`,
`joinp`, `pivotp`, `schema`, `sqlp` & `tojsonl`) to work smarter & faster.
If the cached stats are not current (i.e., the input file is newer than the cached stats),
the cached stats will be ignored and recomputed.

Examples:

  # Compute "streaming" statistics for "nyc311.csv"
  qsv stats nyc311.csv

  # Compute all statistics for "nyc311.csv"
  qsv stats --everything nyc311.csv

  # Compute all statistics for "nyc311.tsv" (Tab-separated)
  qsv stats -E nyc311.tsv

  # Compute all stats for "nyc311.tsv", inferring dates using sniff to auto-detect date columns
  qsv stats -E --infer-dates nyc311.tsv

  # Compute all stats for "nyc311.tab", inferring dates only for columns
  #  with "_date" & "_dte" in the column names
  qsv stats -E --infer-dates --dates-whitelist _date,_dte nyc311.tab

  # Compute all stats, infer dates and boolean data types for "nyc311.ssv" file
  qsv stats -E --infer-dates --infer-boolean nyc311.ssv

  # In addition to basic "streaming" stats, also compute cardinality for "nyc311.csv"
  qsv stats --cardinality nyc311.csv

  # Prefer DMY format when inferring dates for the "nyc311.csv"
  qsv stats -E --infer-dates --prefer-dmy nyc311.csv

  # Infer data types only for the "nyc311.csv" file:
  qsv stats --typesonly nyc311.csv

  # Infer data types only, including boolean and date types for "nyc311.csv"
  $ qsv stats --typesonly --infer-boolean --infer-dates nyc311.csv

  # Automatically create an index for the "nyc311.csv" file to enable multithreading
  # if it's larger than 5MB and there is no existing index file:
  qsv stats -E --cache-threshold -5000000 nyc311.csv

  # Auto-create a TEMPORARY index for the "nyc311.csv" file to enable multithreading
  # if it's larger than 5MB and delete the index and the stats cache file after the stats run:
  qsv stats -E --cache-threshold -5000005 nyc311.csv

For more examples, see https://github.com/dathere/qsv/tree/master/resources/test
See also https://github.com/dathere/qsv/wiki/Aggregation-and-Statistics#stats

If the polars feature is enabled, support additional tabular file formats and
compression formats:
  $ qsv stats data.parquet // Parquet
  $ qsv stats data.avro // Avro
  $ qsv stats data.jsonl // JSON Lines
  $ qsv stats data.json (will only work with a JSON Array)
  $ qsv stats data.csv.gz // Gzipped CSV
  $ qsv stats data.tab.zlib // Zlib-compressed Tab-separated
  $ qsv stats data.ssv.zst // Zstd-compressed Semicolon-separated

For more info, see https://github.com/dathere/qsv/blob/master/docs/STATS_DEFINITIONS.md

Usage:
    qsv stats [options] [<input>]
    qsv stats --help

stats options:
    -s, --select <arg>        Select a subset of columns to compute stats for.
                              See 'qsv select --help' for the format details.
                              This is provided here because piping 'qsv select'
                              into 'qsv stats' will prevent the use of indexing.
    -E, --everything          Compute all statistics available.
                              On large files, mode & cardinality tracking dominates
                              memory use. See --mode-cardinality-cap for how to bound it.
    --typesonly               Infer data types only and do not compute statistics.
                              Note that if you want to infer dates and boolean types, you'll
                              still need to use the --infer-dates & --infer-boolean options.

                              BOOLEAN INFERENCING:
    --infer-boolean           Infer boolean data type. This automatically enables
                              the --cardinality option. When a column's cardinality is 2,
                              and the 2 values' are in the true/false patterns specified
                              by --boolean-patterns, the data type is inferred as boolean.
    --boolean-patterns <arg>  Comma-separated list of boolean pattern pairs in the format
                              "true_pattern:false_pattern". Each pattern can be a string
                              of any length. The patterns are case-insensitive. If a pattern
                              ends with a "*", it is treated as a prefix. For example,
                              "t*:f*,y*:n*" will match "true", "truthy", "Truth" as boolean true
                              values so long as the corresponding false pattern (e.g. False, f, etc.)
                              is also matched & cardinality is 2. Ignored if --infer-boolean is false.
                              [default: 1:0,t*:f*,y*:n*]

    --mode                    Compute the mode/s & antimode/s. Multimodal-aware.
                              If there are multiple modes/antimodes, they are separated by the
                              QSV_STATS_SEPARATOR environment variable. If not set, the default
                              separator is "|".
                              Uses memory proportional to the cardinality of each column.
    --cardinality             Compute the cardinality and the uniqueness ratio.
                              This is automatically enabled if --infer-boolean is enabled.
                              https://en.wikipedia.org/wiki/Cardinality_(SQL_statements)
                              Uses memory proportional to the number of unique values in each column.
    --zero-padded-numeric     Add a "zero_padded_numeric" column that is "true" when a column's
                              leading/padding zeros would be lost if it were cast to a number.
                              Qualifies when the inferred type is String AND every non-null value is
                              numeric (an all-digit integer or a zero-padded decimal code), with at
                              least one carrying a leading zero — e.g. US zip codes, barcodes,
                              zero-padded IDs, and zero-padded decimal codes like 007.1, 05.10 (as in
                              ICD-9, Dewey Decimal & Harmonized System classification codes).
                              qsv keeps all of these as text to preserve their leading zeros, so they
                              are not mistakenly loaded/cast as integer/float. Note that ordinary
                              fractions (0.5) and pure trailing-zero codes (7.10) are not flagged.
                              The cell is empty when the column is not zero-padded numeric.
                              Automatically enabled with --everything.

                              NUMERIC & DATE/DATETIME STATS THAT REQUIRE IN-MEMORY SORTING:
                              The following statistics are only computed for numeric & date/datetime
                              columns & require loading & sorting ALL the selected columns' data
                              in memory FIRST before computing the statistics.

    --median                  Compute the median.
                              Loads & sorts all the selected columns' data in memory.
                              https://en.wikipedia.org/wiki/Median
    --mad                     Compute the median absolute deviation (MAD).
                              https://en.wikipedia.org/wiki/Median_absolute_deviation
    --quartiles               Compute the quartiles (using method 3), the IQR, the lower/upper,
                              inner/outer fences and skewness.
                              https://en.wikipedia.org/wiki/Quartile#Method_3
    --percentiles             Compute custom percentiles using the nearest rank method.
                              https://en.wikipedia.org/wiki/Percentile#The_nearest-rank_method
    --percentile-list <arg>   Comma-separated list of percentiles to compute.
                              For example, "5,10,40,60,90,95" will compute percentiles
                              5th, 10th, 40th, 60th, 90th, and 95th.
                              Multiple percentiles are separated by the QSV_STATS_SEPARATOR
                              environment variable. If not set, the default separator is "|".
                              It is ignored if --percentiles is not set.
                              Special values "deciles" and "quintiles" are automatically expanded
                              to "10,20,30,40,50,60,70,80,90" and "20,40,60,80" respectively.
                              [default: 5,10,40,60,90,95]
    --quantile-method <m>     Algorithm used to compute the median, quartiles and custom
                              percentiles. Choices:
                                exact  - load all values into memory and sort (current behavior).
                                         O(N) memory per numeric column, exact deterministic
                                         results.
                                approx - use t-digest (Apache DataSketches port, based on
                                         Dunning's MergingDigest). O(K) memory per numeric column
                                         (K~200 centroids), O(1) quantile reads. Approximate
                                         (~1% rank error, more accurate at the tails).
                                         Restrictions:
                                           * --mad is disabled with a warning under approx.
                                           * --weight is rejected; the upstream datasketches
                                             crate does not expose weighted-update.
                                           * Results may differ slightly across runs with
                                             different --jobs values.
                                           * Requires a little-endian target. Apache
                                             DataSketches does not support big-endian
                                             platforms (e.g., s390x); on those builds,
                                             this choice is rejected.
                              [default: exact]
    --cardinality-method <m>  Algorithm used to compute the --cardinality column. Choices:
                                exact  - track every unique value in a frequency map
                                         (current behavior). O(cardinality) memory per
                                         column. Subject to --mode-cardinality-cap, which
                                         emits the ">=<n>" sentinel on overflow.
                                approx - use HyperLogLog (Apache DataSketches port,
                                         lg_k=12). O(1) memory per column (~5KB),
                                         ~1.5% relative standard error.
                                         Notes:
                                           * --mode-cardinality-cap no longer affects the
                                             cardinality column under approx; the ">=<n>"
                                             sentinel is never emitted.
                                           * The cap STILL governs mode/antimode tracking
                                             (mode columns still emit "*HIGH_CARDINALITY"
                                             on overflow).
                                           * --infer-boolean forces exact (boolean
                                             inference needs cardinality == 2 exactness);
                                             a one-time warning is emitted.
                                           * When modes are computed (with --mode or
                                             with --everything) and no mode cardinality
                                             cap is set, the exact mode tracker counts every
                                             unique value, so that exact count is reported
                                             and no sketch is built. With a cap, the
                                             estimate is used only for columns whose
                                             tracker was dropped.
                                           * The estimate never exceeds the row count.
                                           * Reproducible across PARALLEL --jobs values:
                                             the HLL union used at merge time is
                                             associative and order-invariant, so chunk
                                             completion order does not affect the final
                                             estimate. --jobs 1 never reaches that union
                                             and so can report a different estimate than
                                             a parallel run - pin --jobs when comparing
                                             cardinality across runs.
                                           * Requires a little-endian target. Apache
                                             DataSketches does not support big-endian
                                             platforms (e.g., s390x); on those builds,
                                             this choice is rejected.
                              [default: exact]
    --mode-cardinality-cap <n>  Bound mode-tracking memory on high-cardinality columns.
                              When > 0, if a column's mode tracker grows past <n> UNIQUE
                              values (true cardinality, for both unweighted and weighted
                              runs), qsv drops it and emits sentinel values instead of
                              exact modes and cardinality. The cap is a direct memory
                              bound on the tracker, which stores one entry per unique
                              value.
                              Sentinel output:
                                * mode columns: "*HIGH_CARDINALITY"
                                * cardinality column: ">=<n>" (the ">=" prefix DOES break
                                  downstream parsers expecting a plain integer; cap is
                                  opt-in only).
                              Under --cardinality-method approx, the cardinality column
                              ignores this cap (HLL gives an approximate estimate at
                              fixed memory, ~1.5% RSE) — only mode/antimode columns
                              are gated.
                              Useful on wide tables with many ID/UUID/timestamp columns
                              where tracking exact cardinality is wasted work.
                              For large files, a cap of 10000 combined with
                              "--cardinality-method approx" keeps an approximate
                              cardinality for capped columns. On a 1M-row, 44-column
                              file this cut --everything's peak memory by ~65% and
                              its runtime by half. Parallel runs warn when mode &
                              cardinality tracking may not fit in available memory.
                              [default: 0]

    --round <decimal_places>  Round statistics to <decimal_places>. Rounding is done following
                              Midpoint Nearest Even (aka "Bankers Rounding") rule.
                              https://docs.rs/rust_decimal/latest/rust_decimal/enum.RoundingStrategy.html
                              If set to the sentinel value 9999, no rounding is done.
                              For dates - range, stddev & IQR are rounded to 1e-5 day precision
                              (sub-second), with trailing zeros trimmed in the displayed output.
                              [default: 4]
    --nulls                   Include NULLs in the population size for computing
                              mean and standard deviation.
    --weight <column>         Compute weighted statistics using the specified column as weights.
                              The weight column must be numeric. When specified, all statistics
                              (mean, stddev, variance, median, quartiles, mode, etc.) will be
                              computed using weighted algorithms. The weight column is automatically
                              excluded from statistics computation. Missing or non-numeric weights
                              default to 1.0. Zero and negative weights are ignored and do not
                              contribute to the statistics. The output filename will be
                              <FILESTEM>.stats.weighted.csv to distinguish from unweighted statistics.

                              DATE INFERENCING:
    --infer-dates             Infer date/datetime data types. This is an expensive
                              option and should only be used when you know there
                              are date/datetime fields.
                              Also, if timezone is not specified in the data, it'll
                              be set to UTC.
    --dates-whitelist <list>  The comma-separated, case-insensitive patterns to look for when
                              shortlisting fields for date inferencing.
                              i.e. if the field's name has any of these patterns,
                              it is shortlisted for date inferencing.

                              Special values:
                              * "all" - inspect ALL fields for date/datetime types
                              * "sniff" - use `qsv sniff` to auto-detect date/datetime columns

                              Note that false positive date matches WILL most likely occur
                              when using "all" as unix epoch timestamps are just numbers.
                              Be sure to only use "all" if you know ALL the columns you're
                              inspecting are dates, boolean or string fields.

                              To avoid false positives, preprocess the file first
                              with the `datefmt` command to convert unix epoch timestamp
                              columns to RFC3339 format.

                              When set to "sniff", we do two-stage date inferencing.
                              First running sniff on the input file and then second,
                              only inferring dates for the columns that sniff identifies
                              as date/datetime candidates.
                              This is much faster than "all", and more convenient than
                              manually specifying patterns in the whitelist.
                              [default: sniff]
    --prefer-dmy              Parse dates in dmy format. Otherwise, use mdy format.
                              Ignored if --infer-dates is false.

    --force                   Force recomputing stats even if valid precomputed stats
                              cache exists.
    -j, --jobs <arg>          The number of jobs to run in parallel.
                              This works only when the given CSV has an index.
                              Note that a file handle is opened for each job.
                              When not set, the number of jobs is set to the
                              number of CPUs detected.
    --stats-jsonl             Also write the stats in JSONL format.
                              If set, the stats will be written to <FILESTEM>.stats.csv.data.jsonl.
                              Note that this option used internally by other qsv "smart" commands (see
                              https://github.com/dathere/qsv/blob/master/docs/PERFORMANCE.md#stats-cache)
                              to load cached stats to make them work smarter & faster.
                              You can preemptively create the stats-jsonl file by using this option
                              BEFORE running "smart" commands and they will automatically use it.
    --jsonl                   Emit the stats to stdout as JSON Lines (NDJSON) - one JSON object
                              per column - instead of CSV. This is the same per-column shape
                              the --stats-jsonl sidecar file uses, but streamed to stdout.
                              Respects --output (the NDJSON is written to the file instead).
                              Cannot be combined with --stats-jsonl or --pretty-json.
    --pretty-json             Like --jsonl, but emit a single pretty-printed JSON array of the
                              per-column objects instead of newline-delimited objects.
                              Cannot be combined with --stats-jsonl or --jsonl.
 -c, --cache-threshold <arg>  Controls the creation of stats cache files.
                                * when greater than 1, the threshold in milliseconds before caching
                                  stats results. If a stats run takes longer than this threshold,
                                  the stats results will be cached.
                                * 0 to suppress caching.
                                * 1 to force caching.
                                * a negative number to automatically create an index when
                                  the input file size is greater than abs(arg) in bytes.
                                  If the negative number ends with 5, it will delete the index
                                  file and the stats cache file after the stats run. Otherwise,
                                  the index file and the cache files are kept.
                              [default: 5000]
    --vis-whitespace          Visualize whitespace characters in the output.
                              See https://github.com/dathere/qsv/wiki/Aggregation-and-Statistics#whitespace-markers
                              for the list of whitespace markers.

Common options:
    -h, --help             Display this message
    -o, --output <file>    Write output to <file> instead of stdout.
    -n, --no-headers       When set, the first row will NOT be interpreted
                           as column names. i.e., They will be included
                           in statistics.
    -d, --delimiter <arg>  The field delimiter for READING CSV data.
                           Must be a single character. (default: ,)
    --flexible             Allow records with a varying number of fields.
                           Without this, a "ragged" record (one with more or
                           fewer fields than the header) is an error. With it,
                           extra fields are ignored and a SHORT record
                           contributes no value at all for its missing
                           columns (not even a null), so those columns are computed
                           over fewer observations. Note that field selection
                           stops at the first missing column, so an
                           out-of-order selection (e.g. `3,1`) makes a short
                           record skip columns that ARE present.
    --quote <arg>          The quote character for READING CSV data. When
                           this, --escape or --no-quoting is set to other
                           than its default, an index is not used, so the
                           file is not split into chunks computed in
                           parallel: slower on a large file. [default: "]
    --escape <arg>         The escape character for READING CSV data, for data
                           that escapes quotes as \" instead of "". When not
                           set, quotes are escaped by doubling them.
    --no-quoting           Read quote characters as ordinary data.
    --memcheck             Use CONSERVATIVE heuristics for the in-memory load
                           check (file size vs. available + free_swap × platform
                           factor − headroom), instead of the default NORMAL
                           check (file size vs. total memory − headroom). The
                           CONSERVATIVE check is stricter and trips OOM far
                           more readily. Ignored when computing default,
                           streaming statistics. (See also: QSV_MEMORY_CHECK
                           env var, equivalent to passing --memcheck.)
                           Independently of this flag, the in-memory load
                           check runs whenever stats takes the non-parallel
                           path with non-streaming columns. On OOM (in either
                           NORMAL or CONSERVATIVE mode), qsv auto-creates an
                           index when no index exists (skipped for stdin and
                           for non-default quoting) AND
                           switches to approx quantile + approx cardinality
                           methods (DataSketches t-digest and HyperLogLog)
                           where compatible. The sketch fallback can also
                           fire when an index is already present and the OOM
                           still trips (e.g., when jobs is pinned to 1 on a
                           pre-indexed file). A wwarn is emitted listing the
                           auto-enabled estimators.
                           When modes are computed (with --mode or with the
                           everything option) and no mode cardinality cap is
                           set, approx cardinality is NOT auto-enabled: the exact
                           mode table is kept either way, so it would save
                           nothing. A wwarn suggests --mode-cardinality-cap,
                           which is what bounds that table.
```
