# Obtaining cost / score

Since cost and objective score per step are critical for workflow optimization,
we have provided a method to obtain the cost in terms of time and allowed the user
to specify the method in which score is obtained. Both of these values are stored
in [Datajoint](https://datajoint.github.io/), which is launched in a docker container with the docker-compose command. This takes place in the workflow definition. An example can be seen below, which is taken from the xbrain workflow.

```yaml
membrane_classify:
        run: ../../../../saber/xbrain/tools/membrane_classify_nos3.cwl
        in:
            input: boss_pull/pull_output
            output_name: membrane_classify_output_name
            classifier: classifier
            ram_amount: ram_amount
            num_threads: num_threads
           
        out: [membrane_probability_map]
        hints: 
            saber:
                  score_format: '{} Average OOB: {score}'
```

If you are familiar with Python, you might recognize the score format as a format string. This is the format used by the Python [Parse](https://pypi.org/project/parse/) package. This format is matched with the logs of the tool that it is placed under. In this example, the score format would match with the line in the membrane classify stdout stream:

`INFO lazyflow.classifiers.parallelVigraRfLazyflowClassifier: Training complete. Average OOB: 0.005116627377897277`

returning the score `0.005116627377897277`. Notice that `{}` functions as a wildcard, allowing you to ignore things that don't matter (such as `INFO` and the name of the class outputting this line). `{score}` is necessary, as that is what SABER uses as the identifier. The score value must be able to be cast to a float.

More information about optimizing a workflow can be found in the [running a job section](https://github.com/aplbrain/saber-private/wiki/Jobs).
