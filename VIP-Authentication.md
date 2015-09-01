`* Note: some of the features referred to in this document are in development and only available in the auth branch of the repository`

[VIP](VIP) (VOLTTRON Interconnect Protocol) authentication is implemented in the auth module (*volttron/platform/auth.py*) and extends the ZeroMQ Authentication Protocol [ZAP](http://rfc.zeromq.org/spec:27) to VIP by including the ZAP User-Id in the VIP payload, thus allowing peers to authorize access based on ZAP credentials. This document does not cover ZAP in any detail, but its understanding is fundamental to securely configuring ZeroMQ. While this document will attempt to instruct on securely configuring VOLTTRON for use on the Internet, it is recommended that the ZAP documentation also be consulted.

## Default Encryption

By default, ZeroMQ operates in plain-text mode, without any sort of encryption. While this is okay for in-process and interprocess communications, via UNIX domain sockets, it is insecure for any kind of inter-network communications, especially when traffic must traverse the Internet. Therefore, VOLTTRON automatically generates an encryption key and enables [CurveMQ](http://rfc.zeromq.org/spec:26) by default on all TCP connections.

The key is stored in `$VOLTTRON_HOME/curve.key`, where VOLTTRON_HOME defaults to `$HOME/.volttron`. The base64-encode public key is printed in the log output at the **INFO** level when VOLTTRON starts (with -v option) and should be used by remote peers when connecting. Look for output that looks like this:

```
(volttron)[user@home]$ volttron -v
2015-09-01 12:15:05,334 () volttron.platform.main INFO: public key: 9yHEnRB_ct3lwpZi05CKtklzpXw26ehjwH-GBmfguRM
```

## Questions and Answers

* I really don't like security or encrypting my important data. Can I disable the default TCP encryption?

    Yes, but we strongly advise against it for production deployments. Simply truncate the key file to zero bytes (`truncate -s 0 $VOLTTRON_HOME/curve.key`).