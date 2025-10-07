# GCGAN: Automated site layout generation for buildings using graph constrained generative adversarial network


<div align="center">
  <img src="images/GCGAN_demo.gif" alt="Model Logo" width="800" style="margin-left:'auto' margin-right:'auto' display:'block'"/>
  <p><em>Figure 1: Demo examples of GCGAN software. A high-quality version of this video can be found at <a href="images/GCGAN_demo.mp4" download>GCGAN_demo.mp4</a></em></p>
</div>

This repository provides the official implementation of GCGAN software: a graph constrained generative adversarial network for building layout generation (Building Simulation 2025).

For detailed operation procedures of the software, please refer to the [user manual](software_user's_manual.pdf).

## Introduction

<div align="center">
  <img src="images/GCGAN.jpg" alt="Model Logo" width="800" style="margin-left:'auto' margin-right:'auto' display:'block'"/>
  <p><em>Figure 2: The structure of GCGAN</a></em></p>
</div>

The proposed GCGAN is a novel site layout generation model based on a graph constrained GAN. It integrates two stages: GraphVAE and GAN (see Figure 2). Here GraphVAE is used to generate the site layout graphs according to the input parcel tuples and design attributes. The generated graphs also provide the information of building positions and heights, which is further used to constrain GAN for site layout generation.
For more details, please refer to [our paper](https://link.springer.com/article/10.1007/s12273-025-1334-7).

## Note

The ```_internal``` folder contains the environment packages required for the software to run. Before using the software, please download them from the [provided link](https://pan.baidu.com/s/13q4L5V0sIOAH1uJbdw3VkQ?pwd=194n) and place them in this folder directory.

## Citation
Please consider citing our work if you find it helpful in your research!
```
@inproceedings{
shi2025tabdiff,
title={TabDiff: a Mixed-type Diffusion Model for Tabular Data Generation},
author={Juntong Shi and Minkai Xu and Harper Hua and Hengrui Zhang and Stefano Ermon and Jure Leskovec},
booktitle={The Thirteenth International Conference on Learning Representations},
year={2025},
url={https://openreview.net/forum?id=swvURjrt8z}
}
```
