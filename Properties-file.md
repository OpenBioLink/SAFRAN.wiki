The properties file should have the following format:
```
{KEY} = {VALUE}
{KEY} = {VALUE}
...
```

* [General properties](https://github.com/OpenBioLink/IRIFAB/wiki/Properties-file#general-properties)
* [Performance properties](https://github.com/OpenBioLink/IRIFAB/wiki/Properties-file#performance-properties)
* [Trial properties](https://github.com/OpenBioLink/IRIFAB/wiki/Properties-file#trial-properties)


An example of a properties file can be found [here](https://raw.githubusercontent.com/OpenBioLink/IRIFAB/master/resources/binaries/config-apply.properties).


## General properties

| Key                           | Value type     | Description                                                  | Default                         |
| ----------------------------- | -------------- | ------------------------------------------------------------ | ------------------------------- |
| PATH_TRAINING                 | Valid path     | Path to the training triples, can be absolute or relative to application | "train.txt" (relative to exe)   |
| PATH_TEST                     | Valid path     | Path to the test triples, can be absolute or relative to application | "test.txt" (relative to exe)    |
| PATH_VALID                    | Valid path     | Path to the validation triples, can be absolute or relative to application | "valid.txt" (relative to exe)   |
| PATH_RULES                    | Valid path     | Path to the rule set, can be absolute or relative to application | "rules" (relative to exe)       |
| PATH_OUTPUT                   | Valid path     | Path to the output file, can be absolute or relative to application (Output file is created, if it already exists it is overwritten) | "predictions" (relative to exe) |
| DISCRIMINATION_BOUND          | Integer        | Returns only results for head or tail computation if the results set has less elements than this bound. The idea is that any results set which has more elements is anyhow not useful for a top-k ranking.  Should be set to a value thats higher than the k of the requested top-k (however, the higher the value the more runtime is required) | 1000                            |
| UNSEEN_NEGATIVE_EXAMPLES      | Integer        | The number of negative examples for which we assume that they exist, however, we have not seen them. Rules with high coverage are favored the higher the chosen number. | 5                               |
| TOP_K_OUTPUT                  | Integer        | The top-k results that are after filtering kept in the results. | 10                              |
| WORKER_THREADS                | Integer        | Amount of threads that are started to compute the ranked results. | 3                               |
| THRESHOLD_CORRECT_PREDICTIONS | Integer        | The threshold for the number of correct prediction created with the refined rule. | 2                               |
| THRESHOLD_CONFIDENCE          | Floating point | The threshold for the confidence of the refined rule         | 0.001                           |
| FAST                          | [0\|1]         | If 0 the original rule engine is used (for each testtriple -> for each rule)<br />If 1 a faster version is used which caches intermediate results and requires more memory | 0                               |
| DISCRIMINATION_UNIQUE         | [0\|1]         | If 1 the unique results are calculated before discrimination.  (Original 1, More performant: 0) | 1                               |
| INTERMEDIATE_DISCRIMINATION   | [0\|1]         | If 1 not only the final results are discriminated, but also intermediate results, see DISCRIMINATION_BOUND | 0                               |

## Performance properties

| Key                         | Value type | Description                                                  | Default |
| --------------------------- | ---------- | ------------------------------------------------------------ | ------- |
| FAST                        | [0\|1]     | If 0 the original rule engine is used (for each testtriple -> for each rule)<br />If 1 a faster version is used which caches intermediate results and requires more memory | 0       |
| DISCRIMINATION_UNIQUE       | [0\|1]     | If 1 the unique results are calculated before discrimination.  (Original 1, More performant: 0) | 1       |
| INTERMEDIATE_DISCRIMINATION | [0\|1]     | If 1 not only the final results are discriminated, but also intermediate results, see DISCRIMINATION_BOUND | 0       |

## Trial properties

| Key              | Value type           | Description                                                  | Default                             |
| ---------------- | -------------------- | ------------------------------------------------------------ | ----------------------------------- |
| TRIAL            | [0\|1]               | If set to 1, rules are only applied to a representative sample of all testtriples, sample size is calculated according to CONFIDENCE_LEVEL and MARGIN_OF_ERROR | 0                                   |
| PATH_TEST_SAMPLE | Valid path           | Path to the testtriples of the sample (Used for evaluation), can be absolute or relative to application (file is created, if it already exists it is overwritten) | "test_sample.txt" (relative to exe) |
| CONFIDENCE_LEVEL | [80\|85\|90\|95\|99] | Confidence level of evaluation results                       | 95                                  |
| MARGIN_OF_ERROR  | Integer (Percent)    | Margin of error +- of evaluation results                     | 5                                   |

