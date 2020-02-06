## Conduit Introduction

Conduit provides the framework for CWL parsing and workflow deployment. It is primarily invoked through the CLI. Here we describe the different commands that conduit currently supports. 

## Initializing Conduit

Conduit can only be used inside of the `saber_cwl_parser` container which is created when running `docker-compose up -d`. To enter the container just run the following `docker exec` command:

```bash
docker exec -it saber_cwl_parser_1 /bin/bash
```

## Subcommands

The CLI currently supports the following commands:

```bash
usage: conduit [-h]
               {build,parse,optimize,collect}
```

**build**

Construct the CWL parser and builds the docker images. If the workflow utilizes AWS, it also create the job definitions and push them to the Amazon ECR service.

`conduit build [-h] cwl job`

*cwl* - CWL File  
*job* - Job YAML File

**parse**

Writes the DAG to Airflow and commits the parameters to the mySQL database. Can optionally commit parameter sweeps and `build` as well. [More info on parameter sweeps.](https://github.com/aplbrain/saber/wiki/Parameter-sweeps)

`conduit parse [-h] [--parameterize PARAMETERIZE] [--build] cwl job`

*-p, --parameterize* Parameterize YAML File  
*-b, --build* Flag to build containers as well as write the DAG  
*cwl* - CWL File  
*job* - Job YAML File

**optimize**

Writes DAG to Airflow, commits parameters through an iterative optimizing strategy, and launches the jobs automatically. [More info on optimization](https://github.com/aplbrain/saber/wiki/Optimization)

`conduit optimize [-h] [--output OUTPUT] [--retry] [--continue_on_failure] cwl job parameterize`

*-o, --output* CSV File to write to. Defaults to `optiout.csv`  
*-r, --retry* Flag to retry failed tasks once. Defaults to `False`  
*-c, --continue_on_failure* Flag to continue runs even when tasks fail. Defaults to `False`   
*cwl* - CWL File  
*job* - Job YAML File

**collect**

Collect results and write to a CSV file. Useful for collecting parameter ranges and scores after a batch job.  

`conduit collect cwl job output`

*cwl* - CWL File  
*job* - Job YAML File  
*output* - CSV file to write to