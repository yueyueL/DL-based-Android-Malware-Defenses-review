# Deep Learning for Android Malware Defenses

This is an updated survey of deep learning-based Android malware defenses, a constantly updated version of the manuscript, ["Deep Learning for Android Malware Defenses: a Systematic Literature Review"](https://dl.acm.org/doi/10.1145/3544968#) by Yue Liu, Li Li, Chakkrit Tantithamthavorn and Yepang Liu. This paper has been accepted by **ACM Computing Surveys**.

> To the best of our knowledge, no systematic literature review focusing on deep learning approaches for Android Malware defenses exists. In this paper, we conducted a systematic literature review to search and analyze how deep learning approaches have been applied in the context of malware defenses in the Android environment. As a result, a total of 132 studies covering the period 2014-2021 were identified. Our investigation reveals that, while the majority of these sources mainly consider DL-based on Android malware detection, 53 primary studies (40.1 percent) design defense approaches based on other scenarios. This review also discusses research trends, research focuses, challenges, and future research directions in DL-based Android malware defenses.

Please kindly cite this paper if it helps your research: 

```
@article{liu2022deep,
	author = {Liu, Yue and Tantithamthavorn, Chakkrit and Li, Li and Liu, Yepang},
	title = {Deep Learning for Android Malware Defenses: A Systematic Literature Review},
	year = {2022},
	issue_date = {August 2023},
	publisher = {Association for Computing Machinery},
	address = {New York, NY, USA},
	volume = {55},
	number = {8},
	issn = {0360-0300},
	url = {https://doi.org/10.1145/3544968},
	doi = {10.1145/3544968},
	journal={ACM Computing Surveys},
	month = {dec},
	articleno = {153},
	numpages = {36},
}
```

**You are welcome to update our review list!!**
* fork this repository, add it and merge back;
* or email us.
  
If you see a project or link here that is no longer maintained or is not a good fit, please submit a pull request to improve this document. Thank you!

## Content
- [Systematic review process](#1)
- [Paper structure](#2)
- [Malware data collection](#3)
- [Public malware defense tools](#4)
- [Supplementary materials](#5)
- [Recent Publications (Updating) ](#6)

<h2 id="1"> Systematic review process and paper lists </h2>

We collected primary studies related DL-based Android malware defenses from a variety of sources (IEEE, ACM Digital Library, Springer, Science Direct, Wiley Online Library, Google Scholar and Web of Knowledge). Only those studies related to deep learning-based Android malware defenses should be considered for further review;in addition, we proposed a quality appraisal criterion to obtain high-quality studies. 
The complete list of exclusion criteria and quality appraisal criterion is available at this [page](files/review_methodology.md).
After that, we obtained 132 relevant primary studies.


<h2 id="2"> Paper structure </h2>
We uploaded our completed paper lists to Google Drive with detailed reviewed information. 

([Review paper lists](https://docs.google.com/spreadsheets/d/1MSPEBEJkvzw2HTS0U2sArRO0gSggvqYf6QZbVhyGSVo/edit?usp=sharing/))

Our paper is structured as below: 

- Malware Defenses Objectives
  - binary malware classification
  - malware family attribution
  - repackaged/fake app detection
  - adversarial learning attacks and protections
  - malware evolution detection and defense
  - malicious behavior analysis
- APK Characterization
  - Program analysis approaches (static analysis, dynamic analysis, hybrid analysis)
  - Feature categories (permission, API calls, filtered intents, app component, url, string, hardware component, app metadata, system call, dynamic activities, program graph, opcode, bytecode, java code)
  - Feature encoding approaches (categorical, text-based, graph-based, image-based, hybrid)
- Deep Learning Techniques
  - Learning paradigms (supervised, supervised & unsupervised, unsupervised, reinforcement learning)
  - Deep learning models (Multilayer Perceptrons, Convolutional Neural Networks, Recurrent Neural Networks, Deep Belief Networks, Autoencoders, Generative Adversarial Networks, Graph Neural Networks, Attention-based neural networks, Deep Reinforcement Learning, Transformers, Hybrid models)
  - Model explanation
- Deployment
  - Off-device, Distributed, On-device
- Performance evaluation
   - Dataset
   - Evaluation approaches
   - Evaluation metrics
   - Availability 

If you are interested in the summary of each subtopic for these 132 primary studies, you can read our [survey](https://arxiv.org/abs/2103.05292) to catch more information;
If you want to check detailed information for each primary study, you can read our review table.
The deep learning models used by the 132 primary studies are listed in [files/DL.md](files/DL.md). Learning-based papers added since the review (2023 to 2026) are grouped by learning method in [files/DL_2023-2026.md](files/DL_2023-2026.md).
  
<h2 id="3"> Malware data collection </h2>

Data are listed in two tables: live sources of samples, and fixed research datasets and benchmarks.

#### Sample sources

Source|Still updated|Details
--|:--:|:--
[AndroZoo](https://androzoo.uni.lu)|Yes| AndroZoo is a growing collection of Android applications collected from several sources, including the official Google Play app market ([MSR-2016](https://dl.acm.org/doi/10.1145/2901739.2903508)). It listed 27,933,732 APKs in Dec 2026; Google Play metadata has been available since Dec 2023
[VirusTotal](https://www.virustotal.com/gui/contact-us/premium-services)|Yes| VirusTotal aggregates many antivirus products and online scan engines. It also provides datasets for researchers
[VirusShare](https://virusshare.com/)|Yes| VirusShare is a repository of malware samples (all platforms) for security researchers; 122,490,390 samples listed in Dec 2026 (account required)
[MalwareBazaar](https://bazaar.abuse.ch/)|Yes| abuse.ch's community malware-sharing platform; it includes recently submitted Android APKs (file type `apk`)
[Contagio](http://contagiominidump.blogspot.com/)|-| It consists of 11,960 mobile malware samples and 16,800 benign samples until 2018
[Google Play](https://www.android.com/play-protect/)|Yes| Google Play is the official Android market. [PlayDrone: Google crawler](https://github.com/nviennot/playdrone) (unmaintained since 2015)
Third-party markets|Yes| [HUAWEI](https://appgallery.huawei.com/#/Featured), [APKpure](https://apkpure.com/), [MI store](https://app.mi.com/), [Tencent](https://android.myapp.com/), [360](http://zhushou.360.cn/), [Wandoujia](https://www.wandoujia.com/), [Aptoide](https://en.aptoide.com/),[Anzhi](http://www.anzhi.com/), [APKmirror](https://www.apkmirror.com/), [Amazon Appstore](https://www.amazon.com/mobile-apps), [9APPS](https://www.9apps.com/), [F-Droid](https://f-droid.org/) (open-source apps)

#### Research datasets and benchmarks

Samples in Genome, Drebin and AMD end in 2016 or earlier. Mixing them with newer apps, or splitting any dataset at random instead of by time, risks the spatial and temporal bias described by [TESSERACT](https://www.usenix.org/conference/usenixsecurity19/presentation/pendlebury); time-stamped datasets such as APIGraph, Transcendent and LAMDA allow time-aware splits.

Dataset|Paper|Samples from|Size|What is released|Notes
--|--|--|--|--|--
[Genome](http://www.malgenomeproject.org)|[S&P-2012](https://ieeexplore.ieee.org/abstract/document/6234407/)|2010-2011|863 benign, 1,260 malware|Discontinued: sample sharing stopped in Dec 2015|Legacy (pre-2017 samples)
[Drebin](https://drebin.mlsec.org/)|[NDSS-2014](https://www.researchgate.net/profile/Hugo_Gascon/publication/264785935_DREBIN_Effective_and_Explainable_Detection_of_Android_Malware_in_Your_Pocket/links/53efd0020cf26b9b7dcdf395.pdf)|2010-2012|123,453 benign, 5,560 malware (179 families)|Malware by e-mail request; the dataset page has moved to drebin.mlsec.org|Legacy (pre-2017 samples)
[AMD](http://amd.arguslab.org)|[DIMVA-2017](https://link.springer.com/chapter/10.1007/978-3-319-60876-1_12)|2010-2016|24,553 malware|Unavailable: the website reported "currently unavailable" in Dec 2026|Legacy (pre-2017 samples)
[RmvDroid](https://zenodo.org/record/2593596#.YGxM4-gzZPY)|[MSR-2019](https://ieeexplore.ieee.org/abstract/document/8816783)|-|9,133 malware (56 families)|Samples on Zenodo|-
[CICMalDroid 2020](https://www.unb.ca/cic/datasets/maldroid-2020.html)|-|until 2018|More than 17,341 Android samples|Dataset page|-
[APIGraph dataset](https://github.com/seclab-fudan/APIGraph)|[CCS-2020](https://doi.org/10.1145/3372297.3417291)|2012-2018|More than 322K apps, about 10% malware|App hashes|A standard benchmark for concept drift and continual learning
[MalNet](https://www.mal-net.org)|[NeurIPS-2021 Datasets & Benchmarks](https://arxiv.org/abs/2011.07682) (graphs), [CIKM-2022](https://doi.org/10.1145/3511808.3557533) (images)|AndroZoo|1,262,024 APKs, turned into more than 1.2 million function call graphs and images; 47 types, 696 families|Graphs and images ([graph code](https://github.com/safreita1/malnet-graph), [image code](https://github.com/safreita1/malnet-image))|Malware type and family classification at scale
[Transcendent](https://github.com/s2labres/transcendent-release)|[S&P-2022](https://doi.org/10.1109/sp46214.2022.9833659)|Jan 2014-Dec 2018 (AndroZoo)|232,848 benign, 26,387 malware|Extracted features, linked from the code repository|Used for time-aware drift experiments, e.g. by Retrofit (USENIX Security 2026)
[Google Play Malware](https://resess.github.io/artifacts/GooglePlayMalwareAnalysis/docs/dataset.html)|[ICSE-2022](https://people.ece.ubc.ca/mjulia/publications/GooglePlayMalware_2022.pdf)|-|1,238 malware (134 families)|Artifact page|-
[MalRadar](https://malradar.github.io/)|[SIGMETRICS-2022](https://doi.org/10.1145/3530906)|2014-Apr 2021|4,534 malware|Samples on Zenodo (restricted access)|Collected from security-vendor reports and manually verified, with behaviour annotations
[AndroOBFS](https://ieeexplore.ieee.org/document/9796156)|[MSR-2022](https://ieeexplore.ieee.org/document/9796156)|-|Time-tagged obfuscated Android malware with family information|-|-
[EMBER2024](https://github.com/FutureComputing4AI/EMBER2024)|[KDD-2025](https://doi.org/10.1145/3711896.3737431)|Sep 2023-Dec 2024|3.2M files in six formats (Win32, Win64, .NET, APK, ELF, PDF), including 256,256 APKs|Features, family/behaviour labels and an evasive "challenge" set|Multi-platform; Android is one part
[MH-1M](https://github.com/Malware-Hunter/MH-1M)|[Scientific Data 2025](https://doi.org/10.1038/s41597-025-06469-5)|2010-2024 (AndroZoo)|1,340,515 apps: 119,094 malware (at least 4 VirusTotal detections), 1,221,421 benign|23,247 static features, metadata and VirusTotal reports (Figshare and GitHub; a raw version of over 400 GB on Harvard Dataverse)|Highly imbalanced (8.9% malware)
[Cama](https://arxiv.org/abs/2504.00694)|[ISSTA-2025 Companion](https://doi.org/10.1145/3713081.3731745) (LLMSC workshop)|Recent years|118 malware from 13 families, over 7.5 million functions|-|Workshop paper; a small benchmark for evaluating code LLMs on malware analysis
[LAMDA](https://huggingface.co/datasets/IQSeC-Lab/LAMDA)|[ICLR-2026](https://iclr.cc/virtual/2026/poster/10011850)|2013-2025 (no 2015)|1,008,381 APKs: 369,906 malware (1,380 families), 638,475 benign|Features, hashes and labels with year-wise splits (no APKs)|Few malware in the last years: 7,892 in 2023, 794 in 2024 and 23 in 2025
[AndroTruth](https://arxiv.org/abs/2510.16835)|RAID-2026|2016 onward|-|-|Family labels traced to technical reports from security vendors
[MalEval](https://github.com/ZhengXR930/MalEval)|[ISSTA-2026](https://doi.org/10.1145/3832187)|-|Android malware and benign apps paired with expert-written behaviour reports|GitHub repository|For evaluating LLM-based malware auditing

### Anti-virus tools
- VirusTotal: Analyze suspicious files and URLs to detect types of malware, automatically share them with the security community. [[Project link]](https://www.virustotal.com/) [[Request for research API]](https://www.virustotal.com/gui/contact-us/premium-services)
- AVClass (incl. AVClass2): Extracts malware family names and tags from AV labels; commonly used to label Android malware families. [[link]](https://github.com/malicialab/avclass)
- Euphony: Unifies the family labels that anti-virus vendors give to Android malware ([MSR 2017](https://doi.org/10.1109/msr.2017.57)). [[link]](https://github.com/fmind/euphony)

<h2 id="4"> Public tools </h2>

### Deep learning-based Android malware defense approaches
- Deep Android Malware Detection
  - Binary Malware Classification; CNN; Opcode Sequence
  - in CODASPY '17  [[pdf]](https://dora.dmu.ac.uk/bitstream/handle/2086/16947/Deep-Android-Malware-Detection.pdf?sequence=1&isAllowed=y) [[Code]](https://github.com/niallmcl/Deep-Android-Malware-Detection)
- A Multimodal Deep Learning Method for Android Malware Detection Using Various Features
  - Binary Malware classification; CNN; Multiple features (String,method opcode, method API, shared library  function opcode, permission, App component, environmental feature)  
  - in TIFS 2018, [[pdf]](https://ieeexplore.ieee.org/document/8443370) [[Code]](https://github.com/hejinsome/A-Multimodal-Deep-Learning-Method-for-Android-Malware-Detection)
- Detecting Android malware using Long Short-term Memory (LSTM)
  - Binary Malware Classification; LSTM; Permissions, dynamic behaviour
  - in Journal of Intelligent & Fuzzy Systems, 2018, [[pdf]](https://content.iospress.com/articles/journal-of-intelligent-and-fuzzy-systems/ifs169424)[[Code]](https://github.com/vinayakumarr/Android-Malware-Detection)
- {TESSERACT}: Eliminating experimental bias in malware classification across space and time
  - Malware Evolution Detection and Defense, MLP, Drebin's features
  - in USENIX Security Symposium , 2019,  [[pdf]](https://www.usenix.org/conference/usenixsecurity19/presentation/pendlebury)[[Project]](https://s2lab.kcl.ac.uk/projects/tesseract/) [[Code]](https://github.com/s2labres/tesseract-ml-release)
- DeepIntent: Deep Icon-Behavior Learning for Detecting Intention-Behavior Discrepancy in Mobile Apps
  - Malicious Behavior Analysis; CNN,RNN,AE; App metadata
  - in CCS'19, [[pdf]](https://dl.acm.org/doi/abs/10.1145/3319535.3363193) [[Code]](https://github.com/deepintent-ccs/DeepIntent)
- An Android mutation malware detection based on deep learning using visualization of importance from codes
  - Binary Malware Classification; CNN; Java code
  - in Microelectronics Reliability, 2019,  [[pdf]](https://www.sciencedirect.com/science/article/pii/S0026271418308485) [[Code]](https://github.com/chu840121/yys)
- Familial Clustering for Weakly-Labeled Android Malware Using Hybrid Representation Learning
  - Malware family attribution; MLP; Java Code, App components, action, Requested Permission, Hardware,instrumentation classes, requested API, package name, version, referenced libraries.
  - in TIFS 2019,  [[pdf]](https://ieeexplore.ieee.org/abstract/document/8871171/) [[Code]](https://github.com/yanxinzhangpeter/ANDRE)
- Android Malware Detection Based on System Calls Analysis and CNN Classification
  - Binary malware classification; CNN; System Call
  - in IEEE Wireless Communications and Networking Conference Workshop (WCNCW), 2019, [[pdf]](https://ieeexplore.ieee.org/document/8902627) [[Code]](https://github.com/stodi1/malwaresdetection)
- Adversarial Deep Ensemble: Evasion Attacks and Defenses for Malware Detection
  - Adversarial Learning Attacks and Protections; MLP; 
  - in TIFS 2020, [[pdf]](https://ieeexplore.ieee.org/abstract/document/9121297/)[[Code]](https://github.com/deqangss/adv-dnn-ens-malware)
- Evaluating explanation methods for deep learning in security
  - Binary malware classification; MLP, CNN
  - in EuroS&P'20; [[pdf]](https://ieeexplore.ieee.org/abstract/document/9230374/) [[code]](https://github.com/alewarne/explain-mlsec)
- Enhancing State-of-the-art Classifiers with API Semantics to Detect Evolved Android Malware
  - Malware Evolution Detection and Defense, Binary Malware Detection; MLP
  - in CCS'20, [[pdf]](https://doi.org/10.1145/3372297.3417291) [[code]](https://github.com/seclab-fudan/APIGraph)
- A Multi-modal Neural Embeddings Approach for Detecting Mobile Counterfeit Apps: A Case Study on Google Play Store
  - Repackaged/Fake App Detection; CNN
  - in TMC'20, [[pdf]](http://arxiv.org/abs/2006.02231) [[code]](https://github.com/NaveenHK/Counterfeit-detection)
- DENAS: Automated Rule Generation by Knowledge Extraction from Neural Networks
  - Binary Malware Detection
  - in FSE'20; [[pdf]](https://doi.org/10.1145/3368089.3409733) [[code]](https://github.com/SeekingDream/denas_fse2020)
- Experiences of Landing Machine Learning onto Market-Scale Mobile Malware Detection
  - Binary Malware Detection
  - in EuroSys'20; [[pdf]](https://doi.org/10.1145/3342195.3387530) [[code]](https://apichecker.github.io/)
- Hybrid Analysis of Android Apps for Security Vetting using Deep Learning 
  - Binary Malware Classification;  LSTM(Bi-LSTM and Attn-BiLSTM),
  - in IEEE Conference on Communications and Network Security (CNS), 2020 [[pdf]](https://ieeexplore.ieee.org/document/9162341)[[Code]](https://github.com/sankardasroy/deep-learning-for-vetting)
- Understanding Privacy Awareness in Android App Descriptions Using Deep Learning
  - Malicious Behavior Analysis, CNN
  - in ACM Conference on Data and Application Security and Privacy, 2020, [[pdf]](https://dl.acm.org/doi/abs/10.1145/3374664.3375730)[[Code]](https://github.com/sg10/android-privacy)
- Combining multi-features with a neural joint model for Android malware detection
  - Binary Malware Detection, Malware Family Identification; RNN, CNN, 
  - in Journal of Intelligent & Fuzzy Systems, 2020, [[pdf]](https://content.iospress.com/articles/journal-of-intelligent-and-fuzzy-systems/ifs190888) [[Code]](https://github.com/peixj/BIHAD)
- Experimental comparison of features and classifiers for Android malware detection
  - Binary Malware classification; MLP,CNN,RNN,
  - in International Conference on Mobile Software Engineering and Systems, 2020, [[pdf]](https://ink.library.smu.edu.sg/sis_research/5115/)[[Code]](https://github.com/sharlwinkhin/msoft20)
- A Framework for Enhancing Deep Neural Networks Against Adversarial Malware
  - Adversarial Learning Attacks and Protections; AE, MLP
  - in IEEE Transactions on Network Science and Engineering, 2021 [[pdf]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9321695)[[Code]](https://github.com/deqangss/aics2019_challenge_adv_mal_defense)
- Towards an interpretable deep learning model for mobile malware detection and family identification
  - Malware Family Identification; CNN
  - in Computers & Security 2021 [[pdf]](https://www.sciencedirect.com/science/article/pii/S0167404821000225)[[Code]](https://github.com/Djack1010/towards_interpretable_DL_models)
- Explanation-Guided Backdoor Poisoning Attacks Against Malware Classifiers
  - Adversarial Learning Attacks and Protections; MLP
  - in USENIX Security Symposium 2021 [[pdf]](https://www.usenix.org/conference/usenixsecurity21/presentation/severi)[[Code]](https://github.com/ClonedOne/MalwareBackdoors)
- CADE: Detecting and Explaining Concept Drift Samples for Security Applications
  - Malware Evolution Detection and Defense; AE
  - in USENIX Security Symposium 2021 [[pdf]](https://www.usenix.org/system/files/sec21-yang-limin.pdf)[[Code]](https://github.com/whyisyoung/CADE)
- DexRay: A Simple, yet Effective Deep Learning Approach to Android Malware Detection Based on Image Representation of Bytecode
  - Binary Malware Detection; CNN
  - in Deployable Machine Learning for Security Defense 2021 [[pdf]](http://link.springer.com/chapter/10.1007/978-3-030-87839-9_4)[[Code]](https://github.com/Trustworthy-Software/DexRay)
- Can We Leverage Predictive Uncertainty to Detect Dataset Shift and Adversarial Examples in Android Malware Detection?
  - Malware Evolution Detection and Defense,Adversarial Learning Attacks and Protections; MLP, CNN, RNN
  - in ACSAC'21 [[pdf]](https://arxiv.org/abs/2109.09654)[[Code]](https://github.com/deqangss/malware-uncertainty)
- Why an Android App is Classified as Malware? Towards Malware Classification Interpretation
  - Malware detection; attention-based neural networks
  - in TOSEM 2021, [[pdf]](https://arxiv.org/abs/2004.11516)[[Code]](https://github.com/wubozhi/Xmal)
- Heterogeneous Temporal Graph Transformer: An Intelligent System for Evolving Android Malware Detection
  - Malware Evolution Detection and Defense, Binary Malware Detection; transformers, GNN
  - in SIGKDD'21[[pdf]](https://doi.org/10.1145/3447548.3467168)[[Code]](https://github.com/kdd2021drdroid/KDD2021_DrDroid)
- Robust Android Malware Detection against Adversarial Example Attacks
  - Adversarial Learning Attacks and Protections; Hybrid
  - IN WWW'21 [[pdf]](https://doi.org/10.1145/3442381.3450044)[[Code]](https://github.com/YangXiuxuan/Robust-Android-Malware-Detection-Against-Adversarial-Example-Attacks)
- PetaDroid: Adaptive Android Malware Detection Using Deep Learning
  - Binary Malware Detection; Hybrid
  - In Detection of Intrusions and Malware, and Vulnerability Assessment 2021 [[pdf]](http://link.springer.com/chapter/10.1007/978-3-030-80825-9_16)[[Code]](https://github.com/mouatez/petadroid)
- Structural Attack against Graph Based Android Malware Detection
  - Adversarial Learning Attacks and Protections; DRL
  - in CCS'21 [[pdf]](https://dl.acm.org/doi/pdf/10.1145/3460120.3485387)[[Code]](https://sites.google.com/view/hrat)
- Continuous Learning for Android Malware Detection
  - Malware Evolution Detection and Defense; hierarchical contrastive learning with active learning
  - in USENIX Security'23 [[pdf]](https://arxiv.org/abs/2302.04332)[[Code]](https://github.com/wagner-group/active-learning)
- Efficient Query-Based Attack against ML-Based Android Malware Detection under Zero Knowledge Setting (AdvDroidZero)
  - Adversarial Learning Attacks and Protections; black-box problem-space attack
  - in CCS'23 [[pdf]](https://arxiv.org/abs/2309.01866) [[Code]](https://github.com/gnipping/AdvDroidZero-Access-Instructions)
- Guided Retraining to Enhance the Detection of Difficult Android Malware
  - Binary Malware Detection
  - in ISSTA'23 [[pdf]](https://doi.org/10.1145/3597926.3598123) [[Code]](https://github.com/Trustworthy-Software/GuidedRetraining)
- DeUEDroid: Detecting Underground Economy Apps Based on UTG Similarity
  - Malicious Behavior Analysis
  - in ISSTA'23 [[pdf]](https://doi.org/10.1145/3597926.3598051) [[Code]](https://github.com/HypoopyH/DeUEDroid)
- PBP: Post-training Backdoor Purification for Malware Classifiers
  - Adversarial Learning Attacks and Protections; backdoor removal for DNN malware classifiers (Windows and Android)
  - in NDSS'25 [[pdf]](https://doi.org/10.14722/ndss.2025.240603) [[Code]](https://github.com/judydnguyen/pbp-backdoor-purification-official)
- MalCL: Leveraging GAN-Based Generative Replay to Combat Catastrophic Forgetting in Malware Classification
  - Malware Evolution Detection and Defense; continual learning with GAN replay (Windows and Android)
  - in AAAI'25 [[pdf]](https://doi.org/10.1609/aaai.v39i1.32047) [[Code]](https://github.com/MalwareReplayGAN/MalCL)
- RAML: Toward Retrieval-Augmented Localization of Malicious Payloads in Android Apps
  - Malicious Behavior Analysis; LLM with retrieval-augmented generation
  - in ASE'25 (NIER) [[pdf]](https://doi.org/10.1109/ase63991.2025.00351) [[Code]](https://github.com/Trustworthy-Software/RAML)
- Is "Knowing It's Malicious" Enough? Evaluating LLMs for Fine-Grained Malware Behavior Auditing (MalEval)
  - Malicious Behavior Analysis; LLM evaluation benchmark
  - in ISSTA'26 [[pdf]](https://doi.org/10.1145/3832187) [[Code]](https://github.com/ZhengXR930/MalEval)
- LAMDA: A Longitudinal Android Malware Benchmark for Concept Drift Analysis
  - Malware Evolution Detection and Defense; benchmark and drift-analysis code
  - in ICLR'26 [[pdf]](https://arxiv.org/abs/2505.18551) [[Code]](https://iqsec-lab.github.io/LAMDA/)



### Machine learning-based tools
- [ Adversarial Deep Learning for Robust Detection of Binary Encoded Malware](https://arxiv.org/pdf/1801.02950.pdf), in IEEE Security and Privacy Workshops (SPW), 2018, Adversarial deep learning, [[code]](https://github.com/ALFA-group/robust-adv-malware-detection)
- [DroidCC](https://github.com/maoqyhz/DroidCC): Android malware detection using deep learning, contains android malware samples, papers, tools etc;
- [MADLIRA](https://github.com/dkhuuthe/MADLIRA): Malware detection using learning and information retrieval for Android
- [android-malware-detection](https://github.com/anoopmsivadas/android-malware-detection): Android Malware Detection Using Machine Learning Classifiers ( Using Permissions requested by Apps)
- [MLDroid/drebin](https://github.com/MLDroid/drebin): Drebin - NDSS 2014 Re-implementation
- [MaMadroid](https://bitbucket.org/gianluca_students/mamadroid_code/src/master/): Implementation of [MaMaDroid: Detecting Android Malware by Building Markov Chains of Behavioral Models](https://arxiv.org/abs/1612.04433) in NDSS 2017
- [Lessons Learnt on Reproducibility in Machine Learning Based Android Malware Detection](https://link.springer.com/article/10.1007/s10664-021-09955-7), in Empirical Software Engineering (EMSE).2021, Reproduction of Drebin, MaMadroid, Malscan, Droidcat, Revealdroid [[code]](https://github.com/Trustworthy-Software/Reproduction-of-Android-Malware-detection-approaches)
- [Lightweight, Obfuscation-Resilient Detection and Family Identification of Android Malware](https://dl.acm.org/doi/pdf/10.1145/3162625), in TOSEM 2018, [[code]](https://seal.ics.uci.edu/projects/revealdroid/)
- [Transcending TRANSCEND: Revisiting Malware Classification in the Presence of Concept Drift](https://doi.org/10.1109/sp46214.2022.9833659), in IEEE S&P 2022, conformal-evaluation framework for detecting and rejecting drifting samples [[code]](https://github.com/s2labres/transcendent-release)


### Program analysis tools
- **Apktool**: A tool for reverse engineering Android apk files [[link]](https://github.com/iBotPeaches/Apktool)
- **Androguard**: Reverse engineering, Malware and goodware static analysis of Android applications ... and more. Versions 4.0.0 and later differ substantially from 3.3.5 (2019) and removed some functionality, so feature-extraction code written for 3.x may need changes [[link]](https://github.com/androguard/androguard)
- **FlowDroid**: FlowDroid statically computes data flows in Android apps and Java programs. [[link]](https://github.com/secure-software-engineering/FlowDroid)
- **Monkey** (UI/Application Exerciser Monkey): The Android SDK command-line tool that sends pseudo-random user events to an app, often used to drive apps during dynamic analysis. [[link]](https://developer.android.com/studio/test/other-testing-tools/monkey)
- **DroidBox**: Dynamic analysis of Android apps; legacy tool (last commit in 2019, built for old Android versions) [[link]](https://github.com/pjlantz/droidbox)
- **DroidBot**: A lightweight test input generator for Android. Similar to Monkey, but with more intelligence and cool features. [[link]](https://github.com/honeynet/droidbot)
- **jadx**: Dex to Java decompiler (CLI and GUI), widely used to inspect APKs and to feed decompiled code to learning-based and LLM-based analysers [[link]](https://github.com/skylot/jadx)
- **Soot / SootUp**: Static analysis frameworks for Java and Android bytecode (FlowDroid builds on Soot) [[link]](https://github.com/soot-oss/SootUp)
- **Frida**: Dynamic instrumentation toolkit, widely used for hooking Android apps and tracing runtime behaviour [[link]](https://github.com/frida/frida)
- **MobSF**: Mobile Security Framework, automated static and dynamic analysis of Android/iOS apps [[link]](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- **APKiD**: Identifies packers, protectors, obfuscators and compilers used in APKs [[link]](https://github.com/rednaga/APKiD)
- **Quark-Engine**: Rule-based Android malware scoring and behaviour analysis [[link]](https://github.com/quark-engine/quark-engine)



<h2 id="5"> Supplementary materials </h2>

### Deep learning 
Research Papers
- Deep learning - LeCun, Yann, Yoshua Bengio, and Geoffrey Hinton. Nature, 2015, [[pdf]](https://www.nature.com/articles/nature14539)
- Deep learning - Goodfellow, Ian, et al. MIT press, 2016, [[pdf1]](https://synapse.koreamed.org/upload/SynapseData/PDFData/1088HIR/hir-22-351.pdf)[[pdf2]](http://www.academia.edu/download/53631590/Deep_Learning_Bengio_2015-10-03.pdf)
- Deep learning in neural networks: An overview - Schmidhuber, Jürgen. Neural networks, 2015, [[pdf]](https://www.sciencedirect.com/science/article/pii/S0893608014002135)

Online Tutorials and Repositories
-  Awesome - Most Cited Deep Learning Papers - [[Project link]](https://github.com/terryum/awesome-deep-learning-papers#natural-language-processing--rnns)
-  Deep Learning Papers Reading Roadmap - [[Project link]](https://github.com/floodsung/Deep-Learning-Papers-Reading-Roadmap)
-  Top Deep Learning Projects -[[Project link]](https://github.com/aymericdamien/TopDeepLearning)
-  Tracking Progress in Natural Language Processing -[[Project link]](https://github.com/sebastianruder/NLP-progress)
-  Deep Learning Tutorial - by Haozan Liang, only Chinese version, continously maintaining and updating, [[Project link]](https://github.com/Mikoto10032/DeepLearning)

Tools: [Tensorflow](https://github.com/tensorflow/tensorflow), [keras](https://github.com/keras-team/keras), [scikit-learn](https://github.com/scikit-learn/scikit-learn), [pytorch](https://github.com/pytorch/pytorch)

### Android Malware Analysis
Research Papers
- Android security: a survey of issues, malware penetration, and defenses - Faruki P, Bharmal A, Laxmi V, et al. IEEE communications surveys & tutorials, 2014, [[pdf]](https://ieeexplore.ieee.org/abstract/document/6999911/) 
- A taxonomy and qualitative comparison of program analysis techniques for security assessment of android software - Sadeghi A, Bagheri H, Garcia J, et al. IEEE Transactions on Software Engineering, 2016,  [[pdf]](https://ieeexplore.ieee.org/abstract/document/7583740/)
- The Evolution of Android Malware and Android Analysis Techniques - Tam K, Feizollah A, Anuar N B, et al. ACM Computing Surveys (CSUR), 2017, [[pdf]](https://dl.acm.org/doi/abs/10.1145/3017427)
- Static analysis of android apps: A systematic literature review - Li L, Bissyandé T F, Papadakis M, et al. Information and Software Technology, 2017, [[pdf]](http://158.64.76.181/bitstream/10993/31636/1/li2017static.pdf) [[Project link]](http://lilicoding.github.io/SA3Repo/)
- A Survey on Malware Detection Using Data Mining Techniques - Ye Y, Li T, Adjeroh D, et al. ACM Computing Surveys (CSUR), 2017, [[pdf]](https://dl.acm.org/doi/abs/10.1145/3073559)
- A survey on various threats and current state of security in android platform - Bhat P, Dutta K. ACM Computing Surveys (CSUR), 2019, [[pdf]](https://dl.acm.org/doi/abs/10.1145/3301285)
- A survey of Android malware detection with deep neural models - Qiu J, Zhang J, Luo W, et al. ACM Computing Surveys (CSUR), 2020,  [[pdf]](https://dl.acm.org/doi/abs/10.1145/3417978)
- Deep Learning for Zero-day Malware Detection and Classification: A Survey - Deldar F, Abadi M. ACM Computing Surveys (CSUR), 2023,  [[pdf]](https://doi.org/10.1145/3605775)
- A Survey of Recent Advances in Deep Learning Models for Detecting Malware in Desktop and Mobile Platforms - Maniriho P, Mahmood A N, Chowdhury M J M. ACM Computing Surveys (CSUR), 2024, [[pdf]](https://doi.org/10.1145/3638240)
- A Survey on Malware Detection with Graph Representation Learning - Bilot T, El Madhoun N, Al Agha K, Zouaoui A. ACM Computing Surveys (CSUR), 2024, [[pdf]](https://doi.org/10.1145/3664649)
- A Comprehensive Analysis of Explainable AI for Malware Hunting - Saqib M, Mahdavifar S, Fung B C M, Charland P. ACM Computing Surveys (CSUR), 2024, [[pdf]](https://doi.org/10.1145/3677374)
- Malware Detection with Artificial Intelligence: A Systematic Literature Review - Gaber M G, Ahmed M, Janicke H. ACM Computing Surveys (CSUR), 2024, [[pdf]](https://doi.org/10.1145/3638552)
- Adversarial Patterns: Building Robust Android Malware Classifiers - Bhusal D, Rastogi N. ACM Computing Surveys (CSUR), 2025, [[pdf]](https://doi.org/10.1145/3717607)
- Characterization of Android Malwares and their families - Sharma T, Rattan D. ACM Computing Surveys (CSUR), 2025, [[pdf]](https://doi.org/10.1145/3708500)
- SoK: Leveraging Transformers for Malware Analysis - Kunwar P, Aryal K, Gupta M, Abdelsalam M. IEEE Transactions on Dependable and Secure Computing (TDSC), 2025, [[pdf]](https://doi.org/10.1109/tdsc.2025.3576708)


<h2 id="6"> Recent Publications </h2>

Recent relevant studies (Last update: 2026-12, we welcome our fellow researchers to update recent works)

### 2026
- [Retrofit: Continual Learning with Controlled Forgetting for Binary Security Detection and Analysis](https://www.usenix.org/conference/usenixsecurity26/presentation/he-yiling); in USENIX Security Symposium, 2026; `DL`; *drift evaluation on Android (Transcendent dataset)*; [[arXiv]](https://arxiv.org/abs/2511.11439)
- [As Seasons Change: Temporal Feature Powers Malware Classification](https://doi.org/10.1145/3830454.3846658); in ACM Conference on Computer and Communications Security (CCS), 2026; `DL (mixture of experts)` (G-MoE); *evaluated mainly on Android, plus Windows PE*
- [HYDRA: Proactive Android Malware Drift Adaptation via Hierarchical Graph Contrastive Learning](https://doi.org/10.1145/3830454.3832684); in ACM Conference on Computer and Communications Security (CCS), 2026; `graph contrastive learning`; [[arXiv]](https://arxiv.org/abs/2609.26352)
- [Towards Scalable and Interpretable Mobile App Risk Analysis via Large Language Models](https://doi.org/10.1145/3744916.3773184); in IEEE/ACM International Conference on Software Engineering (ICSE), 2026; `LLM` (Mars); [[arXiv]](https://arxiv.org/abs/2508.15606)
- [Is "Knowing It's Malicious" Enough? Evaluating LLMs for Fine-Grained Malware Behavior Auditing](https://doi.org/10.1145/3832187); in ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2026; `LLM` (MalEval); [[arXiv]](https://arxiv.org/abs/2509.14335) [[Code]](https://github.com/ZhengXR930/MalEval)
- [The Illusion of Success: Learning-Based Android Malware Detectors (Replicability Study)](https://doi.org/10.1145/3832233); in ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2026; `ML/DL`
- [DRMD: Deep Reinforcement Learning for Malware Detection Under Concept Drift](https://doi.org/10.1609/aaai.v40i2.37053); in AAAI Conference on Artificial Intelligence (AAAI), 2026; `DRL`; [[arXiv]](https://arxiv.org/abs/2508.18839)
- [LAMDA: A Longitudinal Android Malware Benchmark for Concept Drift Analysis](https://iclr.cc/virtual/2026/poster/10011850); in International Conference on Learning Representations (ICLR), 2026; `dataset`; [[arXiv]](https://arxiv.org/abs/2505.18551) [[Project]](https://iqsec-lab.github.io/LAMDA/) [[Dataset]](https://huggingface.co/datasets/IQSeC-Lab/LAMDA)
- [FCGHunter: Towards Evaluating Robustness of Graph-Based Android Malware Detection](https://doi.org/10.1109/tse.2025.3626788); in IEEE Transactions on Software Engineering (TSE), 2026; `ML/DL`; [[arXiv]](https://arxiv.org/abs/2504.19456)
- [MALIGN: Method-Level Alignment for Android Malware Detection with Multimodal Hierarchical Fusion](https://doi.org/10.1109/tse.2026.3729562); in IEEE Transactions on Software Engineering (TSE), 2026; `ML/DL`
- [TIF: Learning Temporal Invariance in Android Malware Detectors](https://doi.org/10.1109/tse.2026.3698484); in IEEE Transactions on Software Engineering (TSE), 2026; `DL (invariant learning)`; [[arXiv]](https://arxiv.org/abs/2502.05098)
- [Towards Robust Android Malware Detection under Concept Drift and Code Obfuscation](https://doi.org/10.1109/tse.2026.3725737); in IEEE Transactions on Software Engineering (TSE), 2026; `ML/DL`
- [Seeking Certainty from Uncertainty: A Training Framework for Android Malware Detection Resilient to Label Noise](https://doi.org/10.1145/3796231); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2026; `ML/DL` (CoNoMAD)
- [Towards Improved DNN-Based Android Malware Detection via Uncertainty Estimation](https://doi.org/10.1145/3807456); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2026; `DL`
- [Unraveling the Key of Machine Learning-based Android Malware Detection](https://doi.org/10.1145/3809491); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2026; `ML/DL (12 re-implemented detectors)`; [[arXiv]](https://arxiv.org/abs/2402.02953)
- [MalFlows: Context-Aware Fusion of Heterogeneous Flow Semantics for Android Malware Detection](https://doi.org/10.1109/tdsc.2026.3656972); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2026; `DL (HIN embedding + attention)`; [[arXiv]](https://arxiv.org/abs/2508.03588)
- [MalPurifier: Enhancing Android Malware Detection With Adversarial Purification Against Evasion Attacks](https://doi.org/10.1109/tdsc.2026.3691948); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2026; `DL (denoising autoencoder)`; [[arXiv]](https://arxiv.org/abs/2312.06423)
- [Understanding Concept Drift With Deprecated Permissions in Android Malware Detection](https://doi.org/10.1109/tdsc.2026.3682216); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2026; `ML/DL`; [[arXiv]](https://arxiv.org/abs/2507.22231)
- [Why Not Diversify Triggers? APK-Specific Backdoor Attack Against Android Malware Detection](https://doi.org/10.1109/tdsc.2025.3642903); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2026; `ML/DL`
- [Defending Against Adversarial Malware Attacks on ML-Based Android Malware Detection Methods](https://doi.org/10.1109/tifs.2026.3729519); in IEEE Transactions on Information Forensics and Security (TIFS), 2026; `ML/DL` (ADD); [[arXiv]](https://arxiv.org/abs/2501.13782)
- [DriftTrace: Combating Concept Drift in Security Applications Through Detection and Explanation](https://doi.org/10.1109/tifs.2026.3659398); in IEEE Transactions on Information Forensics and Security (TIFS), 2026; `DL (contrastive autoencoder)`; *evaluated on Android malware (Drebin, MalDroid2020) and network intrusion data*
- [Regression-Aware Continual Learning for Android Malware Detection](https://doi.org/10.1109/tifs.2026.3714132); in IEEE Transactions on Information Forensics and Security (TIFS), 2026; `ML/DL`; [[arXiv]](https://arxiv.org/abs/2507.18313)
- [Trust Under Siege: Label Spoofing Attacks Against Machine Learning for Android Malware Detection](https://doi.org/10.1109/tifs.2026.3671128); in IEEE Transactions on Information Forensics and Security (TIFS), 2026; `ML/DL` (AndroVenom); [[arXiv]](https://arxiv.org/abs/2503.11841)
- [FALCON: Federated Active Learning-Based Concept Drift Adaptation for Malware Detection](https://doi.org/10.1109/tmc.2026.3684501); in IEEE Transactions on Mobile Computing (TMC), 2026; `ML/DL`
- [Beyond Conventional Triggers: Auto-Contextualized Covert Triggers for Android Logic Bombs](https://doi.org/10.14722/ndss.2026.240348); in Network and Distributed System Security Symposium (NDSS), 2026; `no ML` (SensorBomb)
- [Real or Rogue? Detecting Malicious Miniapps with Deceptive Reporting Interface](https://doi.org/10.1145/3774904.3792470); in The ACM Web Conference (WWW), 2026; `no ML`
- [PIEDChecker: Uncover Permissions-Independent Emulation-Detection Methods in Android System](https://doi.org/10.1109/tdsc.2025.3629678); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2026; `no ML`
- [Knowledge is Power: A Knowledge Graph-Based Approach for Mobile Malware Traceability Analysis](https://doi.org/10.1109/tmc.2026.3673942); in IEEE Transactions on Mobile Computing (TMC), 2026; `no ML`
- [RepkHunter: Obfuscation-Resilient Detection for Repackaged Mobile Applications](https://doi.org/10.1109/tmc.2026.3675510); in IEEE Transactions on Mobile Computing (TMC), 2026; `no ML`

### 2025
- [Fighting Fire with Fire: Continuous Attack for Adversarial Android Malware Detection](https://www.usenix.org/conference/usenixsecurity25/presentation/zhang-yinyuan); in USENIX Security Symposium, 2025; `DL` (HagDe)
- [Combating Concept Drift with Explanatory Detection and Adaptation for Android Malware Classification](https://doi.org/10.1145/3719027.3744792); in ACM Conference on Computer and Communications Security (CCS), 2025; `DL (contrastive autoencoder)` (DREAM); [[arXiv]](https://arxiv.org/abs/2405.04095)
- [Deep Learning from Imperfectly Labeled Malware Data](https://doi.org/10.1145/3719027.3765197); in ACM Conference on Computer and Communications Security (CCS), 2025; `DL`; *evaluated on Android binaries*
- [ForeDroid: Scenario-Aware Analysis for Android Malware Detection and Explanation](https://doi.org/10.1145/3719027.3765207); in ACM Conference on Computer and Communications Security (CCS), 2025; `LLM`
- [Automated Malware Assembly Line: Uniting Piggybacking and Adversarial Example in Android Malware Generation](https://doi.org/10.14722/ndss.2025.241933); in Network and Distributed System Security Symposium (NDSS), 2025; `ML/DL`
- [Careful About What App Promotion Ads Recommend! Detecting and Explaining Malware Promotion via App Promotion Graph](https://doi.org/10.14722/ndss.2025.230051); in Network and Distributed System Security Symposium (NDSS), 2025; `graph learning` (ADGPE); [[arXiv]](https://arxiv.org/abs/2410.07588)
- [Density Boosts Everything: A One-stop Strategy for Improving Performance, Robustness, and Sustainability of Malware Detectors](https://doi.org/10.14722/ndss.2025.240336); in Network and Distributed System Security Symposium (NDSS), 2025; `ML/DL`; *evaluated on Windows PE, Android and PDF malware*
- [PBP: Post-training Backdoor Purification for Malware Classifiers](https://doi.org/10.14722/ndss.2025.240603); in Network and Distributed System Security Symposium (NDSS), 2025; `DL`; *evaluated on EMBER (Windows) and AndroZoo (Android)*; [[arXiv]](https://arxiv.org/abs/2412.03441) [[Code]](https://github.com/judydnguyen/pbp-backdoor-purification-official)
- [TacDroid: Detection of Illicit Apps Through Hybrid Analysis of UI-Based Transition Graphs](https://doi.org/10.1109/icse55347.2025.00111); in IEEE/ACM International Conference on Software Engineering (ICSE), 2025; `DL (graph autoencoder)`
- [Mitigating Emergent Malware Label Noise in DNN-Based Android Malware Detection](https://doi.org/10.1145/3715769); in ACM International Conference on the Foundations of Software Engineering (FSE), 2025; `DL`
- [AgentDroid: A Multi-Agent Tool for Detecting Fraudulent Android Applications](https://doi.org/10.1109/ase63991.2025.00362); in IEEE/ACM International Conference on Automated Software Engineering (ASE), 2025; `LLM agents`; *Tool Demonstration track*; [[arXiv]](https://arxiv.org/abs/2503.12163)
- [RAML: Toward Retrieval-Augmented Localization of Malicious Payloads in Android Apps](https://doi.org/10.1109/ase63991.2025.00351); in IEEE/ACM International Conference on Automated Software Engineering (ASE), 2025; `LLM`; *NIER track*; [[Code]](https://github.com/Trustworthy-Software/RAML)
- [Understanding Model Weaknesses: A Path to Strengthening DNN-Based Android Malware Detection](https://doi.org/10.1145/3728884); in ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2025; `DL`
- [MalCL: Leveraging GAN-Based Generative Replay to Combat Catastrophic Forgetting in Malware Classification](https://doi.org/10.1609/aaai.v39i1.32047); in AAAI Conference on Artificial Intelligence (AAAI), 2025; `DL (GAN replay)`; *evaluated on Windows and Android malware*; [[arXiv]](https://arxiv.org/abs/2501.01110) [[Code]](https://github.com/MalwareReplayGAN/MalCL)
- [EMBER2024 - A Benchmark Dataset for Holistic Evaluation of Malware Classifiers](https://doi.org/10.1145/3711896.3737431); in ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD), 2025; `dataset`; *multi-format dataset including 256K Android APKs*; [[arXiv]](https://arxiv.org/abs/2506.05074) [[Code]](https://github.com/FutureComputing4AI/EMBER2024)
- [Multimodal Fusion for Android Malware Detection Based on Large Pre-Trained Models](https://doi.org/10.1109/tse.2025.3557577); in IEEE Transactions on Software Engineering (TSE), 2025; `LLM / pre-trained models`
- [Beyond Decision: Android Malware Description Generation through Profiling Malicious Behavior Trajectory](https://doi.org/10.1145/3715909); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2025; `LLM` (ProMal)
- [Characterizing Installation- and Run-time Compatibility Issues in Android Benign Apps and Malware](https://doi.org/10.1145/3725810); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2025; `empirical`
- [Enhancing Android Malware Detection: The Influence of ChatGPT on Decision-centric Task](https://doi.org/10.1145/3720541); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2025; `LLM`; [[arXiv]](https://arxiv.org/abs/2410.04352)
- [Temporal-Incremental Learning for Android Malware Detection](https://doi.org/10.1145/3702990); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2025; `ML/DL`
- [Effectiveness of Moving Target Defenses for Adversarial Attacks in ML-Based Malware Detection](https://doi.org/10.1109/tdsc.2025.3542237); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2025; `ML/DL`; *evaluated on Android and Windows malware*; [[arXiv]](https://arxiv.org/abs/2302.00537)
- [GNNDroid: Graph-Learning Based Malware Detection for Android Apps With Native Code](https://doi.org/10.1109/tdsc.2024.3444913); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2025; `GNN`
- [MalScan: Android Malware Detection Based on Social-Network Centrality Analysis](https://doi.org/10.1109/tdsc.2025.3561944); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2025; `classical ML (ensemble)`
- [ASDroid: Resisting Evolving Android Malware With API Clusters Derived From Source Code](https://doi.org/10.1109/tifs.2025.3536280); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `ML/DL`
- [An Efficient Adversarial Attack on FCG-Based Android Malware Detection Systems](https://doi.org/10.1109/tifs.2025.3607270); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `ML/DL`
- [DeepVMUnProtect: Neural Network-Based Recovery of VM-Protected Android Apps for Semantics-Aware Malware Detection](https://doi.org/10.1109/tifs.2025.3550049); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `DL`
- [Detecting Android Malware by Visualizing App Behaviors From Multiple Complementary Views](https://doi.org/10.1109/tifs.2025.3547301); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `DL` (LensDroid); [[arXiv]](https://arxiv.org/abs/2410.06157)
- [Interpretable Defense Against Structural Adversarial Attacks on Android Malware Detection](https://doi.org/10.1109/tifs.2025.3639962); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `graph DL` (IADGuard)
- [Understanding Miniapp Malware: Identification, Dissection, and Characterization](https://doi.org/10.14722/ndss.2025.230082); in Network and Distributed System Security Symposium (NDSS), 2025; `no ML`
- [RansomSentry: Runtime Detection of Android Ransomware With Compiler-Based Instrumentation](https://doi.org/10.1109/tdsc.2025.3529119); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2025; `no ML`
- [BPFDex: Enabling Robust Android Apps Unpacking via Android Kernel](https://doi.org/10.1109/tifs.2025.3594559); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `no ML`
- [Gupacker: Generalized Unpacking Framework for Android Malware](https://doi.org/10.1109/tifs.2025.3558592); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `no ML`
- [UTRDCL: Stealthy DCL-Based Obfuscation and Its Attacks and Defenses in Android](https://doi.org/10.1109/tifs.2025.3601338); in IEEE Transactions on Information Forensics and Security (TIFS), 2025; `no ML`

### 2024
- [DARKFLEECE: Probing the Dark Side of Android Subscription Apps](https://www.usenix.org/conference/usenixsecurity24/presentation/yue); in USENIX Security Symposium, 2024; `ML/DL`
- [Detecting and Mitigating Sampling Bias in Cybersecurity with Unlabeled Data](https://www.usenix.org/conference/usenixsecurity24/presentation/thirumuruganathan); in USENIX Security Symposium, 2024; `ML/DL`; *Android malware experiments on AndroZoo, plus web-domain and intrusion-detection data*
- [UIHash: Detecting Similar Android UIs through Grid-Based Visual Appearance Representation](https://www.usenix.org/conference/usenixsecurity24/presentation/li-jiawei); in USENIX Security Symposium, 2024; `DL (CNN + Siamese)`
- [A Comprehensive Study of Learning-based Android Malware Detectors under Challenging Environments](https://doi.org/10.1145/3597503.3623320); in IEEE/ACM International Conference on Software Engineering (ICSE), 2024; `ML/DL (12 detectors)`
- [MalCertain: Enhancing Deep Neural Network Based Android Malware Detection by Tackling Prediction Uncertainty](https://doi.org/10.1145/3597503.3639122); in IEEE/ACM International Conference on Software Engineering (ICSE), 2024; `DL`
- [Android Malware Family Labeling: Perspectives from the Industry](https://doi.org/10.1145/3691620.3695280); in IEEE/ACM International Conference on Automated Software Engineering (ASE), 2024; `empirical`
- [MaskDroid: Robust Android Malware Detection with Masked Graph Representations](https://doi.org/10.1145/3691620.3695008); in IEEE/ACM International Conference on Automated Software Engineering (ASE), 2024; `GNN`; [[arXiv]](https://arxiv.org/abs/2409.19594)
- [Uncovering and Mitigating the Impact of Code Obfuscation on Dataset Annotation with Antivirus Engines](https://doi.org/10.1145/3650212.3680302); in ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2024; `empirical`
- [Meta-Learning for Multi-Family Android Malware Classification](https://doi.org/10.1145/3664806); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2024; `ML/DL (meta-learning)` (Meta-MAMC)
- [Demystifying the Evolution of Android Malware Variants](https://doi.org/10.1109/tdsc.2023.3325912); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2024; `classical ML (clustering)` (PhyloNet)
- [EAGLE: Evasion Attacks Guided by Local Explanations Against Android Malware Classification](https://doi.org/10.1109/tdsc.2023.3324265); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2024; `ML/DL`
- [Improving Logic Bomb Identification in Android Apps via Context-Aware Anomaly Detection](https://doi.org/10.1109/tdsc.2024.3358979); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2024; `classical ML (one-class SVM)` (Difuzer++)
- [Multi-label Classification for Android Malware Based on Active Learning](https://doi.org/10.1109/tdsc.2022.3213689); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2024; `ML/DL (active learning)` (MLCDroid); [[arXiv]](https://arxiv.org/abs/2410.06444)
- [MTDroid: A Moving Target Defense-Based Android Malware Detector Against Evasion Attacks](https://doi.org/10.1109/tifs.2024.3414339); in IEEE Transactions on Information Forensics and Security (TIFS), 2024; `classical ML (ensemble)`
- [Sensitive Behavioral Chain-Focused Android Malware Detection Fused With AST Semantics](https://doi.org/10.1109/tifs.2024.3468891); in IEEE Transactions on Information Forensics and Security (TIFS), 2024; `ML/DL` (AndroAnalyzer)
- [DVa: Extracting Victims and Abuse Vectors from Android Accessibility Malware](https://www.usenix.org/conference/usenixsecurity24/presentation/xu-haichuan); in USENIX Security Symposium, 2024; `no ML`
- [A Longitudinal Analysis Of Replicas in the Wild Wild Android](https://doi.org/10.1145/3691620.3695546); in IEEE/ACM International Conference on Automated Software Engineering (ASE), 2024; `no ML` (RepFinder)
- [Lifting the Grey Curtain: Analyzing the Ecosystem of Android Scam Apps](https://doi.org/10.1109/tdsc.2023.3329205); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2024; `no ML`

### 2023
- [Are Machine Learning Models for Malware Detection Ready for Prime Time?](https://ieeexplore.ieee.org/document/10102612/); in IEEE Security & Privacy Magazine, 2023
- [Efficient Query-Based Attack against ML-Based Android Malware Detection under Zero Knowledge Setting](https://arxiv.org/abs/2309.01866); in Proc. of ACM Conference on Computer and Communications Security (CCS), 2023; [Code](https://github.com/gnipping/AdvDroidZero-Access-Instructions)
- [RPAL-Recovering Malware Classifiers from Data Poisoning using Active Learning](https://fabio.pierazzi.com/assets/pdf/ccs23-poster-mcfadden.pdf); in Proc. of ACM Conference on Computer and Communications Security (CCS), 2023;
- [Enhancing Malware Detection for Android Apps: Detecting Fine-granularity Malicious Components](https://eprints.gla.ac.uk/304343/); in 38th IEEE/ACM International Conference on Automated Software Engineering (ASE); 2023;
- [Continuous Learning for Android Malware Detection](https://arxiv.org/abs/2302.04332); in USENIX Security, 2023;[[Code]](https://github.com/wagner-group/active-learning)
- [Humans vs. Machines in Malware Classification](https://www.usenix.org/conference/usenixsecurity23/presentation/aonzo); in Usenix Security, 2023
- [Bad Snakes: Understanding and Improving Python Package Index Malware Scanning](https://zenodo.org/record/7578941#.Y_76euzP16o); in International Conference on Software Engineering (ICSE), 2023
- [RGDroid: Detecting Android Malware with Graph Convolutional Networks against Structural Attack](https://saner2023.must.edu.mo/accepted); in IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER),2023
- [Adversarial Training for Raw-Binary Malware Classifiers](https://www.usenix.org/conference/usenixsecurity23/presentation/lucas); in Usenix Security, 2023
- [Black-box Adversarial Example Attack towards FCG Based Android Malware Detection under Incomplete Feature Information](https://www.usenix.org/conference/usenixsecurity23/presentation/liheng); in Usenix Security, 2023
- [One Size Does not Fit All: Quantifying the Risk of Malicious App Encounters for Different Android User Profiles](https://www.usenix.org/conference/usenixsecurity23/presentation/dambra); in Usenix Security, 2023
- [Post-GDPR Threat Hunting on Android Phones: Dissecting OS-level Safeguards of User-unresettable Identifiers](https://www.ndss-symposium.org/ndss-paper/post-gdpr-threat-hunting-on-android-phones-dissecting-os-level-safeguards-of-user-unresettable-identifiers/); in Proc. Network and Distributed Systems Security Symposium (NDSS), 2023;
- [Guided Retraining to Enhance the Detection of Difficult Android Malware](https://doi.org/10.1145/3597926.3598123); in The ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2023; [code](https://github.com/Trustworthy-Software/GuidedRetraining)
- [DeUEDroid: Detecting Underground Economy Apps Based on UTG Similarity](https://dl.acm.org/doi/pdf/10.1145/3597926.3598051); in The ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2023; [code](https://github.com/HypoopyH/DeUEDroid)
- [API2Vec: Learning Representations of API Sequences for Malware Detection](https://doi.org/10.1145/3597926.3598054); in The ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2023
- [Jigsaw Puzzle: Selective Backdoor Attack to Subvert Malware Classifiers](https://arxiv.org/abs/2202.05470); in IEEE Symposium on Security and Privacy (S&P), 2023;
- [Understanding the (In) Security of Cross-side Face Verification Systems in Mobile Apps: A System Perspective](https://xhzhang.github.io/files/XFVSChecker-S&P23.pdf); in IEEE Symposium on Security and Privacy (S&P), 2023;
- [From Grim Reality to Practical Solution: Malware Classification in Real-World Noise](https://doi.org/10.1109/sp46215.2023.10179453); in IEEE Symposium on Security and Privacy (S&P), 2023;
- [Disguising Attacks with Explanation-Aware Backdoors](https://intellisec.org/pubs/2023-ieeesp.pdf); in IEEE Symposium on Security and Privacy (S&P), 2023;
- [Android, notify me when it is time to go phishing](https://s3.eurecom.fr/post/2023/03/02/android-notify-me-when-it-is-time-to-go-phishing/); in IEEE European Symposium on Security and Privacy (EuroS&P), 2023
- [Is It Overkill? Analyzing Feature-Space Concept Drift in Malware Detectors](https://gangw.cs.illinois.edu/feature-drift.pdf); in IEEE S&P on Deep Learning Security and Privacy Workshop, 2023
- [PAD: Towards Principled Adversarial Malware Detection Against Evasion Attacks](https://arxiv.org/pdf/2302.11328.pdf); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2023
- [Comprehensive Android Malware Detection Based on Federated Learning Architecture](https://ieeexplore.ieee.org/abstract/document/10155173/); in IEEE Transactions on Information Forensics and Security (TIFS), 2023
- [Experimental comparison of features, analyses, and classifiers for Android malware detection](https://link.springer.com/article/10.1007/s10664-023-10375-y); in Empirical Software Engineering, 2023
- [FINER: Enhancing State-of-the-art Classifiers with Feature Attribution to Facilitate Security Analysis](https://doi.org/10.1145/3576915.3616599); in ACM Conference on Computer and Communications Security (CCS), 2023; `DL`; *case studies include Android malware detection*; [[arXiv]](https://arxiv.org/abs/2308.05362)
- [Mate! Are You Really Aware? An Explainability-Guided Testing Framework for Robustness of Malware Detectors](https://doi.org/10.1145/3611643.3616309); in ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE), 2023; `ML/DL`; *evaluated on Android (Drebin/MaMaDroid detectors) and Windows PE*; [[arXiv]](https://arxiv.org/abs/2111.10085)
- [MsDroid: Identifying Malicious Snippets for Android Malware Detection](https://doi.org/10.1109/tdsc.2022.3168285); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2023; `GNN`
- [Slowing Down the Aging of Learning-Based Malware Detectors With API Knowledge](https://doi.org/10.1109/tdsc.2022.3144697); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2023; `ML/DL`
- [MalProtect: Stateful Defense Against Adversarial Query Attacks in ML-Based Malware Detection](https://doi.org/10.1109/tifs.2023.3293959); in IEEE Transactions on Information Forensics and Security (TIFS), 2023; `ML/DL`; *evaluated on Android and Windows malware*; [[arXiv]](https://arxiv.org/abs/2302.10739)
- [Obfuscation-Resilient Android Malware Analysis Based on Complementary Features](https://doi.org/10.1109/tifs.2023.3302509); in IEEE Transactions on Information Forensics and Security (TIFS), 2023; `ML/DL` (CorDroid)
- [XMD: An Expansive Hardware-Telemetry-Based Mobile Malware Detector for Endpoint Detection](https://doi.org/10.1109/tifs.2023.3318969); in IEEE Transactions on Information Forensics and Security (TIFS), 2023; `ML/DL`; [[arXiv]](https://arxiv.org/abs/2206.12447)
- [Demystifying Hidden Sensitive Operations in Android Apps](https://doi.org/10.1145/3574158); in ACM Transactions on Software Engineering and Methodology (TOSEM), 2023; `no ML` (HiSenDroid); [[arXiv]](https://arxiv.org/abs/2210.10997)
- [IAFDroid: Demystifying Collusion Attacks in Android Ecosystem via Precise Inter-App Analysis](https://doi.org/10.1109/tifs.2023.3267666); in IEEE Transactions on Information Forensics and Security (TIFS), 2023; `no ML`

### 2022
-  [A Large-scale Temporal Measurement of Android Malicious Apps: Persistence, Migration, and Lessons Learned](https://www.usenix.org/conference/usenixsecurity22/presentation/shen-yun); in 31st USENIX Security Symposium (USENIX Security 22), 2022
-  [The Droid is in the Details: Environment-aware Evasion of Android Sandboxes](https://droid-in-the-details.github.io/droid_in_the_details.pdf); in Proc. Network and Distributed Systems Security Symposium (NDSS), 2022; [code](https://droid-in-the-details.github.io/)
-  [MalWhiteout: Reducing Label Errors in Android Malware Detection](https://dl.acm.org/doi/abs/10.1145/3551349.3560418); in 37th IEEE/ACM International Conference on Automated Software Engineering (ASE); 2022; [code](https://github.com/MalTools/MalWhiteout)
-  [Explainable AI for Android Malware Detection: Towards Understanding Why the Models Perform So Well?](https://www.researchgate.net/publication/362885641_Explainable_AI_for_Android_Malware_Detection_Towards_Understanding_Why_the_Models_Perform_So_Well); in International Symposium on Software Reliability Engineering (ISSRE), 2022
-  [TaintBench: Automatic real-world malware benchmarking of Android taint analyses](https://link.springer.com/article/10.1007/s10664-021-10013-5); in Empirical Software Engineering, 2022
-  [A Deep Dive Inside DREBIN: An Explorative Analysis beyond Android Malware Detection Scores](https://dl.acm.org/doi/full/10.1145/3503463); in ACM Transactions on Privacy and Security, 2022
-  [Rotten Apples Spoil the Bunch: An Anatomy of Google Play Malware](https://people.ece.ubc.ca/mjulia/publications/GooglePlayMalware_2022.pdf); in International Conference on Software Engineering (ICSE), 2022, [online](https://resess.github.io/artifacts/GooglePlayMalwareAnalysis/index.html)
- [Transcending TRANSCEND: Revisiting Malware Classification in the Presence of Concept Drift](https://doi.org/10.1109/sp46214.2022.9833659); in IEEE Symposium on Security and Privacy (S&P), 2022; [code](https://github.com/s2labres/transcendent-release)
- [Debiasing Android Malware Datasets: How Can I Trust Your Results If Your Dataset Is Biased?](https://ieeexplore.ieee.org/document/9787514); in IEEE Transactions on Information Forensics and Security (TIFS), 2022
- [Eight Years of Rider Measurement in the Android Malware Ecosystem](https://ieeexplore.ieee.org/abstract/document/9050439); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2022
- [AndroOBFS: Time-tagged Obfuscated Android Malware Dataset with Family Information](https://ieeexplore.ieee.org/document/9796156); in IEEE/ACM 19th International Conference on Mining Software Repositories (MSR), 2022
- [On the Relativity of Time: Implications and Challenges of Data Drift on Long-Term Effective Android Malware Detection](https://www.sciencedirect.com/science/article/pii/S0167404822002292); in Computers & Security, 2022 
- [Contrastive Learning for Robust Android Malware Familial Classification](https://ieeexplore.ieee.org/abstract/document/9936693); in IEEE Transactions on Dependable and Secure Computing (TDSC), 2022 
- [Understanding Real-world Threats to Deep Learning Models in Android Apps](https://dl.acm.org/doi/abs/10.1145/3548606.3559388); in ACM SIGSAC Conference on Computer and Communications Security (CCS), 2022 
- [Exposing the Rat in the Tunnel: Using Traffic Analysis for Tor-based Malware Detection](https://dl.acm.org/doi/10.1145/3548606.3560604); in ACM SIGSAC Conference on Computer and Communications Security (CCS), 2022; [code](https://github.com/malfp/tormalwarefp) 
- [Detecting and Measuring Misconfigured Manifests in Android Apps](https://dl.acm.org/doi/abs/10.1145/3548606.3560607); in ACM SIGSAC Conference on Computer and Communications Security (CCS), 2022 
- [DitDetector: Bimodal Learning based on Deceptive Image and Text for Macro Malware Detection](https://dl.acm.org/doi/10.1145/3564625.3567982); in the 38th Annual Computer Security Applications Conference (ACSAC), 2022
- [View from Above: Exploring the Malware Ecosystem from the Upper DNS Hierarchy](https://dl.acm.org/doi/10.1145/3564625.3564646); in the 38th Annual Computer Security Applications Conference (ACSAC), 2022
- [Make Data Reliable: An Explanation-powered Cleaning on Malware Dataset Against Backdoor Poisoning Attacks](https://dl.acm.org/doi/10.1145/3564625.3564661); in the 38th Annual Computer Security Applications Conference (ACSAC), 2022
- [SAUSAGE: Security Analysis of Unix domain Socket usAGE in Android](https://arxiv.org/abs/2204.01516); in IEEE European Symposium on Security and Privacy (EuroS&P), 2022

### 2021
- [MEGDroid: A model-driven event generation framework for dynamic android malware analysis](https://www.sciencedirect.com/science/article/pii/S0950584921000525); Information and Software Technology, 2021
- [GDroid: Android Malware Detection and Classification with Graph Convolutional Network](https://www.sciencedirect.com/science/article/pii/S0167404821000882?casa_token=HjHFMvPKl3EAAAAA:QvjArLT0vwPFa0x4vV6uIFQESTzTuMA_hr_-TqnTNoywXGDtHWvH8Mvrdr2zIQ5PSIRKi8E2pA); Computers & Security, 2021
- [Op2Vec: An Opcode Embedding Technique and Dataset Design for End-to-End Detection of Android Malware](https://arxiv.org/abs/2104.04798);  arXiv preprint arXiv:2104.04798, 2021
- [Towards an interpretable deep learning model for mobile malware detection and family identification](https://www.sciencedirect.com/science/article/pii/S0167404821000225);  Computers & Security, 2021
- [NATICUSdroid: A malware detection framework for Android using native and custom permissions](https://www.sciencedirect.com/science/article/pii/S2214212620308437);  Journal of Information Security and Applications, 2021
-  [Mimosa: Reducing malware analysis overhead with coverings](https://arxiv.org/abs/2101.07328);  arXiv preprint arXiv:2101.07328, 2021.
-  [IoTMalware: Android IoT Malware Detection based on Deep Neural Network and Blockchain Technology](https://arxiv.org/abs/2102.13376); arXiv preprint, 2021.
-  [Formal Equivalence Checking for Mobile Malware Detection and Family Classification](https://ieeexplore.ieee.org/abstract/document/9381654/);  IEEE Transactions on Software Engineering (2021).
-  [A privacy and security analysis of early-deployed COVID-19 contact tracing Android apps](https://link.springer.com/article/10.1007/s10664-020-09934-4); Empirical Software Engineering, 2021, 26(3): 1-51.
-  [Understanding worldwide private information collection on android](https://arxiv.org/abs/2102.12869); arXiv preprint, 2021.
-  [Systematic Mutation-Based Evaluation of the Soundness of Security-Focused Android Static Analysis Techniques](https://dl.acm.org/doi/abs/10.1145/3439802); ACM Transactions on Privacy and Security (TOPS), 2021
-  [Malware Detection employed by Visualization and Deep Neural Network](https://www.sciencedirect.com/science/article/pii/S0167404821000717); Computers & Security, 2021
-  [Malware Detection and Analysis: Challenges and Research Opportunities](https://arxiv.org/abs/2101.08429); arXiv preprint, 2021.
-  [Towards interpreting ML-based automated malware detection models: a survey](https://arxiv.org/abs/2101.06232); arXiv preprint, 2021.
-  [A Novel Few-Shot Malware Classification Approach for Unknown Family Recognition with Multi-Prototype Modeling](https://www.sciencedirect.com/science/article/pii/S0167404821000973); Computers & Security, 2021
-  [Obfuscation-Resilient Executable Payload Extraction From Packed Malware](https://www.usenix.org/conference/usenixsecurity21/presentation/cheng-binlin);{USENIX} Security, 2021
-  [Marked for Disruption: Tracing the Evolution of Malware Delivery Operations Targeted for Takedown](https://arxiv.org/abs/2104.01631); arXiv preprint, 2021.
-  [Lessons Learnt on Reproducibility in Machine Learning Based Android Malware Detection](https://link.springer.com/article/10.1007/s10664-021-09955-7), in Empirical Software Engineering (EMSE).2021
-  [A Novel Android Malware Detection Method Based on Visible User Interface](https://ieeexplore.ieee.org/abstract/document/9724334); in IEEE 20th International Conference on Trust, Security and Privacy in Computing and Communications (TrustCom), 2021
