`* Note: some of the features referred to in this document are in development and only available in the auth branch of the repository`

[VIP](VIP) (VOLTTRON Interconnect Protocol) authentication is implemented in the auth module (*volttron/platform/auth.py*) and extends the ZeroMQ Authentication Protocol [ZAP](http://rfc.zeromq.org/spec:27) to VIP by including the ZAP User-Id in the VIP payload, thus allowing peers to authorize access based on ZAP credentials. This document does not cover ZAP in any detail, but its understanding is fundamental to securely configuring ZeroMQ. While this document will attempt to instruct on securely configuring VOLTTRON for use on the Internet, it is recommended that the ZAP documentation also be consulted.

## Default Encryption

By default, ZeroMQ operates in plain-text mode, without any sort of encryption. While this is okay for in-process and interprocess communications, via UNIX domain sockets, it is insecure for any kind of inter-network communications, especially when traffic must traverse the Internet. Therefore, VOLTTRON automatically generates an encryption key and enables [CurveMQ](http://rfc.zeromq.org/spec:26) by default on all TCP connections.

The key is stored in `$VOLTTRON_HOME/curve.key`, where VOLTTRON_HOME defaults to `$HOME/.volttron`. The base64-encode public key is printed in the log output at the **INFO** level when VOLTTRON starts (with -v option) and should be used by remote peers when connecting. Look for output that looks like this:

```
(volttron)[user@home]$ volttron -v
2015-09-01 12:15:05,334 () volttron.platform.main INFO: public key: 9yHEnRB_ct3lwpZi05CKtklzpXw26ehjwH-GBmfguRM
```

## Peer Authentication

ZAP defines a method for verifying credentials which are exchanged when a connection is initially established. The authentication mechanism provides three main pieces of information useful for authentication:

* domain: a name assigned to an locally bound address to which the peer is connecting
* address: the address of the remote peer
* credentials: includes the authentication method and any associated credentials

VOLTTRON, during authentication, checks these against a list of accepted peers defined in a file, called the "auth file" in this document. This JSON-formatted file is located at `$VOLTTRON_HOME/auth.json` and must have a matching entry in the allow list for remote connections to be accepted. The file is initially generated automatically with a sample entry commented out. The file must consist of a dictionary with an "allow" key. The "allow" key should be a list of dictionaries containing auth entries. The only required key in those entries is "credentials" which is the colon-separated (:) concatenation of the auth mechanism (one of NULL, CURVE, or PLAIN) and the credentials. Optional keys in the auth entry are "domain" and "address". Here are some examples:

```JSON
{
    "allow": [
        {"credentials": "CURVE:wk2BXQdHkAlMIoXthOPhFOqWpapD1eWsBQYY7h4-bXw", "domain": "vip", "address": "/192\\.168\\.1\\..*/"},
        {"credentials": "/CURVE:.*/", "address": "127.0.0.1"},
        {"credentials": "NULL", "address": "/localhost:1000:1000:.*/"}
    ]
}
```

Each entry can be a string or a list of strings. Strings beginning and ending with forward slashes are considered regular expressions and match that way. When authenticating, the credentials are checked. If they don't exist or don't match, authentication fails. Otherwise, if domain and address are not present (or are null), authentication succeeds. If address and/or domain exist, they must match as well for authentication to succeed.

The NULL mechanism includes no credentials and is useful for IPC connections, which have an address of `localhost:UID:GID:PID`, which are the peer's user, group, and process IDs. CURVE credentials include the remote peer's public key. Watching the **INFO** level log output of the auth module can help in determining the required values for a specific peer.

## Questions and Answers

* I really don't like security or encrypting my important data. Can I disable the default TCP encryption?

    Yes, but we strongly advise against it for production deployments. Simply truncate the key file to zero bytes (`truncate -s 0 $VOLTTRON_HOME/curve.key`).