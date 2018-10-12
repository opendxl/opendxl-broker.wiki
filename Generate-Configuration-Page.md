The "Generate Configuration" page is used to generate:

* A "Client Configuration" bundle that contains the files necessary for an
  OpenDXL Client to connect to the OpenDXL Broker.
* A "Broker Keystore" bundle that contains the keystore files to be used
  for another broker which will be connected (bridged) to the current
  broker.

Select the type of bundle to generate from the "Configuration Type" dropdown.

![generate client configuration](images/generateclientconfiguration.png)

The only required field in the form is `Common Name` which is a human readable name that can be used to identify the certificate. 

In the screenshot above, a certificate is being generated for use with the [OpenDXL MaxMind Service](https://github.com/opendxl/opendxl-maxmind-service-python). A common name of "maxmindservice" was selected to identity this certificate. 

# Client Configuration Bundle

When `Client Configuration` is selected in the `Configuration Type` dropdown
and the `Generate` button is pressed, a client configuration bundle named
`opendxlclientconfig.zip` will be generated and downloaded. The bundle contains
the files necessary for an
[OpenDXL Client](https://github.com/opendxl/opendxl-client-python) to connect
to the OpenDXL Broker.

| File      | Description |
| ----------|-------------|
| dxlclient.config | Contains the information necessary for an OpenDXL Client to connect to the OpenDXL Broker. The information in this file includes the IP addresses/hosts and ports for the broker along with the locations of required PKI files. |
| client.key | The private key for the OpenDXL Client. |
| client.crt | The certificate for the OpenDXL Client. |
| ca-broker.crt | The bundle of certificate authorities (CAs) for the broker. This bundle is used by an OpenDXL client to determine the authenticity of the broker that is being connected to. |

# Broker Keystore Bundle

When `Broker Keystore` is selected in the `Configuration Type` dropdown and
the `Generate` button is pressed, a broker keystore bundle named
`opendxlbrokerkeystore.zip` will be generated and downloaded. The bundle
contains the keystore files to be used for another broker which will be
connected (bridged) to the current broker.

| File   | Description |
| -------|-------------|
| broker.crt | The private key for the new OpenDXL Broker. |
| broker.key | The certificate for the new OpenDXL Broker. |
| ca&#x2011;broker.crt | The bundle of certificate authorities (CAs) for the broker. This bundle is used by an OpenDXL client or broker to determine the authenticity of the broker that is being connected to. |
| ca&#x2011;client.crt | The bundle of certificate authorities (CAs) for OpenDXL clients. This bundle is used by the broker to determine the authenticity of connecting OpenDXL clients. |
| ca&#x2011;brokers.lst | This file contains a list of thumbprints for broker certificates and/or CAs that are used to validate that a broker establishing a bridge to this broker is authorized. (validate incoming connections) |