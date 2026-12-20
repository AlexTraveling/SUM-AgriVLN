<div align="center">
<h1>SUM-AgriVLN: Spatial Understanding Memory for Agricultural Vision-and-Language Navigation</h1>

[Xiaobei Zhao](https://scholar.google.com/citations?user=RlUYOY8AAAAJ&hl=en) · Xingqi Lyu · Xin Chen<sup>✉️</sup> · Xiang Li<sup>✉️</sup>

**China Agricultural University**

xiaobeizhao2002@163.com, lxq99725@163.com, chxin@cau.edu.cn, cqlixiang@cau.edu.cn

<p>
  <a href="https://ieeexplore.ieee.org/document/11788757"><img src="https://img.shields.io/badge/IEEE-SMC%202026-00629B" alt="IEEE SMC 2026"></a>
  <a href="https://arxiv.org/abs/2510.14357"><img src="https://img.shields.io/badge/arXiv-2510.14357-b31b1b" alt="arXiv"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
</p>

![SUM-AgriVLN_method](asset/fig_method_small.jpeg)
</div>

## Updates
- [November 25th, 2026] SUM-AgriVLN is published as a conference paper at SMC 2026 via IEEE Xplore. 
- [June 16th, 2026] Congratulations to us! SUM-AgriVLN is accepted as an oral presentation by SMC 2026. 
- [January 31st, 2026] SUM-AgriVLN is rejected by ICRA 2026. 
- [October 16th, 2025] The paper “SUM-AgriVLN: Spatial Understanding Memory for Agricultural Vision-and-Language Navigation” is available for reading on [arXiv](https://arxiv.org/abs/2510.14357).

## Overview
Agricultural robots are emerging as powerful assistants across a wide range of agricultural tasks, nevertheless, they are still heavily relying on manual operations or fixed railways for movement. The A2A benchmark and the AgriVLN method pioneeringly extended Vision-and-Language Navigation (VLN) to the agricultural domain, successfully navigating agricultural robots from starting points to target positions following natural language instructions, while we observed a limitation: In practical agricultural scenarios, users often give repetitive instructions, but AgriVLN treats every instruction as an independent episode, overlooking the potential to use past spatial memories to assist present episodes. 

To address this limitation, we propose the SUM module, which executes spatial understanding via 3D reconstructions and saves spatial memories via 2D representations from the past, thereby assisting the decision-maker to recall the spatial characteristics of the scenes in the present. We integrate it into the AgriVLN backbone to build the SUM-AgriVLN method. When evaluated on A2A, it effectively improves SR from 0.47 to 0.54 with only slight sacrifice on NE from 2.91 m to 2.93 m, demonstrating the state-of-the-art performance in the agricultural VLN domain. 

![SUM-AgriVLN_qualitative](asset/fig_qualitative_exp_small.jpeg)

## Quick Start
The codes of SUM-AgriVLN are coming soon. 

## Acknowledgment
This work is supported by the Sichuan Chengdu Modern Agricultural Industry Research Institute of China Agricultural University: Provincial and Municipal Agricultural Subsidy Funded Project; the Natural Science Foundation of Sichuan Province (2024NSFSC0389); and the Provincial and Municipal Agricultural Subsidy Special Funds for the Construction of CAU–SCCD Advanced Agricultural and Industrial Institute. This work is also supported by Xiaobei Zhao. Thanks to Bangkok, Datong, Beijing, Samarkand, Kathmandu and Pokhara for the impressive traveling experiences, giving us a chilled vibe for experiment and writing. Thanks to Yuanquan Xu, the inspiration to us.

## Citation
If our paper or method is helpful for your research, welcome you use the following citation:
```bibtex
@inproceedings{SMC:SUM-AgriVLN,
  title={SUM-AgriVLN: Spatial Understanding Memory for Agricultural Vision-and-Language Navigation},
  author={Xiaobei Zhao and Xingqi Lyu and Xin Chen and Xiang Li},
  booktitle={IEEE International Conference on Systems, Man, and Cybernetics (SMC)},
  year={2026}
}
```

## Communication
If you have any issues with our study, welcome you contact the first author (Xiaobei Zhao, xiaobeizhao2002@163.com) to share your findings and thoughts with us.
