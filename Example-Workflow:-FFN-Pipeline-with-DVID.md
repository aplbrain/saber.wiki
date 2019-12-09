# FFN Inference with DVID storage backend 

This example workflow downloads a small chunk of EM data from a local DVID repository and runs the flood-fill network inference tool on it to produce dense segmentation. The output of FFN is then pushed back into the DVID repository. The FFN tool uses the default hyper-parameters and pre-trained FIB-25 weights from Google. 

## Building tool containers 

For this example, two tool images need to be built - dvid-access, ffn-inference 

1. Navigate to the DVID-access tool Dockerfile and build: 

```
cd saber/saber/dvid-access/
docker build -t aplbrain/dvid-access .
```

2. Change directory to the FFN Dockerfiles and build:

```
cd ../i2g/ffns
docker build -t ffn-base -f Dockerfile.base .
docker build -t aplbrain/ffn-inference -f Dockerfile.inference . 
```
## Setting Parameters 

The workflow CWL "workflow_dvid_ffn.cwl" and job YAML "job_dvid_ffn.yml" files can be found in `saber/demos/`. For this demo, the validation data from [here](https://github.com/janelia-flyem/neuroproof_examples) was stored in a local DVID container on port 8001. 

## Running the workflow

1. Open an interactive bash terminal inside of the CWL Parser container:

```
docker exec -it saber_cwl_parser_1 /bin/bash
```

2. Navigate to the workflow and job file directory and run conduit build. 

```
cd demos/
conduit build workflow_dvid_ffn.cwl job_dvid_ffn.yml
```

3. Run conduit parse to commit the parameters to datajoint. 

```
conduit parse workflow_dvid_ffn.cwl job_dvid_ffn.yml
```

4. Open the airflow GUI on localhost:8080 (or remote-ip:8080) and click the play button on the right side to trigger the job! The output segmentation will be saved in the host machine (under `saber/volumes`) as well as pushed back into DVID. 



 