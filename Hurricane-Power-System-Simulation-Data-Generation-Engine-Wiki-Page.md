Welcome to the Simulating Transmission Power Infrastructural System Performance during Hurricanes with a Physics-based Data Generation Engine wiki page!

The main objective of the data generation engine is to simulate power infrastructural and network performance during hurricanes with a physics-based process and generate any intermediate data associated with the simulation. The development of this data engine is supported by the National Science Foundation under award 2004658, [Elements: Open Access Data Generation Engine for Bulk Power System under Extreme Windstorms](https://nsf.gov/awardsearch/showAward?AWD_ID=2004658&HistoricalAwards=false).

This wiki page contains the information you need to know more about the background, methodologies, and how to use the software provided.

## Documents provided in this wiki
* Software installation and code implementation guide - WindowOS [(Download)](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/files/9709057/Data_Engine_Installation.Guide_WindowsOS.pdf)
* Software installation and code implementation guide - MacOS [(Download)](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/files/9709060/Data_Engine_Installation.Guide_MacOS.pdf)
* User Manual [(Download)](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/files/9729417/Data_Engine_User.Manual_Final.pdf)

## Background
Power systems are vulnerable to severe weather events like hurricanes. The physical infrastructure of the power system, such as the transmission towers, poles, and substations, are impacted by the hazard loadings (wind speed, flood level) that exceed the design limit. The physical damage to the power infrastructure leads to the topology and network change of the power system and, therefore, power disruption and outage.

The research of power system resilience analysis, planning, proactive action and reaction, and retrofit is facing the critical challenge of the lack of comprehensive and realistic study of the power system vulnerabilities due to the scarcity of real power infrastructural and system data and proper data integration schemes. Therefore, a physics-law-based data generation engine is developed to fill these gaps. The data generation engine includes four elements, A. hazard model, B. infrastructural mapping, C. infrastructural damage simulation, and D. power network simulation. Figure 1 depicts the data flow of the data generation engine.

![Data_Engin_Github_wiki_overview](https://user-images.githubusercontent.com/109985065/191834628-6e3eb9cc-5296-4a75-a497-83644b7b8ddf.jpg)

Figure 1. The dataflow of Elements in the Data Generation Engine

## User Manual
The user manual will guide the user to test and generate hurricane-impacted power infrastructure and network performance data. This manual summarizes the concept, structure, and implementation of the data generation engine v1, demonstrating the benchmark case study of Texas power system performance during Hurricane Harvey.

There are two code branches on GitHub that can execute the benchmark problem in two ways; the [online version](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/tree/Online-Version) contains a main.py run a user-defined setup but requires an optimization software (default is IBM CPLEX), where the [offline version](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/tree/Offline-Version) includes the main_offline.py file runs a demonstrating scenario where the optimization is solved in advance and used default input parameters for software demonstration purpose.

The user manual for running both versions can be found here [(Download)](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/files/9729417/Data_Engine_User.Manual_Final.pdf)

## Developer Manual
The developer manual will enable advanced and experienced users to use this modular open source data engine to evaluate user-defined scenarios.

Coming soon.

## Software Installation Guide
The bulk part of the software is developed with the python programming language and is tested with python version 3.6.
The IBM CPLEX Optimization software is used to calculate the power dispatch after damage impacted the topology of the network.

Here, a brief description of the needed packages is included.
* Download and install Python, Anaconda, and Python IDEs (Spider, Pycharm)
* Download and install IBM CPLEX Optimization software
* Setup IBM CPLEX Python API
* Create Python Local Virtual Environment
* Install the requirements.txt dependency file in the build Python Virtual Environment

The details of the installation guide can be found here for MAC OS User [(Download)](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/files/9709060/Data_Engine_Installation.Guide_MacOS.pdf) and Windows OS User [(Download)](https://github.com/RHIMAL-UF/DataEngine_HurricanePower/files/9709057/Data_Engine_Installation.Guide_WindowsOS.pdf).

## Development Team
The software is jointly developed by the University of Florida and the University of Utah.
### Project PIs
[Dr. Zhaoxia Pu](https://faculty.utah.edu/u0439327-ZHAOXIA_PU/hm/index.hml) 

[Research team website](https://www.inscc.utah.edu/~pu/)

Professor, Dept. of Atmospheric Sciences, University of Utah

[Dr. Mostafa Ardakani](https://faculty.utah.edu/u6008459-Mostafa_Sahraei-Ardakani/hm/index.hml) 

[Research team website](https://ardakani.ece.utah.edu/)

Associate Professor, Elect & Computer Engineering, University of Utah 

[Dr. Gaby Ou](https://www.essie.ufl.edu/people/name/ge-ou/) 

[Research team website](https://rhimal.essie.ufl.edu/)

Assistant Professor, Civil and Coastal Engineering, University of Florida
***
### Students contributors
Dr. Xin Li

Ph.D. Atmospheric Sciences

University of Utah

Wind field data preparation and generation

---

Xiao Zhu

Ph.D. Candidate, Civil and Coastal Engineering

University of Florida

Software development, infrastructural data generation, and infrastructural damage simulation

---

Fatemeh Jafarishiadeh

Ph.D. Candidate, Electrical and Computer Engineering

University of Utah

Software development and power network simulation