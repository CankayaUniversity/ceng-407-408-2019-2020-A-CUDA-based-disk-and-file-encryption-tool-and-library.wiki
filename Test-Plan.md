## **1) INTRODUCTION**

### 1.1) Version Control
![version](https://user-images.githubusercontent.com/48255690/83535735-fe183500-a4fa-11ea-93db-c974f7faa6b8.jpg)
### 1.2) Overview
In our project, we conducted a time-performance test with various file sizes. By applying encryption to these files, we tested their performance on CPU and GPU. We have determined which hardware is more effective in which file size.
### 1.3) Scope
This document includes the test plan of the use cases, test design specifications and the test cases correspond to test plan.
### 1.4) Terminology
![termi](https://user-images.githubusercontent.com/48255690/83535879-328bf100-a4fb-11ea-8110-8750b0086ac6.JPG)

## **2) FEATURES TO BE TESTED**
This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

### 2.1) AES-CTR Mode Encryption with CPU (CTR_CPU)
In the first step of the test part of our project, we performed the encryption of files of different sizes on the CPU using Counter Mode (CTR) together with the AES-256 algorithm, which is one of the encryption methods.

### 2.2) AES-CTR Mode Encryption with GPU (CTR_GPU)
In the second step of the test part of our project, we performed the encryption of files of different sizes on the GPU using Counter Mode (CTR) together with the AES-256 algorithm, which is one of the encryption methods.

## **3) REFERENCES**
- SRS, 27 December 2019
- SDD, 16 February 2020

## **4) TEST DESIGN SPECIFICATIONS**
### 4.1) AES – CTR Mode Encryption with CPU (CTR_CPU)
#### 4.1.1.2) ASDASD