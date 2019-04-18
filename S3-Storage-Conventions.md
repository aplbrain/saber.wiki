## Storage conventions

S3 data is stored by the following structure, where `step_1.0` is the 0th iteration of the parameter sweep. In the case of no parameter sweeping, there will only be one iteration, and all the steps will be named `stepname.0`

```
job_name
   |-> step_1.0
      |-> outputfile1
      |-> outputfile2
   |-> step_2.0
      |-> outputfile3
   |-> step_1.1
      |-> outputfile1
      |-> outputfile2
   |-> step_2.1
      |-> outputfile3
```

You can access this data either using the AWS CLI or by navigating to the [S3 management console](https://s3.console.aws.amazon.com/s3/).