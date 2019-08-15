## S3 Storage conventions

By default, S3 data is stored by the following structure, where `step_1.0` is the 0th iteration of the parameter sweep. In the case of no parameter sweeping, there will only be one iteration, and all the steps will be named `stepname.0`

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

If you'd like to save to a specific directory in an S3 Bucket, include the file_path hint in the CWL file for each tool. 
```        
hints:
    saber:
        local: False
        file_path: /path/to/your/files
```

You can access this data either using the AWS CLI or by navigating to the [S3 management console](https://s3.console.aws.amazon.com/s3/).

## Local Storage Conventions 
Local storage of output files can be enabled by indicating local execution (described in https://github.com/aplbrain/saber/wiki/Writing-your-own-workflows) and specifying a absolute file path in your system through the file_path hint.

```
hints:
    saber:
        local: True
        file_path: /absolute/path/to/your/files
```
