# Certificate Agility for HTTP Servers

As part of transitioning to post-quantum, the Web PKI will be using [Merkle Tree Certificates](https://ietf-plants-wg.github.io/merkle-tree-certs/draft-ietf-plants-merkle-tree-certs.html) (MTCs), which means HTTP servers will need to be able to serve them. MTCs are “just” a new X.509 signature algorithm, so looking narrowly at serving itself, nothing special is needed to serve them.

But that’s not the whole story. Most websites today only manage one certificate:

* The [ACME](https://www.rfc-editor.org/info/rfc8555/) client makes one ACME order and gets one certificate chain
* The HTTP server passes that one certificate chain to the TLS library
* The TLS library sends that one certificate chain to all clients

The post-quantum transition and MTCs change this. While, in theory, one could deploy one MTC certificate and serve it to every client, in practice servers will need multiple certificates:

* Classical clients will want a classical certificate. Post-quantum clients will want a post-quantum certificate. No single certificate can satisfy both. Whether MTCs or some other post-quantum construction, serving both types of clients necessarily requires two certificates.

* There are two forms of MTC, a *standalone* certificate and a *landmark-relative* certificate. The standalone certificate is necessary, while the optional landmark-relative certificate is smaller but only works in up-to-date clients. An ideal MTC deployment has both.

More generally, PKI transitions introduce client diversity as clients catch up. If CA keys are rotated, a CA is distrusted, etc., older and newer clients won’t trust the same CAs. Servers that support multiple clients may need certificates from an older and a newer CA to support both generations of client. Especially if the ecosystem must react to algorithm breaks or CA compromises quickly, it is particularly valuable for such transitions to be automated.

This document proposes a recommended design for HTTP servers. It will first discuss the overall architecture, and then specific recommendations for how responsibilities are split between different components. This recommendation is not mandatory, so it is not part of a formal specification, but it aims to align the deployment model between ACME clients, HTTP servers, and TLS libraries where it makes sense.

Feedback is welcome on [GitHub issues](https://github.com/tlswg/tls-trust-anchor-ids/issues).

## Architecture

### Obtaining certificates

There are two ways an HTTP server might have multiple certificates, each with its own uses:

* One ACME order might return multiple certificates
* The HTTP deployment might combine certificates from multiple ACME orders

In one ACME order, the ACME server might return multiple certificates using the ACME [“alternate”](https://www.rfc-editor.org/info/rfc8555/#section-7.4.2) and [“acme-optional-alternate”](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-optional-certificates) mechanisms. For example:

* A standalone and then (later) a landmark-relative Merkle Tree certificate
* Multiple certificate chains for a single end-entity certificate
* Certificates signed by older or newer CA keys

If automated, this flow allows PKIs to transparently react to changes without manual work by the HTTP server operator. For example, suppose a CA rotates its signing key, but old and new clients both exist. The ACME server can transparently start returning two certificates: one signed by the old key, and one signed by the new key. HTTP servers will then automatically pick up the pair of certificates on renewal.

Such agility would also be crucial if cryptographic algorithms are weakened and we need to replace them in the CA half of the ecosystem very quickly.

An HTTP deployment might also decide to issue multiple ACME orders. For example:

* Certifying RSA and ECDSA keys for older and newer clients
* Certifying RSA/ECDSA and ML-DSA keys for classical and post-quantum clients
* Combining certificates from multiple CAs if needed for compatibility across a wide range of clients, or for redundancy

Both mechanisms might be combined together: multiple orders, each giving multiple chains. These are collected in the HTTP server’s configuration, with the goal of having *some* certificate that will satisfy each supported HTTP client.

![A diagram of two ACME orders, each sending two certificates to an HTTP server. The HTTP server has collected all four certificates into its configuration.](./img/multiple-certs.png)

Additionally, while orthogonal, ACME clients should **all** implement the [ACME Renewal Information (ARI)](https://www.rfc-editor.org/info/rfc9773/) extension. ARI speeds up uptake of ACME server changes, if there is a need to quickly change or augment the certificate chains reported by the server.

#### Landmark-relative certificates

Although MTC landmark-relative certificates can be treated as one of several certificate chains returned by the order, they are only available later, perhaps an hour or so after the standalone certificate.

From the HTTP server’s perspective, this is a variant of renewal. In renewal, the certificate list from one order updates to renewed certificates. When the landmark-relative certificate is available, the list updates from standalone to standalone and landmark.

If challenging, landmark-relative certificates are optional and can be skipped. Websites will still function without them, just with a missed optimization. But we recommend designing with them in mind where possible.

(As a further optional but recommended step, retaining the older landmark-relative certificate until it expires can improve coverage of the optimization. However, in this case, it is crucial to stop trying to serve the older certificate when it expires. See the MTC draft for [details](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-certificate-renewal).)

### Certificate selection

Multiple certificates are only useful if the clients receive them. But a given TLS connection can only present one certificate. The standard practice in TLS is *parameter negotiation*: clients and servers each support multiple cipher suites, and the TLS software automatically selects the best cipher suite for each connection. As long as each client has *some* cipher suite in common with the server, the connection succeeds.

This is how HTTP servers can support both modern clients, that expect modern ciphers, and legacy clients that only support legacy ones. We must arrange for the same outcome with certificates: TLS software automatically sends the best certificate for each connection.

![A diagram of two ACME orders, each sending two certificates to an HTTP server. The HTTP server has collected all four certificates into its configuration. On the other side of the HTTP server are four HTTP clients, and the HTTP server has sent a different certificate to each client.](./img/certificate-selection.png)

To do this, TLS server software must tell which of its available certificates are usable with each given client and select accordingly.

### TLS Trust Anchor IDs

Certificate negotiation is [not new in TLS](https://www.rfc-editor.org/info/rfc9846/#name-certificate-selection), but it’s been underdeveloped thus far on the Web:

Today, clients broadly indicate what algorithms they support for the end-entity key, but not what CAs they trust. There is nominal support to also consider algorithms in the certificate chain, but this is not widely implemented and has design flaws. (It does not let us deploy new CA-side algorithms because the TLS library has to be updated for each new one.) In practice, it is difficult to do more than one certificate per key type, and even this is rarely used. Indeed, OpenSSL’s APIs today can only configure [one certificate per key type](https://docs.openssl.org/master/man3/SSL_CTX_use_certificate/#notes) in the first place.

This is not sufficient to handle even a PQC transition, much less the full needs of certificate agility:

* Supporting ML-DSA-44 does not mean supporting *this particular ML-DSA-44 CA*. CAs aren’t added to all PKIs at the same time. Many HTTPS clients, including recent versions of OpenSSL and browsers, are *already* advertising ML-DSA-44 in the ClientHello to support non-Web-PKI uses, but Web PKI PQC roots move slower and don’t yet exist. A future server that simply assumes *all* ML-DSA-44-capable clients trust their particular Web PKI post-quantum CA will break.

* One certificate per key means the server is unable to implement the MTC landmark-relative certificates optimization.

* One certificate per key also means the server is unable to quickly incorporate ACME-server-driven automation in response to security incidents, namely needing to issue certificates from both an old and new CA key. One of the [main challenges](https://www.ietf.org/slides/slides-pqws-12-1340-chromium-00.pdf) in securing the PQC transition is precisely because this capability is missing.

For certificate agility to work, negotiation at the TLS layer must be robust. For that, TLS must select certificates at a finer granularity than algorithm support, namely whether the client trusts a particular CA. With robust TLS-level negotiation, servers can freely collect whatever certificates they need to cover all supported clients, often automatically from their ACME server.

This is not new either. TLS has the [`certificate_authorities` extension](https://www.rfc-editor.org/info/rfc9846/#section-4.3.4), which is widely used for client certificates. But it is not efficient for large PKIs. There was also the [`trusted_ca_keys` extension](https://www.rfc-editor.org/info/rfc6066/#section-6), but this was not widely implemented in either direction. [TLS Trust Anchor IDs](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html) fills that gap. It is similar to the above extensions, but it allows clients to signal their trusted CAs more efficiently and flexibly.

Trust Anchor IDs work by defining short IDs that refer to individual CAs or a group of CAs. That requires some [additional metadata](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html#name-authenticating-party-config) with each certificate chain, but server operators do not need to manage that. Rather, the metadata comes with the certificate from ACME, using an extensible [CertificatePropertyList structure](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html#name-certificate-properties). This can be stored in the [same PEM file](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html#name-pem-representation) as the certificate chain. From the server operator’s perspective, it’s just part of the same blob they already get from the CA.

We expect Trust Anchor IDs to be implemented in the TLS library. Supporting TLS libraries would provide APIs to configure a list of credentials, with associated CertificatePropertyLists. HTTP servers only need to decide how to represent their configuration and convert it to TLS API calls.

#### Legacy clients

While Trust Anchor IDs make certificate selection robust for new clients, they cannot help unmodified legacy clients. For legacy clients, servers must still separately configure “fallback” certificates based on the most commonly supported CAs, as they do today when picking their single certificate.

Fallback certificates represent the state today without robust negotiation. As today, these configuration decisions require some manual judgement and cannot be fully automated. Due to limited non-CA selection criteria, a server operator can only configure roughly one fallback certificate per key type. Since these criteria are incomplete, this can be complex if, say, modern browsers have distrusted some CA, but the server must support legacy, unupdated clients that *only* trust that CA.

*However*, clients that implement Trust Anchor IDs do not constrain the choice of fallback certificate. The server operator only needs to consider legacy clients here.

![A diagram of two ACME orders, each sending two certificates to an HTTP server. The HTTP server has collected all four certificates into its configuration. It also has a separate configuration area for fallback certificates. That area contains only one of the four certificates. On the other side of the server are five HTTP clients. Four are labeled "Modern Client" and have been sent one each of the four certificates. The last is labeled "Legacy Client" and has been sent the fallback certificate.](./img/fallback-cert.png)

## Implementation recommendations

This section describes a recommended design for HTTP server deployments where the ACME client, HTTP server, and TLS library are all separate components. It is only a recommendation. More specialized deployments may want different designs, but having a common blueprint should help different components interoperate.

[Other designs](#alternatives) are discussed at the end of this document.

### Credential lists {#credential-lists}

HTTP deployments will need *some* format to represent their certificates, and to communicate between HTTP servers and ACME clients. Trust Anchor IDs defines a [credential list format](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html#name-pem-credential-lists) for this. It stores a sequence of certificate chains, each with an associated CertificatePropertyList.

The credential list format does *not* include private keys. Applications combine this with a set of private keys, matching by public key in the certificate. This supports the usual practice of storing private keys separately from certificates (different file permissions, or sometimes offloaded onto a separate service altogether).

Depending on serving architecture, credential lists might be used at multiple stages of the configuration pipeline. An ACME client might output a credential list for all the certificates it obtained from *one* ACME order. If the HTTP server combines multiple ACME orders, it might install each credential list into the TLS library, with the TLS library internally merging them. Or the deployment might have an extra component in front of the HTTP server that combines credential lists first.

Finally, some component, either at or after the merging step, needs to determine the final selection order.

### ACME clients

When an ACME server returns multiple certificates (a main resource and several alternates) in an order, it is communicating two things to the ACME client:

* This is a collection of certificates for the order
* Within this order, *this* certificate (the main resource) is a reasonable default choice

In the case of a Merkle Tree CA, the main resource will be a standalone certificate, with landmark-relative certificates as optional alternates.

These correspond naturally to negotiated credentials and (potential) fallback credentials. Today, ACME clients often heuristically choose one certificate from the order, usually the main resource, and write the result somewhere. For example, Certbot outputs a `fullchain.pem` by default. This logic would remain unchanged. `fallback.pem` might be a more accurate name, so we’ll use that for clarity here. Most likely the ACME client would retain its old name for backward compatibility.

An updated ACME client would *additionally* output *all* certificates as a [credential list](#credential-lists) into a separate file, such as `all_chains.pem`. Each certificate chain will be decorated with a corresponding CertificatePropertyList from the CA.

As this is all one ACME order, the chains will all share a single private key, such as Certbot’s `privkey.pem`.

![A diagram of an ACME server, an ACME client, and the resulting output files. The ACME server has sent three certificates to the ACME client: A1, A2, and A3. Each is decorated with a box labeled "props", short for "properties". The ACME client then outputs three files: privkey.pem contains a private key. fallback.pem contains only A1. all_chains.pem contains A1, A2, and A3. In the latter two files, each certificate has preserved the "properties" box from the ACME server.](./img/acme-outputs.png)

A single HTTP server deployment will have multiple such orders, and thus multiple sets of these three files. For example, each set may be stored in a separate directory per ACME client. These get combined in the HTTP server configuration as described below.

### HTTP servers

HTTP server configuration then references ACME outputs as follows:

For *each* ACME order, add `privkey.pem` and `all_chains.pem` to the list of negotiated credentials. These are candidates for robust certificate negotiation and all ACME orders can be freely added.

For *some* ACME orders, add `privkey.pem` and `fallback.pem` to the list of fallback credentials. In common cases, where the site operator has one ACME order per key type, they will likely configure each order’s `fallback.pem`.

However, if the site operator, say, asks two CAs to each sign a ML-DSA-44 key (e.g. to provide some redundancy for trust-anchor-ID-capable clients), they cannot both be usefully configured as a fallback credential. Instead, the site operator will have to decide which CA is more suitable as a fallback. This decision is denoted by which `fallback.pem` is used and which is ignored.

The configuration also needs to ultimately determine a preference order. When selecting certificates, multiple may be usable and the server must break ties somehow. When selection is robust, the exact preference order does not matter for compatibility, but may matter for performance and moving transitions along. For example, a reasonable policy might be:

* Prefer faster keys (ECDSA) over slower keys (RSA)
* Prefer post-quantum keys over classical keys
* Prefer smaller certificate chains over larger certificate chains

Note such a policy might interleave certificates from multiple orders. For example, an HTTP server deployment that gets MTCs from two CAs, A and B, as well as some RSA certificates from C for classical clients would then want the following order:

1. The landmark-relative certificate from A
2. The landmark-relative certificate from B
3. The standalone certificate from A
4. The standalone certificate from B
5. The RSA certificate from C

Ultimately, it is up to the server to decide how to design its configuration format. We currently recommend using the order that certificates appear in the config file, but allowing the caller to implicitly sort by size within a group of equal-preference files. This seems to be expressive enough to capture the above policy:

```
# (Made up syntax for demonstration)

# Load all private keys, to be matched by subsequent config lines.
ssl_certificate_key mldsa1/privkey.pem;
ssl_certificate_key mldsa2/privkey.pem;
ssl_certificate_key rsa/privkey.pem;

# New config directives for negotiated credentials. Note that each
# all_chains.pem file itself has multiple certificate chains if the
# ACME order returned multiple (e.g. standalone + landmark-relative).

# First, we prefer the PQ certs. Among them, sort the whole set
# together by size.
ssl_negotiated_credentials sort=size mldsa1/all_chains.pem mldsa2/all_chains.pem;

# If PQ is not possible, use the RSA credentials. If there are multiple
# RSA credentials in the file, again sort by size.
ssl_negotiated_credentials sort=size rsa/all_chains.pem;

# Existing config directives configure "fallback" credentials. mldsa2
# is omitted, because the server operator thinks mldsa1 is a better
# source of fallback certificates.
ssl_certificate mldsa1/fallback.pem;
ssl_certificate rsa/fallback.pem;
```

Or perhaps the server software instead simply takes all the negotiated credentials and implicitly sorts them according to some hardcoded policy (key type then size), rather than leaving it to the site operator.

The HTTP server is then responsible for configuring the TLS library accordingly.

### TLS libraries

It’s undesirable for HTTP servers to have to implement certificate selection, credential parsing, etc., themselves. Rather, we expect TLS libraries to provide these services. This section describes an API for the OpenSSL family of libraries.

#### Configuring credentials

BoringSSL implements Trust Anchor IDs and has an [`SSL_CREDENTIAL` API](https://commondatastorage.googleapis.com/chromium-boringssl-docs/ssl.h.html#Credentials) to configure the various certificate credentials. OpenSSL has a [feature branch](https://github.com/openssl/openssl/tree/feature/merkle-tree-certificates) with a Trust Anchor ID implementation with the same `SSL_CREDENTIAL` abstraction.

`SSL_CREDENTIAL` models server certificate configuration as an ordered preference list of “credentials”. Most credentials are certificate credentials, which contain:

* Certificate chain
* Private key
* A CertificatePropertyList
* A `must_match_issuer` flag for whether the credential should be gated by *some* signal that the client supports the issuer (i.e. trust anchor IDs)
* Other values such as stapled OCSP response, stapled SCTs, etc.

(BoringSSL also models more obscure TLS features, such as [PSKs](https://www.rfc-editor.org/info/rfc9258/) and [raw public keys](https://www.rfc-editor.org/info/rfc7250/), as credentials, but this does not matter for this discussion.)

Callers construct `SSL_CREDENTIAL`s, either before the connection begins, or during the certificate selection callback, and then add them to the `SSL_CTX` or `SSL` with [`SSL_CTX_add1_credential`](https://github.com/openssl/openssl/blob/feature/merkle-tree-certificates/doc/man3/SSL_CTX_add1_credential.pod) or `SSL_add1_credential`.

When the TLS library handles a connection, it iterates over its credential list in order and picks the first credential that is usable for the connection. It always performs checks such as whether it is able to negotiate a common set of parameters with the credential. This can be used to dispatch, say, ECDSA vs RSA. If the trust anchor match flag is on, it also checks for a trust anchor match. If any check fails, it moves on to the next credential in a list.

This abstraction can represent both negotiated credentials and legacy credentials. Specifically, the application configures, in order:

1. All negotiated credentials, in preference order for tie breaks. Each credential should have the trust anchor match flag on.
2. All fallback credentials, in preference order for tie breaks among, say, key type. Each credential should have the trust anchor match flag off.

From there, the TLS library handles the rest automatically.

Note that moving this certificate selection into the TLS library does not preclude HTTP servers from implementing their own selection logic for, e.g., `server_name` (SNI) dispatch. Application- and TLS-level selection logic can be composed naturally:

1. The calling application inspects `server_name`, etc., to filter its configuration to a list of candidate certificates. For example, it may have a separate credentials file per vhost, or it may put all certificates in a single list and dynamically match the ClientHello against the subjectAltNames (SANs) in the certificate.

2. It configures the filtered list with the TLS library.

3. The TLS library internally selects among the filtered list, based on its built-in criteria.

#### Parsing credentials

`SSL_CREDENTIAL` is a flexible API, but we expect most HTTP servers will want to parse the same formats and implement similar policies. Accordingly, the OpenSSL feature branch also provides APIs for parsing PEM credential lists. (BoringSSL does not yet have these APIs, but plans to provide the same ones as OpenSSL when they’re settled.)

The current draft APIs can be found [here](https://github.com/openssl/openssl/blob/feature/merkle-tree-certificates/doc/man3/SSL_parse_certificates_with_properties.pod) (will [soon be renamed](https://github.com/openssl/openssl/pull/34163)). They provide helper functions for:

* Parsing a PEM credential list into a list of `SSL_CREDENTIAL`s
* Sorting a list of `SSL_CREDENTIAL`s by size

The intention is that HTTP server configuration files can be fairly straightforwardly translated to TLS library API callers. Bob Beck has some proof-of-concept branches of [Apache httpd](https://github.com/bob-beck/apache-httpd), [HAProxy](https://github.com/bob-beck/haproxy), and [NGINX](https://github.com/bob-beck/nginx).

## Alternatives {#alternatives}

These recommendations use a model where most of the complex logic is outside the HTTP server itself and pushed either to the TLS library on one end, or the ACME client on the other end. But other architectures are possible.

### Integrated ACME clients

Some HTTP server software has integrated ACME clients. In this case, the exact file paths can be internal to the HTTP stack and the HTTP server configuration likely specifies key types, ACME URLs, and profiles, rather than file paths.

### Singleton ACME clients

In the recommended design, there are multiple ACME client instances, and each is only responsible for managing *one* order profile. They are combined in the HTTP configuration. This was chosen to align with most deployments today. Today, a server that has ECDSA and RSA keys typically invokes `certbot` twice. This still allows automating new CA keys, but new TLS keys require coordinating the HTTP and ACME configuration.

Other deployments might benefit from a different architecture: a singleton ACME client component could handle *all* orders and produce a single, combined credential list and a single set of private keys. The HTTP server configuration then only needs to be pointed to this single combined file:

![A diagram of a serving architecture with a singleton ACME client. Two ACME servers send two certificates each to the ACME client. One server sends A1 and A2, and the other sends B1 and B2. The singleton ACME client writes two files. certs.pem contains all four certificates: A1, A2, B1, and B2. keys.pem contains two keys, one per ACME order: A and B. Both files are then fed to the HTTP server or servers. The diagram shows two overlapping boxes to indicate that there may be multiple HTTP server instances.](./img/acme-singleton.png)

The benefit of such a design is that the HTTP server configuration is fixed. All configuration about certificate and key management lives in the ACME client component. This can be particularly helpful if there are many HTTP server instances and one wishes to control the rollout of a new key type in one component. Or if some ACME client wishes to provide some default end-to-end configuration that it updates as TLS key standards evolve.

The same PEM credential list format can represent this as well, because there is no requirement that each certificate chain be associated with the same private key. In this model, we would likely want the ACME client service to also set the preference order, and so the HTTP server would be configured to preserve the preference order. This means, provided HTTP server software supports loading multiple keys from a single file and honoring the credential list’s order, it can work with either architecture.

### Other variations

Perhaps the ACME client writes each certificate to a separate file and HTTP servers iterate over the whole directory. We opted against this as the default recommendation because iterating a directory is often more difficult to do portably, and it is even harder to specify an explicit ordering.

Perhaps the private keys are stored in some PKCS \#11 token. The server might then parse credential lists by the certificate’s subject key identifier against the `CKA_ID` attribute, instead of matching the public key.

Perhaps the HTTP server supports some other file format of its own.
