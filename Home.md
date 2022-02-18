<img src="http://gadgetron.github.io/images/Gadgetron.png">

The Gadgetron is an open source medical image reconstruction framework.

# THIS WIKI IS NOT WELL-MAINTAINED CURRENTLY.
The best resources for new developers currently are available at:
- [Read The Docs](https://readthedocs.org/projects/gadgetron/) Documentation
- [Discourse](https://gadgetron.discourse.group/) Group for discussions and help/information


***

**Resources:**
[\[Source code\]](https://github.com/gadgetron/gadgetron)
[[[Manual]]]
[\[Paper\]](http://dx.doi.org/10.1002/mrm.24389)

The source code can also be accessed using git:

    git clone git://github.com/gadgetron/gadgetron


**Note to Developers:**
If you have an existing source tree based on the sourceforge repository, or you need to find a specific commit in the old repository, please see these [[Migration Instructions]].

<details>
  <summary> About Gadgetron </summary>
  
Gadgetron is a streaming data processing framework for medical image reconstruction. It has been developed to make it easier to prototype, test, and deploy new image reconstruction algorithms.

The framework features a number of reconstruction applications that can be employed directly. Moreover, it contains a wide range of toolboxes with common data structures and algorithms designed for a much broader use. These toolboxes can be used within the streaming framework to create new dedicated reconstruction components or used as shared libraries in standalone (or third party) applications.

This document serves as an introduction to the Gadgetron framework and provides some "getting started" examples of using it. A scientific paper is also available (Magn Reson Med. 2013 Jun;69(6):1768-76). Gadgetron is further extended to support cluster/cloud Magn Reson Med. 2015 March;73(3):1015-1025.

Although Gadgetron is a generic, multi-modality image reconstruction framework, it was initially developed to support the work of the authors in the field of advanced MRI reconstruction. Specifically to support work on fast image reconstruction, not only on traditional CPU architectures, but also using commodity graphics hardware (GPUs). Some examples that are made publicly available through the Gadgetron framework include fast (re)gridding on the GPU (IEEE Trans Med Imaging. 2008 Apr;27(4):538-47), Cartesian parallel imaging on the GPU (Magn Reson Med. 2008 Mar;59(3):463-8), and non-Cartesian parallel imaging on the GPU (IEEE Trans Med Imaging. 2009 Dec;28(12):1974-85), and free-breathing cardiac cine imaging JCMR 2013; 15:102.
</details>
