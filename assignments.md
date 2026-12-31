# Trust Anchor Identifier Assignments

To facilitate early experiments with Trust Anchor Identifiers, the following table tracks the list of allocated trust anchor IDs. This table tracks the current OID-based allocation scheme. The final standard may ultimately use a different mechanism.

## Steps to assign new IDs:
1. If needed, obtain a Private Enterprise Number OID from IANA ([Request Form](https://www.iana.org/assignments/enterprise-numbers/assignment/apply/))
2. For each participating trust anchor, identified by their {Subject, Public Key} tuple, assign a unique OID under the PEN. Assignments can be spot checked against crt.sh, which assigns unique CA IDs using the same fields.
3. Submit a pull request that adds a new row to the below table for each trust anchor ID assignment.

### Notes:
* Trust Anchor IDs should use the ASCII (dotted decimal) notation, e.g. `32473.1`.
* Subject and Public Key information for each CA can be obtained from the crt.sh CA ID links
* The Subject column in this table is intended for human readability only.


## List of assigned IDs
| Trust Anchor ID | Subject                                                 | CA certificate URL           |
|-----------------|---------------------------------------------------------|------------------------------|
| 11129.9.1       | CN=GTS Root R1,O=Google Trust Services LLC,C=US         | https://crt.sh/?caid=48269   |
| 11129.9.2       | CN=GTS Root R2,O=Google Trust Services LLC,C=US         | https://crt.sh/?caid=48271   |
| 11129.9.3       | CN=GTS Root R3,O=Google Trust Services LLC,C=US         | https://crt.sh/?caid=48268   |
| 11129.9.4       | CN=GTS Root R4,O=Google Trust Services LLC,C=US         | https://crt.sh/?caid=48274   |
| 11129.9.5       | CN=WR1,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286242  |
| 11129.9.6       | CN=WR2,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286243  |
| 11129.9.7       | CN=WR3,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286244  |
| 11129.9.8       | CN=WR4,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286245  |
| 11129.9.9       | CN=WR5,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286246  |
| 11129.9.10      | CN=WE1,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286236  |
| 11129.9.11      | CN=WE2,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286237  |
| 11129.9.12      | CN=WE3,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286239  |
| 11129.9.13      | CN=WE4,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286240  |
| 11129.9.14      | CN=WE5,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286241  |
| 11129.9.15      | CN=AE1,O=Google Trust Services,C=US                     | https://crt.sh/?caid=286234  |
| 11129.9.22      | CN=WR6,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=2b532d3...](https://crt.sh/?sha256=2b532d353d89c07119a2bf2284b61f81e0e9200b7bc1d6310519b3a9f8f5516a)<br>http://i.pki.goog/wr6.crt |
| 11129.9.23      | CN=WR7,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=53e9513...](https://crt.sh/?sha256=53e9513535120d16c45e702e43bea8b8b83d3842748410ed7a136e3f9bf94259)<br>http://i.pki.goog/wr7.crt |
| 11129.9.24      | CN=WR8,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=b2f0dbb...](https://crt.sh/?sha256=b2f0dbb09832661c4c1bdfb09f69c674970bb79b7d4ba9d988335800ad4c49f1)<br>http://i.pki.goog/wr8.crt |
| 11129.9.25      | CN=WR9,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=757ff67...](https://crt.sh/?sha256=757ff67f85273017c661f73ed3274d1891f531812d1d1494ec1602c653591f32)<br>http://i.pki.goog/wr9.crt |
| 11129.9.26      | CN=WE6,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=9249894...](https://crt.sh/?sha256=924989440a69300e66252eaae1accc72fb2cbafff316077f2afb784c5a41c524)<br>http://i.pki.goog/we6.crt |
| 11129.9.27      | CN=WE7,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=7072cfd...](https://crt.sh/?sha256=7072cfd8cccdca93b11df849229887387b240440675d0f600c588feca1e2c440)<br>http://i.pki.goog/we7.crt |
| 11129.9.28      | CN=WE8,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=6f068f7...](https://crt.sh/?sha256=6f068f755730e31a03e295f0ea216e4c1fae7901129bf80fd73ff761894919b6)<br>http://i.pki.goog/we8.crt |
| 11129.9.29      | CN=WE9,O=Google Trust Services,C=US                     | [https://crt.sh/?sha256=9ae6e10...](https://crt.sh/?sha256=9ae6e10624cccb46385cbe66ba92a1b40f75f77141b8cac7374af7c3f1bb37e1)<br>http://i.pki.goog/we9.crt |
| 11129.9.30      | CN=WE10,O=Google Trust Services,C=US                    | [https://crt.sh/?sha256=4ca16f8...](https://crt.sh/?sha256=4ca16f8b8f8562bab69124fe9b1d3ce05dc93b65dc384d146251ea244e08c9d1)<br>http://i.pki.goog/we10.crt |
| 44947.2.1       | CN=ISRG Root X1,O=Internet Security Research Group,C=US | https://crt.sh/?caid=7394    |
| 44947.2.2       | CN=Let's Encrypt Authority X1,O=Let's Encrypt,C=US      | https://crt.sh/?caid=7395    |
| 44947.2.3       | CN=Let's Encrypt Authority X2,O=Let's Encrypt,C=US      | https://crt.sh/?caid=9745    |
| 44947.2.4       | CN=Let's Encrypt Authority X3,O=Let's Encrypt,C=US      | https://crt.sh/?caid=16418   |
| 44947.2.5       | CN=Let's Encrypt Authority X4,O=Let's Encrypt,C=US      | https://crt.sh/?caid=16429   |
| 44947.2.6       | CN=ISRG Root X2,O=Internet Security Research Group,C=US | https://crt.sh/?caid=183269  |
| 44947.2.7       | CN=E1,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=183283  |
| 44947.2.8       | CN=E2,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=183284  |
| 44947.2.9       | CN=R3,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=183267  |
| 44947.2.10      | CN=R4,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=183268  |
| 44947.2.11      | CN=E5,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=295810  |
| 44947.2.12      | CN=E6,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=295819  |
| 44947.2.13      | CN=E7,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=295813  |
| 44947.2.14      | CN=E8,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=295809  |
| 44947.2.15      | CN=E9,O=Let's Encrypt,C=US                              | https://crt.sh/?caid=295812  |
| 44947.2.16      | CN=R10,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=295814  |
| 44947.2.17      | CN=R11,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=295815  |
| 44947.2.18      | CN=R12,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=295816  |
| 44947.2.19      | CN=R13,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=295817  |
| 44947.2.20      | CN=R14,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=295818  |
| 44947.2.21      | CN=Root YE,O=ISRG,C=US                                  | https://crt.sh/?caid=430535  |
| 44947.2.22      | CN=Root YR,O=ISRG,C=US                                  | https://crt.sh/?caid=430543  |
| 44947.2.23      | CN=YE1,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=432952  |
| 44947.2.24      | CN=YE2,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=431054  |
| 44947.2.25      | CN=YE3,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=432914  |
| 44947.2.26      | CN=YR1,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=432476  |
| 44947.2.27      | CN=YR2,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=432477  |
| 44947.2.28      | CN=YR3,O=Let's Encrypt,C=US                             | https://crt.sh/?caid=432480  |
| 52580.200109.1.1  | DigiCert High Assurance EV Root CA                    | https://crt.sh/?id=46         |
| 52580.200109.1.2  | DigiCert Global Root CA                               | https://crt.sh/?id=853428     |
| 52580.200109.1.3  | DigiCert Assured ID Root CA.                          | https://crt.sh/?id=348115     |
| 52580.200109.1.4  | QuoVadis Root CA 2                                    | https://crt.sh/?id=2472       |
| 52580.200109.1.5  | QuoVadis Root CA 3                                    | https://crt.sh/?id=6929       |
| 52580.200109.1.6  | QuoVadis Root CA 1 G3                                 | https://crt.sh/?id=8564337    |
| 52580.200109.1.7  | QuoVadis Root CA 2 G3                                 | https://crt.sh/?id=6006153    |
| 52580.200109.1.8  | QuoVadis Root CA 3 G3                                 | https://crt.sh/?id=8586094    |
| 52580.200109.1.9  | DigiCert Global Root G2                               | https://crt.sh/?id=8656329    |
| 52580.200109.1.10 | DigiCert Global Root G3                               | https://crt.sh/?id=8568700    |
| 52580.200109.1.11 | DigiCert Trusted Root G4                              | https://crt.sh/?id=8559455    |
| 52580.200109.1.12 | DigiCert Assured ID Root G2                           | https://crt.sh/?id=8559057    |
| 52580.200109.1.13 | DigiCert Assured ID Root G3                           | https://crt.sh/?id=8569831    |
| 52580.200109.1.14 | DigiCert Client RSA4096 Root G5                       | https://crt.sh/?id=4478389354 |
| 52580.200109.1.15 | DigiCert SMIME ECC P384 Root G5                       | https://crt.sh/?id=4433774571 |
| 52580.200109.1.16 | DigiCert SMIME RSA4096 Root G5                        | https://crt.sh/?id=4433776671 |
| 52580.200109.1.17 | DigiCert Client ECC P384 Root G5                      | https://crt.sh/?id=4478383676 |
| 52580.200109.1.18 | DigiCert TLS RSA4096 Root G5                          | https://crt.sh/?id=4433779285 |
| 52580.200109.1.19 | DigiCert TLS ECC P384 Root G5                         | https://crt.sh/?id=4433777742 |
| 52580.200109.1.100 | DigiCert TLS RSA SHA256 2020 CA1                     | https://crt.sh/?id=4385364571 |
| 52580.200109.1.101 | DigiCert Secure Site ECC CA-1                        | https://crt.sh/?id=1211418193 |
| 52580.200109.1.102 | DigiCert Global G2 TLS RSA SHA256 2020 CA1           | https://crt.sh/?id=4304297828 |
| 52580.200109.1.103 | DigiCert Global G3 TLS ECC SHA384 2020 CA1           | https://crt.sh/?id=4385364572 |
