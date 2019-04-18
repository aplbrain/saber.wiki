So you know how to run a workflow. However, sometimes its necessary to run multiple versions of the workflow at the same time with different parameters. One example of a case for this is a parameter sweep for optimization. Another example is splitting up a large dataset into smaller pieces for rapid parallel processing. Finally, it might also be necessary to optimize over a set of hyperparameters. SABER supports all of these use cases through parameter sweeps.

Parameter sweeps can easily be added to a workflow by creating a yaml file. It is easiest to see the format of this yaml file by using examples.

### Example 1. Blocking

This example sweeps the values `xmin` and `xmax` from `0` to `10000` by steps of `100`.

```yaml
x:
    range:
        start: 0
        stop: 10000
        step: 100
    parameters:
        min: xmin
        max: xmax
    steps:
        - step_1
        - step_2
```

`x` : The name of the swept variable. This is completely arbitrary, and does not have to be related to the variables used in the CWL workflow.

`range` : This defines the range of the variable. It starts at `start` and increments by `step` until it reaches `stop`.

`parameters` : These are the parameters that are actually going to be passed to the workflow. `min` is the parameter that corresponds to the smallest value of the block, and `max` is the parameter that corresponds to the maximum value of the block. The two are related by `min + step = max`

`steps` : These are the steps that are affected in the workflow. Note that these names should match the ones defined in the workflow CWL.

### Example 2. Single parameter sweep

This example is very similar to the one above, but it sweeps over a single parameter.

```yaml
x:
    range:
        start: 0
        stop: 10000
        step: 100
    parameters:
        abs: x
    steps:
        - step_1
        - step_2
```

The only difference is the `abs` key for the parameter `x`. This signifies that it should take the direct value from the range.

### Example 3. Multiple independent parameters

This example sweeps multiple variables, some of which are independent.

```yaml
epsilon:
    range:
        start: 0
        stop: 1
        step: 0.1
    parameters:
        abs: ep
    steps:
        - step_1
        - step_2
x:
    range:
        start: 0
        stop: 10000
        step: 10
    parameters:
        min: xmin
        max: xmax
    steps:
        - step_3
        - step_4
y:
    range:
        start: 0
        stop: 10000
        step: 10
    parameters:
        min: ymin
        max: ymax
    steps:
        - step_3
        - step_4
z:
    range:
        start: 0
        stop: 10000
        step: 10
    parameters:
        min: zmin
        max: zmax
    steps:
        - step_3
        - step_4
```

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
