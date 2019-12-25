# 1. INTRODUCTION
## 1.1 Purpose

The files on the computer system are kept in plain form, and third parties who access the disk via physical or network can read this data. A file encryption library will be developed within the scope of the project and will enable encrypt/decrypt operations of encrypted files in a certain format. Since the files are large-scale data, CUDA will be used to make this process faster and encryption will be performed on the GPU.

## 1.2 Scope

With this library people can encrypt their files. Because we use CUDA for GPU’s CPU. And it work faster than pc’s cpu. And this library compatible with C/C++. We will use symmetric encryption. And use AES algorithm for encryption. AES (Advanced Encryption Standard) is a standard for encryption of electronic data. AES, adopted by the US government, is also used internationally encryption (crypto) standard. It replaces DES (Data Encryption Standard). The encryption algorithm defined by AES is a symmetric-key algorithm in which the keys used for both encryption and decryption are related. The encryption and decryption keys for AES are the same.

## **1.3 Glossary**

* CUDA- Compute Unified Device Architecture
* AES- Advanced Encryption Standard(Encryption algorithm)
* ENC-Encryption
* DEC- Decrption
* CPU- Central Processing Unit
* GPU- Graphics Processing Unit

# 2 Overall Description

The SRS document will include performance and interface requirements, operations and functions, software and system features, and interface information for this project.

## 2.1 Product Perspective
This product will be tool and library. Users can use this for encrypt their files and disks. And this system work with CUDA because this system use GPU’s CPU.



## 2.2 Operations

After importing our library into the program, we will open the file with the fopen () function and convert the text into encrypted text with AES encryption. We can do this in 256, 512 or 1024 blocks. We will determine the efficiency of the encryption process in a direct proportion. We're thinking of assigning the blocks to be encrypted as the key of the next block during the encryption process. The encrypted file can be decrypted at any time with the help of these keys.

Our library encrypt a file which you want.When user add this library, the system encrypts the file with CUDA using symmetric encryption using CPU of the GPU. Users have a key for encrypt and decrypt. User select file for encryption. Then with our library system encrypt this file automatically. When user want decrypt this file users need their symmetric key. Otherwise users can not access their file. We use AES algorithm for symmetric encryption.  And then transfer to otherside, then decrypts on the otherside.

## 2.3 System Adaptation Requirements

We decided to use the GPU because we could not get the desired efficiency due to the CPU's lack of cores in this project, where we will make encryption using the library. We will develop our library using the Multiple Instruction Multiple Data (MIMD) structure of the GPU. We will use linux systems as operating system.
This system is a C/C++  library and this library needs to be called from users for encryption. In future works there might be phyton support this library. We adapt our symmetric encryption system to c/c++ language in first.

## 2.4 Product Functions

In this project, we can split the file to be encrypted into 256, 512 or 1024 blocks and perform the encryption process gradually. We will decide the number of blocks to be directly proportional to the efficiency we will receive in encryption operations. During the encryption process, the blocks to be encrypted can be the key of the next block, or we can focus on different scenarios.
With this library, there will be encryption and decryption on file. The other function of this library is in system “a”  it’s encrypted and then in system b it is decrypted. At first system “a" encrypt their file and system “a” has key for encryption. Then in system “b” has a key for decryption. Without this key system “b” can not decrypt this file. These keys can be128,192 or 256-bit long. User try to decrypt file. If user type incorrect this key, system will lock this file for security in our system. This work with symmetric encryption. We use AES algorithm, because nowadays this algorithm is more safe than other algorithms.  In system “a” and system “b” there are keys. This symmetric encryption works compatible with CUDA.


## 2.5 Use Case Diagram
![71168583-215e6900-2268-11ea-9f7e-90a5d13126d7](https://user-images.githubusercontent.com/48567869/71327773-b0e07200-251d-11ea-8fe7-7b54d6428921.png)
![71168629-3dfaa100-2268-11ea-837a-8ff74fa2fd1b](https://user-images.githubusercontent.com/48567869/71327796-0583ed00-251e-11ea-85d0-2ed28b93b4e7.png)

# 3.Specification of Requirements

## 3.1 External Interface Requirements

### 3.1.1 User Interfaces

* fopen(): With this, file opens. But first it needs key for open.

* fwrite(): User can encrypt their files with this.

* fread(): With this, file can be read.

### 3.1.2 Hardware Interfaces

We use CUDA and GPU in our project. We use the SIMD (Single Instruction Multiple Data) structure provided by CUDA and GPU. We also compile and execute on the linux operating system.

### 3.1.3 Software Interfaces

Any software can access to this system which use NVidia GPU. In first we will use it for c/c++. But then we adapt it for other languages. This library can be used in visual studio, DEV-C.

### 3.1.4 Performance Requirements

Since we will run our project over GPU, the number of cores in the GPU will be important for us. The NVIDIA graphics card is critical, as we will also use the CUDA language. In NVIDIA graphics cards, the number of cores increases as the models increase. For these reasons, the NVIDIA graphics card models and the number of cores are important elements for our project.
On encryption side we choose symmetric encryption and AES algorithm. Symmetric encryption is less likely to occur. And AES is algorithm of symmetric encryption. We choose AES algorithm, because this algorithm is one of safest algorithm in the world. But AES algorithm is slower than DES algorithm. Because AES works with higher bits.

## 3.2 Software System Attributes

### 3.2.1 Portability

At the end of the project we will add our own file structure. This file structure will have a structure that has its own header like pdf. This file structure will add mobility to us. In this way, we will provide greatly convenience in running our file.

### 3.2.2 Performance

Since we will use the AES algorithm on the encryption side, it will be more secure. AES algorithm already included in many encryption packages is the first publicly available encryption algorithm approved by the NSA(National Security Agency) to encrypt confidential information. We use CUDA to make the system encrypt faster.

### 3.2.3 Adaptability

Our library will be compile and execute on any linux operating system. If compiled and executed using CUDA, the yield will be higher. The reason for this is the efficiency to be obtained by running through the GPU.
We plan to adapt this library C/C++ in first. But then we can adapt other languages like java, phyton.

### 3.2.4 Safety Requirements

This is encryption library. Most important thing is you must not loose your key and don’t give your key to other people. We will use one of most secure encryption algorithm. There are 2128 different keys in AES 128-bit encryption, and it takes a great deal of time and cost to decrypt it. Suppose that a person uses all the technologies currently available as hardware to decode a 128-bit password, it takes approximately 100 years to crack the password. It means at 256-bit it is very long time. 
In our project user have key for encryption and decryption. User enter key for decryption the file. But then if user enter this key wrongly for 3 times file lock itself. After that users need another key like “Puc code” in phones. If user enter this key too, file will be deleted by system for safety. With this safety system, system will be protected from brute force. A brute force attack is an attempt to crack a password or username or find a hidden web page, or find the key used to encrypt a message, using a trial and error approach and hoping, eventually, to guess correctly.


