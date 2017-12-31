# SCC (Simple Cypher Code)
In the passing year, I have ever implemented several different encryption and decryption, such as atbash, caesar, mapping, railfence, reversed, route and vigenere. However I found there are some common parts which can be called by all or almost all of my codings, so I abstract them into common lib and unify these cypher algorithms. I name this after SCC which is short for **Simple Cypher Code**.

To SCC, it is beneficial for me to implement the new encryption or decryption, which can be based on this SCC platform. The efficiency of new coding will be improved a lot!

## Terminology
_**plain text**_: simplecyphercode ---- _**encryption**_ (_**algorithm**_: caesar; _**key**_: +3) ----> _**encrypted text**_: vlpsohfcskhufrgh

_**encrypted text**_: vlpsohfcskhufrgh ---- _**decryption**_ (_**algorithm**_: caesar; _**key**_: -3) ----> _**plain text**_: simplecyphercode

_**text**_: plain text or encrypted text.

_**algorithm**_: encryption algorithm, e.g. caesar, atbash and so on.

_**howto**_: the operation, including enc (encryption) and dec (decryption).

_**key**_: the key which is used in the encryption algorithm.

_**profile (prof)**_: profile is a string which equals howto#algorithm#key


## 1st step: classification
To all of my cypher algorithms, it can be divided two (maybe more in the future) groups so far.
* Group 1 (mapping): in this kind of algorithms, the letter in the plain text is mapped to another letter in the encrypted text. The typical algorithms are atbash, caesar, vigenere and fairplay.
* Group 2 (transposition): in this group of algorithms, the letter position in the plain text is changed to different position in the encrypted text. The typicl algorithms are railfence, reversed and route.
* Group more ...

## 2nd step: abstraction
The common parts should be abstracted from different encryption or decryption algorithms coding.

For the different groups, the algorithm mechanisms are different.
* Group mapping: in this group of algorithms, one letter (or digit) in the plain text can be mapped to another one in the encryption, so the key-point of the mapping algorithm is to build the mapping table (dictionary in the python). For example, in the caesar algorithm with key (+3), the mapping table (python dictionary) should be {'a':'c', 'b':'d',...}. Once this table is built, the encryption and decryption should be implemented very easily.
* Group transposition: in this group of algorithms, the common part is to map the letter or digit position to another one in the encryption, and then the key-point of the transposition algorithm is also to build the mapping table, which map the original letter position in the plain to the new one in the encrypted text. For example, in the reversed algorithm, the mapping table (python dictionary) should be {0:-1, 1:-2, ...}.

## 3rd step: customerization
Based on the abstraction (step 2), the customerization should be very easy.