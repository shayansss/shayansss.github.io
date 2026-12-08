---
permalink: /
author_profile: true
title: "About"
excerpt: "Industrial data science, scientific machine learning and computational engineering."
portfolio: true
---

{% assign portfolio_banner = site.static_files | where: "path", "/images/portfolio-banner.webp" | first %}
{% if portfolio_banner %}
<img src="{{ '/images/portfolio-banner.webp' | relative_url }}" alt="Bridge monitoring, vibration signal processing, machine learning, finite element modeling and cartilage biomechanics" width="2048" height="682" style="display: block; width: 100%; height: auto; margin: 0 0 1.25rem;" fetchpriority="high" decoding="async">
{% endif %}

I am a Senior Data Scientist with a PhD in Computer Science and a background in engineering and applied mathematics. I work on machine learning, time-series analysis and numerical modeling, developing data-driven and physics-informed methods for industrial monitoring, predictive maintenance and scientific simulation. The projects below are my main industrial and academic contributions, excluding smaller projects such as internships.

[Publications (PDF)](/publications.pdf) · [Research code](https://github.com/shayansss)

## Industry

**Senior Data Scientist, [CAEmate](https://caemate.com/)**  
February 2024 to present

I develop data analysis and machine learning methods for structural health monitoring and digital twins, implemented in proprietary software modules for [WeStatiX](https://westatix.com/). Much of my work involves continuous monitoring of bridges, viaducts and other large civil structures. Within the data science team, I develop methods to turn raw vibration and environmental measurements into engineering indicators of structural behavior over time.

- Automated operational modal analysis (OMA), including frequency domain decomposition (FDD) and stochastic subspace identification (SSI).
- Time-series analysis, signal processing, Kalman filtering, clustering of similar structural responses, anomaly detection and sensor data-quality assessment, with an emphasis on reducing manual tuning.
- Scientific machine learning, surrogate modeling, numerical optimization and calibration of finite element models. I develop machine learning models that approximate expensive physics-based simulations to accelerate the estimation of loads, material properties and calibration parameters from measured data.
- Development and maintenance of scientific Python software, collaborative development, testing and mentoring. These workflows connect sensor measurements with finite element models, validation reports and repeatable monitoring pipelines.

**Technologies:** Python, PyTorch, scikit-learn, XGBoost, NumPy, pandas, SciPy, Matplotlib, Seaborn, DuckDB, Parquet/FastParquet, JSON/YAML, MariaDB (MySQL), Git and Linux shell.

**Fields:** Structural health monitoring, digital twins, vibration analysis, machine learning, signal processing, time-series analysis, numerical optimization, civil engineering and engineering physics.

The industrial code and datasets are proprietary and cannot be shared under confidentiality agreements.

## Academic research

My MSc and PhD research focused on computational biomechanics and scientific machine learning.

During my MSc (2 years and 6 months), I developed a multiphasic finite element model to simulate osteoarthritis and the degeneration of joint substructures, particularly articular cartilage. I investigated the role of changes in subchondral bone in fluid movement through the joint and their effects on the chemical and solid constituents of cartilage. My thesis was written primarily in Persian, with the research also published in English in my first journal paper. I was supervised by Prof. Mohammad Haghpanahi and Prof. Mohammad Razi.

During my PhD (4 years and 6 months), I developed data-efficient machine learning methods, including hybrid graph neural networks, to simulate tissue biophysics. My work included numerical pre-stressing, multi-fidelity and multiscale surrogate modeling, and physics-constrained data augmentation. I also developed methods using advanced finite element analysis and numerical optimization to generate high-fidelity training data across different physical fidelities and scales. My English-language dissertation was based on my published papers and research code and was supervised by Prof. Bruno Carpentieri and Prof. Gerhard A. Holzapfel.

**Technologies:** Python, TensorFlow, Keras, NumPy, pandas, SciPy, scikit-learn, Matplotlib, Abaqus Python scripts and Fortran subroutines.

**Fields:** Data science (machine learning), applied mathematics (numerical analysis and optimization), engineering physics (computational biomechanics), continuum mechanics and multiphysics simulation.

For further details, see my [PhD dissertation](https://www.researchgate.net/publication/382241558_Hybrid_Machine_Learning_and_Numerical_Analysis_of_Cartilage_Biomechanics) or the [full list of publications](/publications.pdf).

**Research software**

- [**EHML**](https://github.com/shayansss/ehml): Extended hybrid machine learning for multi-fidelity and multiscale graph learning with physics-constrained data augmentation. [IEEE Access, 2024](https://doi.org/10.1109/ACCESS.2024.3416872).
- [**PSA**](https://github.com/shayansss/psa): Numerical optimization for large-scale pre-stressing of multiphasic cartilage finite element models. [Springer, 2024](https://doi.org/10.1007/978-3-031-55315-8_12).
- [**HML**](https://github.com/shayansss/hml): Multi-fidelity surrogate modeling of finite element simulations, combining inexpensive numerical models with neural networks trained on high-fidelity data. [Computers in Biology and Medicine, 2022](https://doi.org/10.1016/j.compbiomed.2022.105699).
- [**PMSE**](https://github.com/shayansss/pmse): Pointwise mean squared error for visualizing surrogate model errors. [CECNet, 2021](https://doi.org/10.3233/faia210386).
- [**BioUMAT**](https://github.com/shayansss/bioumat): Abaqus Fortran subroutines for multiphasic cartilage modeling, later extended in PSA. [Journal of Engineering in Medicine, 2019](https://doi.org/10.1177/0954411919854011) ([preprint](/files/2019_09_preprint.pdf)).

The [LaTeX source of my PhD dissertation](https://github.com/shayansss/PhD) is also available on GitHub. These repositories are archived versions of the research code and associated materials.

## Teaching and reviewing

I have taught mathematics as a university teaching assistant, mentored junior developers and researchers, and reviewed manuscripts for journals including *Scientific Reports*, *IEEE Geoscience and Remote Sensing Letters*, *Computers in Biology and Medicine*, *Frontiers in Artificial Intelligence* and *Frontiers in Bioengineering and Biotechnology*.

I also share [scientific Python notes and examples](https://github.com/shayansss/python) (in progress).
