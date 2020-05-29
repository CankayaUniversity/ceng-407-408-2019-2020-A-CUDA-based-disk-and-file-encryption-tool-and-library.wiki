
## **Abstract**
The files on the computer system are kept in plain form, and third parties who access the disk via physical or network can read this data. A file encryption library will be developed within the scope of the project and will enable encrypt/decrypt operations of encrypted files in a certain format. Since the files are large-scale data, CUDA will be used to make this process faster and encryption will be performed on the GPU.

## **1) Introduction**
Nowadays, many files are shared on the internet. They must be protected and not in the hands of third parties. Our project aims to protect the data by encrypting large-scale files. Because our files are large, we use Cuda to achieve our goal faster.

CUDA is a parallel computing platform and a programming model that makes GPU usage for general purpose computing simple and neat. The developers still work on C, C++, Fortran, and expand the list of supported languages. Moreover, they incorporate extensions of these languages in the form of a few basic keywords.

To encrypt, symmetric encryption will be applied. Symmetric encryption is the most preferred encryption model today. Because symmetric encryption is hard to break it. But for users it is easy to use. We use AES algorithm. AES algorithm is one of most using algorithm of symmetric encryption. Because it is more safe than other algorithms.

## **2) Project Related Sections**
Our work in our project is divided into two important sections. One is Cuda and the other is Encryption.

### 2.1) CUDA
![nvidia cuda](https://user-images.githubusercontent.com/48255690/70159106-6d86a680-16c9-11ea-9a0d-8e87b5f61c06.jpg)


* The main task of the Graphics Processing Unit (GPU) is to display the images generated on the computer. 

* Due to the insufficient CPU computing problems, the parallel structure of the GPU has begun to be utilized.

* CUDA is a parallel computing architecture introduced by NVIDIA in 2006 to take advantage of the computing power of the GPU.

* It can run on Linux, Windows and Mac Osx platforms. 

* CUDA can support programming languages such as C, C ++, Python.

* The CUDA interface allows faster data readings than the GPU compared to the CPU.

* GPU differs from CPU in that it has a Single Instruction Multiple Data (SIMD) architecture. 

* CPU calculations are performed in series. GPU calculations are performed in parallel.

### 2.1.1) CUDA Work Flow

* Applications developed in CUDA architecture do not only work on the GPU. First, it must be copied to the memory on the graphics card via the main memory controlled by the CPU.

* The data in the GPU memory is executed by the CUDA threads and the calculation is completed in parallel. Then sent back to the main memory to finish the process.

![cuda flow](https://user-images.githubusercontent.com/48255690/70159238-a6bf1680-16c9-11ea-8eba-0652aa458fe4.jpg)

* The pieces of code running on the CPU are different from the pieces of code running on the GPU.

* The "Host" can be considered a CPU. The "Device" can be considered a GPU. Serial codes are executed on the CPU. Parallel pieces of code called "kernel" are executed on the GPU.

### 2.1.2) CUDA Programming Architecture

* Kernel 

  * The part of a code developed in CUDA that will run on the GPU side is called "kernel".

  * GPU creates a kernel copy for each element of the dataset and is called a "thread".

  * The kernel code is invoked by the Host and executed on the Device. Kernel code is considered "global".

* Thread

  * Thread is the smallest thing in CUDA architecture. In blocks, they can be 1D, 2D or 3D.

  * They run the same piece of code simultaneously.

  * The threads are arranged in blocks and grouped. Threads in different Blocks do not work together.

  * Each thread has its own ID in the block. These indices; "threadIdx.x", "threadIdx.y" and "threadIdx.z".


* Block 

  * "Block" structure consists of parallel threads. They are unique in the "grid". They can be 1D, 2D or 3D within the grid.

  * The blocks are arranged in grid and grouped.. Each Block has its own index in the Grid. These indices are "blockIdx.x", "blockIdx.y" and "blockIdx.z".

  * They are dimensioned according to the number of rows and columns, such as "blockDim.x", "blockDim.y", "blockDim.z". 

* Grid

  * Grid is a structure that "blocks" come together. Each "kernel" call creates a "grid".
 
  * Grid dimensions can be expressed as "gridDim.x", "gridDim.y" and "gridDim.z.". [1]

![CUDA-Architecture](https://user-images.githubusercontent.com/48255690/70164172-c5291000-16d1-11ea-8560-fa40ba106296.png)





## **2.2) Encryption**
Encryption is a process to prevent data from being read by people and other computers and to prevent the original content from being accessed.

Each Encrypt operation is performed according to a specific algorithm and the encrypted data can be made readable with a simple solver. Encrypting data appears to be pointless until decrypted and it is nonfunctional.

### 2.2.1) Symmetric Encryption
Symmetric encryption is an encryption process in which the same key is used to both encrypt and decrypt data. This type of information coding method has been used frequently in the past decade to ensure confidential communication between states and armies. Nowadays, symmetric encryption algorithms are widely applied to improve data security in various computer systems.
Symmetric encryption process are based on only one key shared by two or more users. The same key is used to encrypt and decrypt for plain text. The encryption process consists of creating a ciphertext by passing a plaintext through an encryption algorithm called cipher.
[[2]](https://www.binance.vision/security/what-is-symmetric-key-cryptography)
![sadasdas](https://user-images.githubusercontent.com/48526166/70076391-ba0dab80-160f-11ea-9f84-2c0d4e84cef3.png)


If the encryption process is strong enough, there is only one way for people to access and read information in the ciphertext. Using the key to decrypt it. The decryption process consists essentially of converting the encrypted text back to plain text.
The security of symmetric encryption is based on how difficult it is to estimate the key corresponding to the system by applying brute force. For example, it takes billions of years to estimate a 128-bit key using ordinary computer hardware. The longer the password key, the harder it is to break it. 256-bit keys are generally considered very secure and theoretically resistant to brute force attacks by quantum computers. Symmetric encryption has advantages over itself. Encryption and decryption are quick, easy to implement with hardware. Confidentiality of communication between the parties is ensured. The integrity of the data is ensured. The original text cannot be changed unless the encrypted text is decoded[[3]](https://www.garykessler.net/library/crypto.html)

#### **2.2.2 AES Encryption**

* AES is a symmetric encryption algorithm, that is, the same key is used for both encryption and decryption. The input and output matrices for AES must always be 128 bits, but the key length can be 128, 192 or 256 bits.

* The matrix consists of 4 rows, 4 columns, 16 divisions. Each partition occupies 8 bits of space, as there are 16 partitions corresponding to a total of 128 bits of data. Necessary actions are taken on them by thinking as messages and key status matrices to be encrypted.

* The AES algorithm can be considered as repetition of steps such as Add round Key, Substitute bytes, Shift rows, and Mix columns. The encrypted message is reached after 10 rounds for 128 bit AES encryption, 12 for 192 bit and 14 rounds for 256.[[4]](https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm)

![AES-Algorithm-encryption-MixColumns-Transformation-The-MixColumns-transformation-is](https://user-images.githubusercontent.com/48526166/71136729-c2bccf00-2216-11ea-8de1-868c05a6dc1c.png)


#### **2.2.3 CTR Mode**
The counter has the same size as the used block. The XOR operation with the block of plain text is performed on the output block from the encryptor. All encryption blocks use the same encryption key. As this mode, It will not be affected by the broken block. CTR will use the counter to be encrypted every time instead of the IV. So if you could get counter directly, you can encrypt/decrypt data in parallel. [[5]](https://www.highgo.ca/2019/08/08/the-difference-in-five-modes-in-the-aes-encryption-algorithm/)

![aesctr2](https://user-images.githubusercontent.com/48526166/83220040-9e2c3200-a17a-11ea-8180-47b487e26587.png)

## **3) Conclusion**
In the literature review above, we have tried to explain our project by using many articles. We have seen the definition of Cuda, which GPUs it works, what kind of workflow it has, and what its architecture consists of.
It describes what Encryption is and what it is used for. Details and visuals about symmetric encryption are given.


## **4) References**
[1] https://nezihesozen.github.io/mydoc/cuda2

[2] https://www.binance.vision/security/what-is-symmetric-key-cryptography

[3] https://www.garykessler.net/library/crypto.html

[4] (https://www.tutorialspoint.com/cryptography/advanced_encryption_standard.htm)

[5] (https://www.highgo.ca/2019/08/08/the-difference-in-five-modes-in-the-aes-encryption-algorithm/)

