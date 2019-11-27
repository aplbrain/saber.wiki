# I2G Tool: Flood-fill Networks (FFNs)

## Description

Google's Flood-fill Networks provide special neural networks designed for instance segmentation of EM volumes. More information be found in the related publications: https://doi.org/10.1101/200675

## How to build

1. `cd saber/saber/i2g/ffns`
2. `docker build -f Dockerfile.base -t ffn-base .`
3. `docker build -f Dockerfile.inference -t aplbrain/ffn-inference .`

## Features 

The FFN tool is capable of running an inference on a raw EM volume using pre-trained weights to produce dense segmentation. 

Currently two sets of weights exist:
1. Google's FIB-25 Trained weights: https://github.com/google/ffn/tree/master/models/fib25
2. Kasthuri AC4 Trained weights: https://github.com/aplbrain/ffn-docker/tree/master/pub-checkpoint 

You have to download one of these pre-trained weights manually to `saber/saber/i2g/ffns/models` to run the inference tool. 

Required inputs:
- Raw EM Input: HDF5 or NumPy array. (ZYX Order)
- Image Mean: float
- Image Standard Deviation: float
- Depth: int
- FOV Size: Tuple of ints
- Delta: Tuple of ints
- Initial Activation Threshold: float
- Pad Value: float
- Move Threshold: float
- Segment Threshold: float
- Min Segment Size: int
- Bound Start: tuple of ints
- Bound Stop: tuple of ints
- Outfile: string

Outputs:
- Dense Segmentation: NumPy array

## Example

An example workflow can be found in `saber/saber/i2g/examples/ffn/`



