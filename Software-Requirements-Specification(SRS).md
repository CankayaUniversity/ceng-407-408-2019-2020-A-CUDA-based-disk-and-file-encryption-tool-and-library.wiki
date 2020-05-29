# 1. INTRODUCTION
## 1.1 Purpose

The files on the computer system are kept in plain form, and third parties who access the disk via physical or network can read this data. Within the scope of the project, a file encryption library will be developed and AES algorithm CTR mode will enable encryption / decryption of encrypted files. Since the files are large-scale data, CUDA will be used to make this process faster and encryption will be performed on the GPU.

## 1.2 Scope

With this library people can encrypt their files. Because we use CUDA for GPU’s CPU. And it work faster than pc’s cpu. And this library compatible with C/C++. We will use symmetric encryption. And use AES algorithm for encryption. AES (Advanced Encryption Standard) is a standard for encryption of electronic data. AES, adopted by the US government, is also used internationally encryption (crypto) standard. It replaces DES (Data Encryption Standard). The encryption algorithm defined by AES is a symmetric-key algorithm in which the keys used for both encryption and decryption are related. The encryption and decryption keys for AES are the same. CTR mode runs the AES algorithm with a counter. The key and counter are encrypted then XOR is processed with plaintext.

## **1.3 Glossary**

* CUDA- Compute Unified Device Architecture
* AES- Advanced Encryption Standard(Encryption algorithm)
* ENC-Encryption
* DEC- Decrption
* CPU- Central Processing Unit
* GPU- Graphics Processing Unit
* CTR Mode- Counter mode

# 2 Overall Description

The SRS document will include performance and interface requirements, operations and functions, software and system features, and interface information for this project.

## 2.1 Product Perspective
This product will be tool and library. Users can use this for encrypt/decrypt files. This system work with CUDA because this system use GPU’s CPU.



## 2.2 Operations

The user should select a file using the menu provided to him. The selected file is presented as output. If the file can be read, it can encrypt. If it is unreadable, it can be decrypted. Since we use AES encryption CTR mode, our encryption process is both block and parallel. We check the file sizes. If the file size is large, we use CUDA programming. CUDA provides us with the thread structure faster encryption. We use a thread for each block. If the file is too large, it can be divided into 256-bit sizes. In this way, it can work faster. Each result is printed to an output file.

## 2.3 System Adaptation Requirements

In our project, we will open the file with the help of the menu and convert the text into encrypted text with AES encryption CTR mode. Since we use AES CTR mode, all blocks to be encrypted have a counter number.In this way, files can be both easily encrypted and decrypted.We can do this in 256, 512 or 1024 blocks. We will determine the efficiency of the encryption process in a direct proportion. Our library encrypt a file which you want.When user add this library, the system encrypts the file with CUDA using symmetric encryption using CPU of the GPU.Users have a key for encrypt and decrypt. User select file for encryption. Then with our library system encrypt this file automatically. When user want decrypt this file users need their symmetric key. Otherwise users can not access their file.

## 2.4 Product Functions

In this project, we can split the file to be encrypted into 256, 512 or 1024 blocks and perform the encryption process gradually. We will decide the number of blocks to be directly proportional to the efficiency we will receive in encryption operations. With this library, there will be encryption and decryption on file. The other function of this library is in system “a” it’s encrypted and then in system b it is decrypted. At first system “a" encrypt their file and system “a” has key for encryption. Then in system “b” has a key for decryption. Without this key system “b” can not decrypt this file. These keys can be128,192 or 256-bit long. User try to decrypt file.If the key is wrong, the file will be corrupted and it will be more difficult for 3rd parties to solve the file.This work with symmetric encryption. We use AES algorithm, because nowadays this algorithm is more safe than other algorithms.We will also use the AES CTR mode because we are trying to create a parallel structure.This symmetric encryption works compatible with CUDA.


## 2.5 Use Case Diagram
![71168583-215e6900-2268-11ea-9f7e-90a5d13126d7](https://user-images.githubusercontent.com/48567869/71327773-b0e07200-251d-11ea-8fe7-7b54d6428921.png)
![71168629-3dfaa100-2268-11ea-837a-8ff74fa2fd1b](https://user-images.githubusercontent.com/48567869/71327796-0583ed00-251e-11ea-85d0-2ed28b93b4e7.png)

# 3.Specification of Requirements

## 3.1 External Interface Requirements

### 3.1.1 Software Interfaces

Anyone using the Linux operating system and NVidia GPU can use this project. Our project is written in C and CUDA programming language.

### 3.1.2 Performance Requirements

Since we will run our project over GPU, the number of cores in the GPU will be important for us. The NVIDIA graphics card is critical, as we will also use the CUDA language. In NVIDIA graphics cards, the number of cores increases as the models increase. For these reasons, the NVIDIA graphics card models and the number of cores are important elements for our project. We plan to use NVIDIA GEFORCE GTX 1050 TI and higher models.
On the encryption side, we choose symmetric encryption and the CTR mode of the AES algorithm. We choose the AES algorithm because it is one of the safest algorithms in the world and allows us to build a parallel structure.


## 3.2 Software System Attributes

### 3.2.1 Portability

At the end of the project we will add our own file structure. This file structure will have a structure that has its own header like pdf. This file structure will add mobility to us. In this way, we will provide greatly convenience in running our file.

### 3.2.2 Performance

Since we will use the AES algorithm on the encryption side, it will be more secure. AES algorithm already included in many encryption packages is the first publicly available encryption algorithm approved by the NSA(National Security Agency) to encrypt confidential information.  For a parallel structure, we will use the AES CTR mode. We use CUDA to make the system encrypt faster.

### 3.2.3 Adaptability

Our library will be compiled and executed on any linux operating system. Since the algorithm we will use for encryption will be specific to CUDA, we will need a GPU with CUDA support. If the GPU is not supported by CUDA, the algorithm will be executed through the CPU and the desired efficiency will not be achieved. We also plan to create this algorithm and library using C programming languages.

### 3.2.4 Safety Requirements

This is encryption library. Most important thing is you must not loose your key and don’t give your key to other people. We will use one of most secure encryption algorithm. There are 2128 different keys in AES 128-bit encryption, and it takes a great deal of time and cost to decrypt it. Suppose that a person uses all the technologies currently available as hardware to decode a 128-bit password, it takes approximately 100 years to crack the password. It means at 256-bit it is very long time. In our project, the key will be held with a separate file. If this file does not exist, the user cannot encrypt or decrypt the files. If decryption is applied with an incorrect key to read the file, the file structure may be corrupted completely. Care should be taken in this regard.For this reason, our system is protected against brute force attacks.[[1]](https://www.kaspersky.com/resource-center/definitions/brute-force-attack)

# 4 References

[1] https://www.kaspersky.com/resource-center/definitions/brute-force-attack

