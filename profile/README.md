# FishEye

Open-source software for automated fish counting, tracking and length estimation from imaging sonar.

**[Website](https://fisheye-sonar.github.io/) · [Desktop](https://fisheye-sonar.github.io/download.html) · [Demo](https://fisheye-sonar.github.io/demo.html) · [Source code](https://github.com/orgs/fisheye-sonar/repositories)**

<p align="center">
  <img src="https://raw.githubusercontent.com/fisheye-sonar/fisheye-sonar.github.io/main/assets/homepage-gifs/2018-06-02-JD153_LeftNear_Stratum1_Set1_LN_2018-06-02_170000_03423_03964_crossings-web.gif" alt="FishEye identifying fish in the first sonar sample" height="320">
  <img src="https://raw.githubusercontent.com/fisheye-sonar/fisheye-sonar.github.io/main/assets/homepage-gifs/RB_Nusagak_Sonar_Files_2018_RB_2018-08-06_171000_04200_04500_crossings-web.gif" alt="FishEye identifying fish in the second sonar sample" height="320">
</p>

## Our projects

### FishEye Desktop

User-friendly software for processing sonar recordings. FishEye Desktop takes ARIS and DIDSON files, detects and tracks the fish in them, and exports results that open in your existing ARISFish workflow, so you can validate and correct the annotations before finalizing your counts. It runs on your own Mac or Windows computer, and your data stays private and remains yours.

[Download for Mac or Windows](https://fisheye-sonar.github.io/download.html) · [Try the web demo](https://fisheye-sonar.github.io/demo.html) · [Documentation](https://fisheye-sonar.github.io/docs.html) · [Source code](https://github.com/fisheye-sonar/fisheye-ui)

### FishEye Core

Python library for automated sonar analysis. FishEye Core is the computer vision pipeline behind FishEye Desktop. It automates data conversion, preprocessing, inference and dataset creation for imaging sonar, and ships with pretrained fish detection models, so you can script large batches of recordings or build your own tools on top of it.

[Source code](https://github.com/fisheye-sonar/fisheye)

## Research

FishEye is developed by researchers at Caltech, MIT and UMass Amherst. Our work spans computer vision, machine learning and ecological monitoring, and these publications inform the methods behind the project. Abstracts and BibTeX are on the [research page](https://fisheye-sonar.github.io/publications.html).

**[CFC26: Building Evaluations for Deployment in Sonar-Based Fish Counting](https://data.caltech.edu/records/c4y7r-zrc03)**<br>
Madison Van Horn, Suzanne Stathatos, Sevan Brodjian, Justin Kay, Kai Van Brunt, Erik Young, Sara Beery, Pietro Perona, Michael Hobley<br>
*Advances in Neural Information Processing Systems (NeurIPS), Evaluations & Datasets Track, 2026*

**[A Paired RGB–Sonar Dataset for Fish Monitoring with Consumer Sonar](https://huggingface.co/datasets/perona-lab/Huntington_and_Caltech_Koi_RGB_and_Sonar/)**<br>
Mourad Derbedrosian\*, Michael A. Hobley\*, Pietro Perona (\* equal contribution)<br>
*arXiv preprint, 2026*

**[Teach a Molmo2Fish: Towards interactive fish tracking with natural language guidance](https://arxiv.org/pdf/2608.18602)**<br>
Kai Van Brunt, Justin Kay, Sara Beery<br>
*arXiv preprint, 2026*

**[Single View Seafloor Recovery from Imaging Sonar via Differentiable Rendering](https://www.sevanb.net/projects/sonar-inverse-rendering)**<br>
Sevan Brodjian, Michael Hobley, Pietro Perona<br>
*Perception Beyond the Visible Spectrum workshop, Conference on Computer Vision and Pattern Recognition (CVPR), 2026*

**[SAVeD: Learning to Denoise Low-SNR Video for Improved Downstream Performance](https://suzanne-stathatos.github.io/SAVeD/)**<br>
Suzanne Stathatos, Michael Hobley, Pietro Perona, Markus Marks<br>
*Winter Conference on Applications of Computer Vision (WACV), 2026*

**[Counting Fish with Temporal Representations of Sonar Video](https://arxiv.org/pdf/2502.05129)**<br>
Kai Van Brunt, Justin Kay, Timm Haucke, Pietro Perona, Grant Van Horn, Sara Beery<br>
*European Conference on Computer Vision (ECCV) Workshop on CV4Animals: Computer Vision for Animal Behavior Tracking and Modeling, 2024*

**[Align and Distill: Unifying and Improving Domain Adaptive Object Detection](https://aldi-daod.github.io)**<br>
Justin Kay, Timm Haucke, Suzanne Stathatos, Siqi Deng, Erik Young, Pietro Perona, Sara Beery, Grant Van Horn<br>
*arXiv preprint, 2024*

**[Unsupervised Domain Adaptation in the Real World: A Case Study in Sonar Video](https://openreview.net/pdf?id=Y08yLPFm1z)**<br>
Justin Kay, Suzanne Stathatos, Siqi Deng, Erik Young, Pietro Perona, Sara Beery, Grant Van Horn<br>
*NeurIPS Workshop on Computational Sustainability: Promises and Pitfalls from Theory to Deployment, 2023*

**[The Caltech Fish Counting Dataset: A Benchmark for Multiple-Object Tracking and Counting](https://arxiv.org/pdf/2207.09295)**<br>
Justin Kay, Peter Kulits, Suzanne Stathatos, Siqi Deng, Erik Young, Sara Beery, Grant Van Horn, Pietro Perona<br>
*European Conference on Computer Vision (ECCV), 2022*

**[Automated Salmonid Counting in Sonar Data](https://www.climatechange.ai/papers/neurips2020/54)**<br>
Peter Kulits, Angelina Pan, Sara M Beery, Erik Young, Pietro Perona, Grant Van Horn<br>
*NeurIPS Workshop on Tackling Climate Change with Machine Learning, 2020*
