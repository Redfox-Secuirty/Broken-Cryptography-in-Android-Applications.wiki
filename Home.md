In this blog we are going to discuss Broken Cryptography in Android Applications. When application developers wish to use encryption in their apps, they have to be aware of broken cryptography attacks. This blog discusses how vulnerabilities caused by faulty encryption might be introduced into Android apps. We’ll also look at some of the ways an attacker might take advantage of these flaws.

We will be discussing these vulnerabilities.

> * [Hashing Algorithms with Flaws](https://redfoxsec.com/blog/broken-cryptography-android-applications/#hashing-algorithms-with-flaws)

> * [Implementation of Weak Encryption](https://redfoxsec.com/blog/broken-cryptography-android-applications/#implementation-of-weak-encryption)

> * [Usage of Weak Initialization Vectors](https://redfoxsec.com/blog/broken-cryptography-android-applications/#usage-of-weak-initialization-vectors)

## **Hashing Algorithms with Flaws**

Hash functions convert arbitrary input into fixed-length values in a predictable manner. It’s simple to compute the hash from the input, but determining the actual input from the hash is extremely difficult (if not impossible). Hash functions are used to verify integrity, but they do not ensure authenticity. For demonstration purposes, we are using a vulnerable application [PIVAA ](https://github.com/HTBridge/pivaa)application and for viewing the source code we are going to use [Jadx](https://github.com/skylot/jadx) tool.

The MD5 hashing method is included in the PIVAA application, which allows users to hash any string they enter.

**Vulnerability:** MD5 hashing shouldn’t be used for important data like passwords
This feature isn’t necessarily a vulnerability because of how it’s done in the PIVAA app, but it’s crucial to remember that weak hashing algorithms like MD5 and SHA-1 are vulnerable. The following problems plague MD5:

> * MD5 hashes can be cracked much faster as compared to other more recent hashing algorithms. An attacker should be slowed down by password hashing techniques.

> * When two text inputs create the same hash, MD5 hashes are sensitive to collisions.

We can see how the hashing functionality is implemented by statically examining the application’s code.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/8e95983d-0423-42cb-b899-2c17875ebe41)

`PIVAA Code`

The following is a breakdown of the hash function:

> * The hash function accepts two string values: one for the hashing method and another for the text to be hashed.

> * To handle any exceptions, a “try catch” statement is defined.

> * The “MessageDigest” class is used to implement a message digest algorithm’s functionality (i.e., MD5).

> * The data (text) given is processed using the “update()” function.

> * To convert an object to a string, use the “String.format(format, object)” function. The hexadecimal number “percent 032x” implies pad with 0 to a length of 32 characters. The object is the method’s second parameter.

> * To finish the hash computation, the “digest.digest()” function is used.

Let’s build an MD5 hash of a string input using the PIVAA application to highlight the MD5 hashing algorithm weakness:

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/fcb4fc51-b5af-483a-9a6b-56a360c6d3da)

We can carry out a dictionary attack on the hash a try to convert back to plan text by using [crackstation](https://crackstation.net/).

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/bb06b90e-3f9a-4b20-92bd-fe60cca5565d)

`crackstation.net`

The MD5 hash took 3 seconds to crack – “Test me.” There are various approaches, but this one demonstrates how simple it is to crack MD5 hashes that have not been salted.

### **Mitigation**

> * When trustworthy hashing is necessary, use stronger hash algorithms such as SHA-256, SHA-3, bcrypt, scrypt, and so on.

> * Make sure to salt password hashes, which is an extra data input that aids in password storage security.

### **Implementation of Weak Encryption **

Sensitive data exposure, key leakage, failed authentication, insecure sessions, and spoofing attacks can all come from weak encryption algorithm usage. MD5 and RC4 are two encryption or hash methods that are known to be weak and should not be used.

The appropriate usage of parameters, in addition to selecting safe encryption or hash techniques, is critical to the security level. The ECB (Electronic Code Book) mode, for example, is not recommended for use in asymmetric encryption.

The PIVAA application uses AES encryption in combination using ECB mode.

It’s vital to understand how AES-ECB works in order to understand why it’s unsafe. The following diagram shows how AES-ECB encryption works.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/37e6a583-4cfc-4ae6-b422-9495664fbd91)

`AES-ECB Encryption`

The following is an explanation of the diagram:

> * The encrypted message is divided into blocks of bytes (AES is a block cipher).

> * In ECB mode, the key is used to encrypt each block of plaintext separately.

> * This is insecure because if the plaintext input is the same, the identical ciphertext will be generated.

We can see the code used to conduct AES encryption using ECB mode by statically analyzing the PIVAA application’s source code.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/3d8273d8-0e1a-4159-b4fc-7f38f782d130)

`PIVAA Code`

Breaking down this method from top to bottom, it takes a single string parameter and then declares a “try catch” statement to handle any exceptions. The Java class “SecretKeySpec” creates a secret key from an array of bytes. Because a hardcoded key is supplied, the implementation of this class is likewise susceptible.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/ee7a5868-f791-4a60-8fa2-73b8d4e6115b)

`PIVAA Code`

The “getInstance()” function of the “Cipher” Java class returns a cypher object that implements the provided transformation (i.e., “AES/ECB/PKCS5Padding”). Before the cypher object can be used, it must first be created by calling the “init()” function, which provides the mode (1) and secret key (skeySpec). After that, the plaintext is encrypted using the “doFinal()” function. 

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/bc9e9011-ed97-419a-9e8a-42aea702c7a8)

`PIVAA Code`

Finally, the method encodes the encrypted string in base64 and returns it. The “System.out.println()” function also prints this base64 encoded text to the standard output.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/2a9efa98-9eeb-44a8-9fe4-43876c894a2a)

`PIVAA Code`

Using a hypothetical situation, we can show this problem with the PIVAA application. We obtained an encrypted ciphertext created by the application in this case, as seen below.

`DMy2IlPGmV+cI1mpKZf+zg==`

We can try a plaintext attack on this ciphertext. This effectively implies that we can estimate what the original content was by entering random characters and comparing the encrypted output to the ciphertext we were able to obtain.

https://redfoxsec1.b-cdn.net/wp-content/uploads/2022/05/1-cipher-video-1.gif

`Vulnerable Application`

The last key was the same result as the ciphertext which we are looking for. The encrypted plaintext was the phrase “Test me” as we now know. 

## **Mitigation**

ECB mode should not be used for cryptographic operations. Instead, for cryptographic operations, use the code below:

`Cipher cipher = Cipher.getInstance("AES/CFB/PKCS5Padding");`

Even if ECB mode is not specified, the following code will default to it:

`Cipher cipher = Cipher.getInstance("AES");`

### **Usage of Weak Initialization Vector**
 
In cryptography, an [initialization vector](https://en.wikipedia.org/wiki/Initialization_vector) (IV) or starting variable (SV) is an input to a cryptographic primitive being used to provide the initial state. The IV is typically required to be random or pseudorandom, but sometimes an IV only needs to be unpredictable or unique. Randomization is crucial for some encryption schemes to achieve semantic security, a property whereby repeated usage of the scheme under the same key does not allow an attacker to infer relationships between (potentially similar) segments of the encrypted message. For block ciphers, the use of an IV is described by the modes of operation.

The PIVAA application uses AES encryption in CBC mode, but with a known initialization vector (IV). An initialization vector (IV) is required as an initial input to the cypher in the CBC, OFB, CFB, and PCBC modes.

**Vulnerability:** A plain text attack can be used to exploit predictable IVs.
To properly comprehend why a predictable IV renders an encrypted object vulnerable to crypto-analysis tools, it is necessary to have a broad understanding of how AES-CBC works (e.g., a Chosen-Plaintext Attack). The AES-CBC encryption is demonstrated in the image below.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/15cd6ebd-e4fa-4b60-883c-ba3798c42ea0)

`AES encryption in CBC mode`

The following is an explanation of the diagram:

> * The encrypted message is divided into blocks of bytes (AES is a block cipher).

> * Each message block is encrypted using the same key and the AES method.

> * Before being encrypted using AES, the ciphertext output from the first message block is XORed with the plaintext output from the second message block. Each succeeding message block follows the same pattern. This is done to eliminate duplication in plaintext message blocks, when the same key is used to encrypt the same input several times and the same output is produced each time.

> * XOR with an Initialization Vector is the initial message block (M0) (IV). We initiate the CBC process with an IV to eliminate message block recurrence.If we used the same key to encrypt the same input multiple times without an IV, the first message block would always generate the same output. It would then be XORed with the following message block before AES encryption.

We can examine the PIVAA application’s source code statically and see the function that performs AES encryption in Cipher Block Chaining (CBC) mode.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/024e050f-5791-4dc0-b8c3-afd952a4633a)

`PIVAA Code`

Breaking down this method (encryptAES_CBC_PKCS5Padding) from top to bottom, it takes a single string parameter and then declares a “try catch” statement to handle any exceptions. Each time the function is used, the “IvParameterSpec” Java class is used to define an Initialization Vector. We can see that a hardcoded value has been utilized in the Initialization Vector. +

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/3f3c9e0f-6676-4600-9ede-58b4bd0e86ad)

`PIVAA Code`

The Java class “SecretKeySpec” creates a secret key from an array of bytes. Because a hardcoded key is supplied, the implementation of this class is likewise vulnerable.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/c38c8e8b-a2af-4d8f-98c0-7184e4ac479e)

`PIVAA Code`

The “getInstance()” function of the “Cipher” Java class returns a cypher object that implements the provided transformation (i.e., “AES/CBC/PKCS5Padding”). The “init()” method must be implemented before the cypher object can be used, and it specifies the mode (1), secret key (skeySpec), and Initialization Vector (IV). After that, the plaintext is encrypted using the “doFinal()” function.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/be02484c-15ee-4759-9505-274577b07991)

`PIVAA Code`

Finally, the method encodes the encrypted string in base64 and returns it. The “System.out.println()” function also prints this base64 encoded text to the standard output.

![image](https://github.com/Redfox-Secuirty/Broken-Cryptography-in-Android-Applications/assets/173128884/c4ebb5b4-be1c-4eb2-ab5f-fb2d19e4d009)

`PIVAA Code`

We can now illustrate how to attack this vulnerability in the application since we have a better grasp of what the application’s code is doing. Let’s pretend we were able to obtain a string of ciphertext created by the PIVAA application, such as the following:

`DMy2IlPGmV+cI1mpKZf+zg==`

We don’t know what the encrypted content is, but we can try a selected plaintext attack based on what we know about how the application utilized a weak initialization vector. This effectively implies that we can estimate what the original content was by entering random characters and comparing the encrypted output to the ciphertext I was able to obtain.

https://redfoxsec1.b-cdn.net/wp-content/uploads/2022/05/2-cipher-video-1.gif

**Vulnerable Application**

As can be seen above, we produced the same result as the ciphertext. The encrypted plaintext was the word “password,” as we now know.

### **Mitigation**

Initialization Vector should be unpredictably unpredictable.

> * Random should be the initialization vector.

> * Initialization Hard coding vectors is not recommended.

> * Initialization java.security.SecureRandom should be used to generate the vector. Instead of java.util.Random.

In this blog, we’ve seen how attackers can use Android applications and take advantage of weak cryptography implementations. This isn’t a detailed list of potential encryption flaws in Android apps, but it does highlight some of the identifiable concerns. For more information refer [OWASP_MSTG-v1.4.0 Cryptography](https://github.com/OWASP/owasp-mstg/blob/master/Document/0x05e-Testing-Cryptography.md) . For learning more about Android pentesting, check out our [Android Pentesting Methodology](https://redfoxsec.com/blog/android-pentesting-methodology-part-1/) series. Don’t forget to stay connected with Redfox Security for more insights into Cybersecurity.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).“

