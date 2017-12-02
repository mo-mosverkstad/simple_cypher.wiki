# SCC (Simple Cypher Code)
In the passing year, I have ever implemented several different encryption and decryption, such as atbash, caesar, mapping, railfence, reversed, route and vigenere. However I found there are some common parts which can be called by all or almost all of my codings, so I abstract them into common lib and unify these cypher algorithms. I name this after SCC which is short for **Simple Cypher Code**.

To SCC, it is beneficial for me to implement the new encryption or decryption, which can be based on this SCC platform. The efficiency of new coding will be improved a lot!

## Terminology
_**plain text**_: simplecyphercode ---- _**encryption**_ (_**algorithm**_: caesar; _**key**_: +3) ----> _**encrypted text**_: vlpsohfcskhufrgh

_**encrypted text**_: vlpsohfcskhufrgh ---- _**decryption**_ (_**algorithm**_: caesar; _**key**_: -3) ----> _**plain text**_: simplecyphercode

## 1st step: classification
To all of my cypher algorithms, it can be divided two (maybe more in the future) groups so far.
* Group 1 (mapping): in this kind of algorithms, the letter in the plain text is mapped to another letter in the encrypted text. The typical algorithms are atbash, caesar, vigenere and fairplay.
* Group 2 (transposition): in this group of algorithms, the letter position in the plain text is changed to different position in the encrypted text. The typicl algorithms are railfence, reversed and route.
* Group more ...

## 2nd step: abstraction
The common parts should be abstracted from different encryption or decryption algorithms coding.