## Table of Contents
* ### [1.INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#1-introduction)
* [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#11-purpose)
* [1.2 Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#12-scope)
* [1.3 Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#13-purpose)
* [1.4 Overview of Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#14-Overview-of-Document)
* ### [2.ARCHITECTURE DESIGN](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#2-ARCHITECTURE-DESIGN)
* [2.1 Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#21-design-approach)
* [2.1.1 Encryption/Decryption Engine Layer Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#211-Encryption-/-Decryption-Engine-Layer-Design)
* [2.1.2 Encryption Layer](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#212-Encryption-Layer)

* [2.2 Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#22-Architecture-Design)

* [2.3 Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#23-Activity-Diagram)
* ### [3.USE CASE REALIZATIONS](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#3-USE-CASE-REALIZATIONS)
* ### [4.REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#4-references)


## **1.INTRODUCTION**
Nowadays, many files are shared on the internet. They must be protected and not in the hands of third parties. Our project aims to protect the data by encrypting large-scale files. Because our files are large, we use Cuda to achieve our goal faster.

CUDA is a parallel computing platform and programming model that makes using a GPU for general purpose computing simple and elegant. The developer still programs in the familiar C, C++, Fortran, or an ever expanding list of supported languages, and incorporates extensions of these languages in the form of a few basic keywords.

To encrypt, symmetric encryption will be applied. Symmetric encryption is the most preferred encryption model today.


### **1.1 Purpose**

* Information and communication technologies are evolving and businesses are restructuring on the basis of new technology and they are trying to achieve more successful activities, services and products. There are also a number of problems associated with the fact that information is important to companies. These are the concerns about data security. A number of measures need to be taken to ensure that these concerns are eliminated. [[1]](https://www.oksbdc.org/why-is-technology-important-in-business/)

* Your data can be seized at the border, taken from you in the street, or burgled from your house and copied in seconds. Unfortunately, locking your device with passwords, PINs, or gestures may not protect your data if the device itself is seized. It’s relatively easy to bypass such locks because your data is stored in an easily-readable form within the device. An adversary would just need to access the storage directly in order to copy or examine your data without your password.[[2]](https://mainstreetpractitioner.org/tech-topics/keeping-your-data-safe/)

* If you use encryption, your adversary needs both your device and your password to unscramble the encrypted data. Therefore, it's safest to encrypt all of your data, not just a few folders. Most smartphones and computers offer complete, full-disk encryption as an option.

* While encrypt and decrypt operations are performed on small files, CPU power may be insufficient for larger files, while processing power may be insufficient in terms of speed. Therefore, the GPU can be used to speed up this processing time.

* CUDA technology allows parallel programming because the CPU is suitable for parallel programming due to its architecture. This parallelism allows us to perform many operations at the same time and gives us great speeds when encrypt and decrypt large files. 

### **1.2 Scope**
With this library people can encrypt their files. Because we use CUDA for GPU’s CPU. And it work faster than pc’s cpu. And this library compatible with C/C++. We will use symmetric encryption. And use AES algorithm for encryption. AES (Advanced Encryption Standard) is a standard for encryption of electronic data. AES, adopted by the US government, is also used internationally encryption (crypto) standard. It replaces DES (Data Encryption Standard). The encryption algorithm defined by AES is a symmetric-key algorithm in which the keys used for both encryption and decryption are related. The encryption and decryption keys for AES are the same.
### **1.3 Glossary**

* CUDA- Compute Unified Device Architecture
* AES- Advanced Encryption Standard(Encryption algorithm)
* ENC-Encryption
* DEC- Decrption
* CPU- Central Processing Unit
* GPU- Graphics Processing Unit


### **1.4 Overview of Document**
More detailed information of the rest of the content is clarified in the below sections. Section 2.1. is the "Design Approach" which contains information about the development methodology of the project. 

Section 2.2 contains information about which technologies and which encryption algorithms our project will have and how to use them.

Section 2.3 contains the activity diagram of the project that represents the workflows of activities and actions.


## 2. ARCHITECTURE DESIGN
### **2.1 Design Approach**
This figure allows us to illustrate the overall life cycle of the system.

Cache is the memory page, area of the operating system.
Normally all data is encrypted in the file, we decrypt it and put it in the cache.
Every request to the system comes to the cache layer first.
Read requests from the cache layer must first look at the cache. 
If the requested read request is found in the cache, the request is answered through the request.
If it cannot be found, the blocks containing the beginning and end of it are retrieved from decrypt.
For example, we will read the byte array in block 2. At the beginning and end of block 2, if 4 blocks are grouped, we send them to the GPU, and then decrypt and cache them.
We need to balance the cache while doing these operations, so we need to inflate the cache. Because at the end of all these files will not be in the cache.
The search is constantly cycling through the cachet, so read operations proceed from top to bottom in a linear manner.

Persist's task is to send a request for writing, look at the cache layer, encrypt the 4-block blocks, open a temporary temp file, and make changes to the temp file.
The read will be provided from the main file as the user makes the changes.
When the last operations are finished, it will take what the user reads and encrypt the temp file and write the blocks asynchronously at run time.
Thus, the user will be able to encrypt all of the related things again because of a page he has changed, but they will continue asynchronously while the user is running.


#### **2.1.1 Encryption/Decryption Engine Layer Design**
![enc-decdiagram](https://user-images.githubusercontent.com/48526166/71136461-fe0ace00-2215-11ea-952d-873115f74ca2.png)


#### **2.1.2  Encryption Layer**

* AES is an iterative rather than Feistel cipher. It is based on ‘substitution–permutation network’. It comprises of a series of linked operations, some of which involve replacing inputs by specific outputs (substitutions) and others involve shuffling bits around (permutations).

* Interestingly, AES performs all its computations on bytes rather than bits. Hence, AES treats the 128 bits of a plaintext block as 16 bytes. These 16 bytes are arranged in four columns and four rows for processing as a matrix −

* Unlike DES, the number of rounds in AES is variable and depends on the length of the key. AES uses 10 rounds for 128-bit keys, 12 rounds for 192-bit keys and 14 rounds for 256-bit keys. Each of these rounds uses a different 128-bit round key, which is calculated from the original AES key.[[2]](https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm)

![AES-Algorithm-encryption-MixColumns-Transformation-The-MixColumns-transformation-is](https://user-images.githubusercontent.com/48526166/71136729-c2bccf00-2216-11ea-8de1-868c05a6dc1c.png)

### **2.2 Architecture Design** 

The purpose of the system is file encryption. In doing so, we plan to encrypt files of 512, 1024, or 2048 bits using the AES encryption algorithm, which is known to be the most commonly used symmetric and block encryption. Using CUDA as an add-on for NVIDIA's C programming language for GPU / CPU, we increase the speed of file encryption and reduce the cost. If the files are small in size, we benefit from the CPU and the GPU if they are large. Using fopen (), files are initialized first. Files are saved to cache after they are encrypted.
To read files, read block takes blocks from the cache. The files here are encrypted so we can perform decryption and access them. To write files, the write block takes blocks from the cache. The Decryption process is applied, and then the persist block updates the file.

### **2.3 Activity Diagram** 
![activitydiagramsas](https://user-images.githubusercontent.com/48526166/71136566-4fb35880-2216-11ea-88e1-9652b8a73ec8.png)
## 3. USE CASE REALIZATIONS
![USEcasedgrmread](https://user-images.githubusercontent.com/48526166/71168583-215e6900-2268-11ea-9f7e-90a5d13126d7.png)

![USecasedgrmwrt](https://user-images.githubusercontent.com/48526166/71168629-3dfaa100-2268-11ea-837a-8ff74fa2fd1b.png)

## 4. REFERENCES
[[1]](https://www.oksbdc.org/why-is-technology-important-in-business/) https://www.oksbdc.org/why-is-technology-important-in-business/

[[2]](https://mainstreetpractitioner.org/tech-topics/keeping-your-data-safe/) https://mainstreetpractitioner.org/tech-topics/keeping-your-data-safe/

[[3]](https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm) https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm
