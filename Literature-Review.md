## **Table of Contents:**

* [Abstract](#Abstract "Goto Abstract")
* [1) Introduction](#Feature-List "Goto 1) Introductio")
* [Domain Analysis](#Domain-Analysis "Goto Domain Analysis")
* [UI Sketches](#UI-Sketches "Goto UI Sketches")
* [UML Class Diagram](#UML-Class-Diagram "Goto UML Class Diagram")
* [Sequence Diagram](#sequence-diagram "Goto Sequence Diagram")
* [Functions of Class Diagram](#Functions-of-Class-Diagram "Goto Functions of Class Diagram")
* [Key Use Cases](#Key-Use-Cases "Goto Key Use Cases")
* [Architecture](#Architecture "Goto Architecture")

## **Abstract**
The files on the computer system are kept in plain form, and third parties who access the disk via physical or network can read this data. A file encryption library will be developed within the scope of the project and will enable encrypt/decrypt operations of encrypted files in a certain format. Since the files are large-scale data, CUDA will be used to make this process faster and encryption will be performed on the GPU.

## **1) Introduction**
Nowadays, many files are shared on the internet. They must be protected and not in the hands of third parties. Our project aims to protect the data by encrypting large-scale files. Because our files are large, we use Cuda to achieve our goal faster.

[1] CUDA is a parallel computing platform and programming model that makes using a GPU for general purpose computing simple and elegant. The developer still programs in the familiar C, C++, Fortran, or an ever expanding list of supported languages, and incorporates extensions of these languages in the form of a few basic keywords.

To encrypt, symmetric encryption will be applied. Symmetric encryption is the most preferred encryption model today.


## **2) Project Related Sections**
Our work in our project is divided into two important sections. One is Cuda and the other is Encryption.

### 2.1) CUDA
![nvidia cuda](https://user-images.githubusercontent.com/48255690/70159106-6d86a680-16c9-11ea-9a0d-8e87b5f61c06.jpg)


* The main task of the Graphics Processing Unit (GPU) is to display the images generated on the computer. 

* Over time, the idea of utilizing the hardware parallelism of the GPU has arisen due to insufficient wedge in the major computing problems encountered by the Central Processing Unit (CPU). 

* CUDA (Compute Unified Device Architecture) is the parallel computing architecture that NVIDIA introduced in 2006 to take advantage of the hardware computing power of the GPU. 

* It can run on Linux, Windows and Mac Osx platforms. 

* FORTRAN is an API that supports languages such as C / C ++ and Python. Advantages over shared memory include shared memory usage, faster data readings from the GPU, and bit-level operation. 

* GPU differs from CPU in that it has a Single Instruction Multiple Data (SIMD) architecture. 

* While it performs CPU calculations in series, it performs GPU calculations in parallel as it is structurally parallel.

### 2.1.1) CUDA Work Flow

* Applications developed in CUDA architecture do not only work on the GPU. First, it must be copied to the memory on the graphics card via the main memory controlled by the CPU.

* The data in the GPU memory is executed by the CUDA threads and the calculation is completed in parallel and then sent back to the main memory to finish the process.

![cuda flow](https://user-images.githubusercontent.com/48255690/70159238-a6bf1680-16c9-11ea-8eba-0652aa458fe4.jpg)

* The pieces of code running on the CPU are different from the pieces of code running on the GPU.

* “Host” should be considered as CPU and “Device GP should be considered as GPU. Serial codes are executed on the CPU. Parallel pieces of code called “kernel ür are executed on the GPU.

### 2.1.2) CUDA Programming Architecture

* Kernel

  * The part of a code developed in CUDA that will run on the GPU side is called ernel kernel..

  * A kernel copy is created for each element of the GPU, data set. These kernel copies are called “threads..

  * The kernel code is called by the Host and executed on the Device. The kernel code is characterized by “global..

  * Each thread has its own ID in the block. These indices; “ThreadIdx.x”, “threadIdx.y” and “threadIdx.z”.

* Thread

  * Thread is the smallest programming thread in CUDA architecture. In blocks, they can be 1B, 2D or 3D.

  * They run the same piece of code simultaneously.

  * The threads are arranged in blocks and grouped. Threads in different Blocks do not work together.


* Block 

  * Block structure consists of parallel threads. They are unique in the grid. They can be 1B, 2D or 3D within the grid.

  * They are arranged in groups and grouped. Each Block has its own index in the Grid. These indices are “blockIdx.x”, “blockIdx.y” and “blockIdx.z”.

  * They are dimensioned according to the number of rows and columns they contain and are expressed in terms of D blockDim.x ”,“ blockDim.y ”,“ blockDim.z..

* Grid

  * Grid is a structure that blocks come together. Each Kernel call creates a Grid. In other words, a Grid is created for each copy of the code piece that is executed in parallel with the kernel call.

  * These dimensions are expressed as “gridDim.x”, “gridDim.y” and “gridDim.z”. The term D gridDim ile corresponds to the term “blocksPerGrid..





## **2.2) ENCRYPTION**
Encryption is an encryption process to prevent data from being read by people and other computers and to prevent the original content from being accessed.

Each Encrypt operation is performed according to a specific algorithm and the encrypted data can be made readable with a simple solver. Encrypting data appears to be pointless until decrypted and is nonfunctional.

### 2.2.1) SYMMETRIC ENCRYPTION
Symmetric encryption is an encryption scheme in which the same key is used to both encrypt and decrypt messages. This type of information coding method has been used frequently in the past decade to ensure confidential communication between states and armies. Nowadays, symmetric key algorithms are widely applied to improve data security in various computer systems.

Symmetric encryption schemes are based on a single key shared by two or more users. The same key is used to encrypt and decrypt plain text. The encryption process consists of creating a ciphertext by passing a plaintext through an encryption algorithm called cipher.

![sadasdas](https://user-images.githubusercontent.com/48526166/70076391-ba0dab80-160f-11ea-9f84-2c0d4e84cef3.png)


If the encryption scheme is strong enough, the only way for a person to read or access information in the ciphertext is to use the key to decrypt it. The decryption process consists essentially of converting the encrypted text back to plain text.

The security of symmetric cryptosystems is based on how difficult it is to estimate the key corresponding to the system by applying brute force. For example, it takes billions of years to estimate a 128-bit key using ordinary computer hardware. The longer the password key, the harder it is to break it. 256-bit keys are generally considered very secure and theoretically resistant to brute force attacks by quantum computers.
Symmetric encryption has advantages over itself. Encryption and decryption are quick, easy to implement with hardware. Confidentiality of communication between the parties is ensured. The integrity of the data is ensured. The original text cannot be changed unless the encrypted text is decoded.


### 3 CONCLUSION
In the literature review above, we have tried to explain our project by using many articles. Cuda ...
It describes what Encryption is and what it is used for. Details and visuals about symmetric encryption are given.


### 4 REFERENCES
[1] https://www.tutorialspoint.com/cryptography/index.htm

[2] https://www.tutorialspoint.com/internet_technologies/data_encryption.htm

[3] https://intellipaat.com/blog/tutorial/ethical-hacking-cyber-security-tutorial/encryption-techniques/

[4] https://tutorialsoverflow.com/how-to-make-a-file-encryption-and-decryption-tool/

[5] https://gpgtools.tenderapp.com/kb/how-to/introduction-to-cryptography

[6] https://towardsdatascience.com/encrypting-your-data-9eac85364cb

[7] https://www.linux.com/tutorials/how-encrypt-files-within-file-manager/

[8] https://lifehacker.com/a-beginners-guide-to-encryption-what-it-is-and-how-to-1508196946

[9] https://www.goanywhere.com/blog/everything-you-need-to-know-about-pgp-encryption

[10] https://docs.travis-ci.com/user/encrypting-files/



