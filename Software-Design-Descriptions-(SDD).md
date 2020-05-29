## Table of Contents
* ### [1.INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#1-introduction)
* [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#11-purpose)
* [1.2 Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#12-scope)
* [1.3 Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#13-purpose)
* [1.4 Overview of Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#14-Overview-of-Document)
* ### [2.ARCHITECTURE DESIGN](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#2-ARCHITECTURE-DESIGN)
* [2.1 Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#21-design-approach)
* [2.1.1 Encryption/Decryption Engine Layer Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#211-Encryption-/-Decryption-Engine-Layer-Design)
* [2.1.2 Encryption Layer - AES Encryption](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#212-Encryption-Layer)

* [2.1.3 AES Encryption - CTR Mode](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#213-CTR-Mode)

* [2.2 Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#22-Architecture-Design)

* [2.3 Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#23-Activity-Diagram)
* ### [3.USE CASE REALIZATIONS](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#3-USE-CASE-REALIZATIONS)
* ### [4.REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-CUDA-based-disk-and-file-encryption-tool-and-library/wiki/Software-Design-Descriptions-(SDD)/#4-references)


## **1.INTRODUCTION**
Nowadays, many files are shared on the internet. They must be protected and not in the hands of third parties. Our project aims to protect the data by encrypting large-scale files. Because our files are large, we use Cuda to achieve our goal faster.

CUDA is a parallel computing platform and programming model that makes using a GPU for general purpose computing simple and elegant. The developer still programs in the familiar C, C++, Fortran, or an ever expanding list of supported languages, and incorporates extensions of these languages in the form of a few basic keywords.

Symmetric encryption will be applied to encrypt. Symmetric encryption is the most preferred encryption model today. As an algorithm, we will use the CTR mode of the AES algorithm. The main reason we use CTR mode is that it enables encryption to be parallel in this mode.

### **1.1 Purpose**

* Information and communication technologies are evolving and businesses are restructuring on the basis of new technology and they are trying to achieve more successful activities, services and products. There are also a number of problems associated with the fact that information is important to companies. These are the concerns about data security. A number of measures need to be taken to ensure that these concerns are eliminated. [[1]](https://www.oksbdc.org/why-is-technology-important-in-business/)

* Your data can be accessed at the border, taken from you in the street or from your house and copied in seconds. Unfortunately, locking your device with passwords can not protect your data if the device itself is seized. Other people would just need to access the storage directly in order to copy your data without your password[[2]](https://mainstreetpractitioner.org/tech-topics/keeping-your-data-safe/)

* If you use encryption for your data, other people need both your device and your password to unscramble the encrypted data. This way, it's safest to encrypt all of your data, not just a few data. For this, smartphones and computers provide complete full-disk encryption.

* While encrypt and decrypt operations are performed on small files, CPU power may be insufficient for larger files, while processing power may be insufficient in terms of speed. Therefore, the GPU can be used to speed up this processing time.

* CUDA technology allows parallel programming because the CPU is suitable for parallel programming due to its architecture. This parallelism allows us to perform many operations at the same time and gives us great speeds when encrypt and decrypt large files. 

### **1.2 Scope**
With this library people can encrypt their files. Because we use CUDA for GPU’s CPU. And it work faster than pc’s cpu. And this library compatible with C. We will use symmetric encryption. And use AES algorithm for encryption. AES (Advanced Encryption Standard) is a standard for encryption of electronic data. AES, adopted by the US government, is also used internationally encryption (crypto) standard. It replaces DES (Data Encryption Standard). The encryption algorithm defined by AES is a symmetric-key algorithm in which the keys used for both encryption and decryption are related. The encryption and decryption keys for AES are the same. CTR mode runs the AES algorithm with a counter. The key and counter are encrypted then XOR is processed with plaintext.
### **1.3 Glossary**

* CUDA- Compute Unified Device Architecture
* AES- Advanced Encryption Standard(Encryption algorithm)
* ENC-Encryption
* DEC- Decryption
* CPU- Central Processing Unit
* GPU- Graphics Processing Unit
* CTR mode – Counter mode

### **1.4 Overview of Document**
More detailed information of the rest of the content is clarified in the below sections. Section 2.1. is the "Design Approach" which contains information about the development methodology of the project. 

Section 2.2 contains information about which technologies and which encryption algorithms our project will have and how to use them.

Section 2.3 contains the activity diagram of the project that represents the workflows of activities and actions.


## 2. ARCHITECTURE DESIGN
### **2.1 Design Approach**

The aim of the project is to encrypt files fast and low cost. For this reason, our project we designed works as follows. The user should select a file using the menu provided to him. The selected file is presented as output. If the file can be readable, it can encrypted. If it is unreadable, it can be decrypted. Since we use AES encryption CTR mode, our encryption process is both block and parallel. We check the file sizes. If the file size is large, we use CUDA programming. If the file size is small, we use C programming. GPU performs better on large files. The CPU performs better on smaller files. CUDA allows us to access the GPU. C programming runs on the CPU. CUDA provides us with the thread structure faster encryption. We use a thread for each block. If the file is too large, it can be divided into 256-bit sizes. In this way, it can work faster. Each result is printed to an output file.




#### **2.1.1 Encryption/Decryption Engine Layer Design**
![yeniREQUEST](https://user-images.githubusercontent.com/48526166/83219553-50fb9080-a179-11ea-8b2d-c09baab22469.png)


#### **2.1.2  Encryption Layer - AES Encryption**

* AES is a symmetric encryption algorithm, that is, the same key is used for both encryption and decryption. The input and output matrices for AES must always be 128 bits, but the key length can be 128, 192 or 256 bits.

* The matrix consists of 4 rows, 4 columns, 16 divisions. Each partition occupies 8 bits of space, as there are 16 partitions corresponding to a total of 128 bits of data. Necessary actions are taken on them by thinking as messages and key status matrices to be encrypted.

* The AES algorithm can be considered as repetition of steps such as Add round Key, Substitute bytes, Shift rows, and Mix columns. The encrypted message is reached after 10 rounds for 128 bit AES encryption, 12 for 192 bit and 14 rounds for 256.[[3]](https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm)

![AES-Algorithm-encryption-MixColumns-Transformation-The-MixColumns-transformation-is](https://user-images.githubusercontent.com/48526166/71136729-c2bccf00-2216-11ea-8de1-868c05a6dc1c.png)


#### **2.1.3 AES Encryption - CTR Mode**
The counter has the same size as the used block. The XOR operation with the block of plain text is performed on the output block from the encryptor. All encryption blocks use the same encryption key. As this mode, It will not be affected by the broken block. CTR will use the counter to be encrypted every time instead of the IV. So if you could get counter directly, you can encrypt/decrypt data in parallel. [[4]](https://www.highgo.ca/2019/08/08/the-difference-in-five-modes-in-the-aes-encryption-algorithm/)
![aesctr2](https://user-images.githubusercontent.com/48526166/83220040-9e2c3200-a17a-11ea-8180-47b487e26587.png)


### **2.2 Architecture Design** 

The working purpose of the system is file encryption. In doing so, we plan to encrypt 128, 256, 512, 1024 or 2048 bit files using the AES encryption algorithm CTR mode, which is known as the most used symmetric and block encryption. By using CUDA, which is available as an add-on on the C programming language provided by NVIDIA for GPU / CPU, we increase the speed and decrease the cost of file encryption. If the files are small, we will use the CPU. If the files are large, we will use the GPU.
With the created menu, the file selected by the user can be encrypted using AES encryption CTR mode. If the selected file is encrypted, the file is also decrypted and made readable.


### **2.3 Activity Diagram** 
![activity](https://user-images.githubusercontent.com/48526166/83219881-31189c80-a17a-11ea-8fa7-573b13e320cf.png)
## 3. USE CASE REALIZATIONS
![UsecaseDiagram408](https://user-images.githubusercontent.com/48526166/83219898-3e358b80-a17a-11ea-849b-cf4d72c2df08.png)



## 4. REFERENCES
[[1]](https://www.oksbdc.org/why-is-technology-important-in-business/) https://www.oksbdc.org/why-is-technology-important-in-business/

[[2]](https://mainstreetpractitioner.org/tech-topics/keeping-your-data-safe/) https://mainstreetpractitioner.org/tech-topics/keeping-your-data-safe/

[[3]](https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm) https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm

[[4]](https://www.highgo.ca/2019/08/08/the-difference-in-five-modes-in-the-aes-encryption-algorithm/)
https://www.highgo.ca/2019/08/08/the-difference-in-five-modes-in-the-aes-encryption-algorithm/