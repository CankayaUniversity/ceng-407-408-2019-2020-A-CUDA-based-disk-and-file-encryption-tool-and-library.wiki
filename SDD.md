## **1. Introduction**
Nowadays, many files are shared on the internet. They must be protected and not in the hands of third parties. Our project aims to protect the data by encrypting large-scale files. Because our files are large, we use Cuda to achieve our goal faster.

CUDA is a parallel computing platform and programming model that makes using a GPU for general purpose computing simple and elegant. The developer still programs in the familiar C, C++, Fortran, or an ever expanding list of supported languages, and incorporates extensions of these languages in the form of a few basic keywords.

To encrypt, symmetric encryption will be applied. Symmetric encryption is the most preferred encryption model today.


### **1.1 Purpose**

* Information and communication technologies are evolving and businesses are restructuring on the basis of new technology and they are trying to achieve more successful activities, services and products. There are also a number of problems associated with the fact that information is important to companies. These are the concerns about data security. A number of measures need to be taken to ensure that these concerns are eliminated. 

* Your data can be seized at the border, taken from you in the street, or burgled from your house and copied in seconds. Unfortunately, locking your device with passwords, PINs, or gestures may not protect your data if the device itself is seized. It’s relatively easy to bypass such locks because your data is stored in an easily-readable form within the device. An adversary would just need to access the storage directly in order to copy or examine your data without your password.

* If you use encryption, your adversary needs both your device and your password to unscramble the encrypted data. Therefore, it's safest to encrypt all of your data, not just a few folders. Most smartphones and computers offer complete, full-disk encryption as an option.

* Bununla birlikte, dosyaları gerçek zamanlı enc/dec hesaplama işlem maliyetlerinin GPU ile azaltılması 

### **1.2 Scope**
Proje katmanları ve her katmanda kullanılan teknolojiler, neden kullanıldığı
### **1.3 Glossary**
CUDA- Compute Unified Device Architecture
AES- Advanced Encryption Standard(Encryption algorithm)

### **1.4 Overview of Document**
Dokuman hiyerarşisi verilecek




## 2. ARCHITECTURE DESIGN
### **2.1 Design Approach**
Tasarım altyapısı, katmanlar, konuştuğumuz n blok işlemi yapan cache yapısı, varsa diğer optimizasyon yaklaşımları 


#### **2.1.1 Enc/Dec engine layer design - Diagram**
Encrypted cache is a mechanism for storing sensitive data on the client-side.
Encrypted cache is implemented by using HTML5 web storage technology, which allows data to be saved locally and retrieved on subsequent application use or restart.
The data is encrypted by a combination of a user-provided key and a server-retrieved randomly generated token, which makes it more secure.
Data is stored in key-value pairs.
Encrypted cache is like a security deposit box: it remains open until you close it, so it is important to remember to close the cache when you are finished working with it.


#### **2.1.2  Cuda layer design - Diagram**
Cuda tarafındaki şifreleme ve diagramları

#### **2.1.3  Şifreleme katmanı - Diagram**

* AES is an iterative rather than Feistel cipher. It is based on ‘substitution–permutation network’. It comprises of a series of linked operations, some of which involve replacing inputs by specific outputs (substitutions) and others involve shuffling bits around (permutations).

* Interestingly, AES performs all its computations on bytes rather than bits. Hence, AES treats the 128 bits of a plaintext block as 16 bytes. These 16 bytes are arranged in four columns and four rows for processing as a matrix −

* Unlike DES, the number of rounds in AES is variable and depends on the length of the key. AES uses 10 rounds for 128-bit keys, 12 rounds for 192-bit keys and 14 rounds for 256-bit keys. Each of these rounds uses a different 128-bit round key, which is calculated from the original AES key.

image gelcek

### **2.2 Architecture Design** 
Sistemin bir bütün olarak anlatılması

### **2.3 Activity Diagram** 
Kütüphane tarafında, bir programın kütüphaneyi initialize etmesi, cache tarafı oluşan durumlar vs activity diagram olarak detaylandırılacak

## 3. USE CASE REALIZATIONS
Örnek dokumandakine benzer bir diagram çizelim

### **3.1 Brief Description of Figure**
Figure brief description

## 4. REFERENCES


