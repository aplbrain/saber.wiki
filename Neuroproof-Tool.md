# I2G Tool: NeuroProof

## Description

Neuroproof is an image segmentation software tool developed by the FlyEM Project at Janelia Farm Research Campus. (https://github.com/janelia-flyem/NeuroProof) Neuroproof allows for agglomerating over-segmented EM volumes. It is best used in conjunction with the GALA tool to provide accurate dense segmentations. 

## How to build

1. `cd saber/saber/i2g/neuroproof`
2. `docker build -t aplbrain/neuroproof .`

## Features 

Our dockerized NeuroProof tool allows for training and deployment and agglomeration classifier. 

The training mode (`mode: 0`) requires the following inputs: 
- over-segmented (watershed) volume file as HDF5 or numpy array _(ws_file)_
- respective groundtruth file as HDF5 or numpy array _(gt_file)_
- prediction file that contains multiple channels of class predictions* _(pred_file)_
- (Optional) Number of iterations for training _(num_iterations: 1)_
- (Optional) Whether or not to train for a mitochondria label _(use_mito: 0)_

The training mode outputs an agglomeration classifier (as an HDF5 File). 

The deployment mode (`mode: 1`) requires the following inputs: 
- over-segmented (watershed) volume file as HDF5 or numpy array _(ws_file)_
- prediction file that contains multiple channels of class predictions* _(pred_file)_
- agglomeration classifier as an HDF5 file _(class_file)_

The deployment mode outputs a segmented volume as a numpy file. 

Our current tool comes pre-packaged with an agglomeration classifier trained on the [Kasthuri AC4 Dataset](http://bossdb.org/project/kasthuri2015). 

> Tip: Binary prediction files can be generated with the membrane detection tool. 


