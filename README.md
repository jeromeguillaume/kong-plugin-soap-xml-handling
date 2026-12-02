# Kong plugins: SOAP/XML Handling for Request and Response
This repository concerns Kong plugins developed in Lua, which use the GNOME C libraries [libxml2](https://gitlab.gnome.org/GNOME/libxml2#libxml2) and [libxslt](https://gitlab.gnome.org/GNOME/libxslt#libxslt) (for XSLT 1.0). Part of the functions are bound in the [XMLua/libxml2](https://clear-code.github.io/xmlua/) library.
Both GNOME C and XMLua/libxml2 libraries are already included in [kong/kong-gateway](https://hub.docker.com/r/kong/kong-gateway) Enterprise Edition Docker image, so you don't need to rebuild a Kong image.

The XSLT Transformation can also be managed with the [saxon](https://www.saxonica.com/html/welcome/welcome.html) library, which supports XSLT 2.0 and 3.0. With XSLT 2.0+ there is a way for applying JSON <-> XML transformation with [fn:json-to-xml](https://www.w3.org/TR/xslt-30/#func-json-to-xml) and [fn:xml-to-json](https://www.w3.org/TR/xslt-30/#func-xml-to-json). The `saxon` library is not included in the Kong Docker image, see [SAXON.md](SAXON.md) for how to integrate saxon with Kong. It's optional, don't install the `saxon` library if you don't need it.

These plugins don't apply to Kong OSS. They work for Kong EE and Konnect.

The plugins handle the SOAP/XML **Request** and/or the SOAP/XML **Response** in this order:

**soap-xml-request-handling** plugin to handle Request:

1) `XSLT TRANSFORMATION - BEFORE XSD`: Transform the XML request with XSLT (XSLTransformation) before step #2
2) `WSDL/XSD VALIDATION`: Validate XML request with its WSDL/XSD schema (and optionnaly validate the `SOAPAction` header)
3) `XSLT TRANSFORMATION - AFTER XSD`: Transform the XML request with XSLT (XSLTransformation) after step #2
4) `ROUTING BY XPATH`: change the Route of the request to a different hostname and path depending of XPath condition

**soap-xml-response-handling** plugin to handle Reponse:

5) `XSLT TRANSFORMATION - BEFORE XSD`: Transform the XML response before step #6
6) `WSDL/XSD VALIDATION`: Validate the XML response with its WSDL/XSD schema
7) `XSLT TRANSFORMATION - AFTER XSD`:  Transform the XML response after step #6

Each handling is optional

![Alt text](https://raw.githubusercontent.com/jeromeguillaume/kong-plugin-soap-xml-handling/main/images/Pipeline-Kong-soap-xml-handling.jpeg?raw=true "Kong - SOAP/XML execution pipeline")
![Alt text](https://raw.githubusercontent.com/jeromeguillaume/kong-plugin-soap-xml-handling/main/images/Kong-Manager.jpeg?raw=true "Kong - Manager")

---

1. [Recommendation](#recommendation)
2. [Information](#information)
3. [Configuration Reference](#configuration_reference)
4. [How to deploy SOAP/XML Handling plugins](#deployment)
    1. [Docker Compose](#docker_compose)
    2. [Schema plugins in Konnect (Control Plane) for Kong Gateway](#Konnect_CP_for_Kong_Gateway)
    3. [Schema plugins in Konnect (Control Plane) for Kong Ingress Controller (KIC)](#Konnect_CP_for_KIC)
    4. [Kong Gateway (Data Plane) | Kubernetes](#Konnect_DP_for_K8S)
5. [Quick Test: How to test an XML calculator Web Service without the plugins](#Quick_Test)
    1. [Kong Gateway - online calculator](#Quick_Test_Kong_Gateway_online)
    2. [Kong Gateway - local Docker calculator](#Quick_Test_Kong_Gateway_local_Docker)
    3. [Kong Ingress Controller (KIC) - online calculator](#Quick_Test_KIC_online)
6. [Main Example: How to test XML Handling plugins with calculator](#Main_Example)
    1. [Example #1: Request | XSLT TRANSFORMATION - BEFORE XSD](#Main_Example_1)
    2. [Example #2: Request | XSD VALIDATION](#Main_Example_2)
    3. [Example #3: Request | XSLT TRANSFORMATION - AFTER XSD](#Main_Example_3)
    4. [Example #4: Request | ROUTING BY XPATH](#Main_Example_4)
    5. [Example #5: Response | XSLT TRANSFORMATION - BEFORE XSD](#Main_Example_5)
    6. [Example #6: Response | XSD VALIDATION](#Main_Example_6)
    7. [Example #7: Response | XSLT TRANSFORMATION - AFTER XSD](#Main_Example_7)
7. [Miscellaneous examples](#Miscellaneous_examples)
    1. [Example (A): Response | Use a SOAP/XML WebService with gzip](#Miscellaneous_example_A)
    2. [Example (B): Request | Use a WSDL definition, which imports XSD schemas from external entity FILE](#Miscellaneous_example_B)
    3. [Example (C1): Request | Use a WSDL definition, which imports an XSD schema from the plugin configuration](#Miscellaneous_example_C1)
    4. [Example (C2): Request | Use a WSDL definition, which imports an XSD schema from the plugin configuration for KIC](#Miscellaneous_example_C2)
    5. [Example (D): Request | Use a WSDL definition, which imports an XSD schema from an external entity URL](#Miscellaneous_example_D)
    6. [Example (E): Request | Use a WSDL definition, which imports XSD schemas without schemaLocation](#Miscellaneous_example_E)
    7. [Example (F): Request | Use a WSDL definition, which imports other WSDL definitions with location atrribute](#Miscellaneous_example_F)
    7. [Example (G): Request and Response | XSLT 3.0 for JSON<->XML transformation with the saxon library](#Miscellaneous_example_G)
    8. [Example (H): Request and Response | Use a SOAP 1.2 (and SOAP 1.1) XSD definition and the calculator API XSD definition](#Miscellaneous_example_H)
    9. [Example (I): Request | Validate the SOAPAction Http header](#Miscellaneous_example_I)
    10. [Example (J): Request | XSLT with parameters applied by  libxslt (or saxon) library](#Miscellaneous_example_J)
    11. [Example (K): Request | Customize the HTTP status code and the SOAP Fault by applying an XSLT TRANSFORMATION](#Miscellaneous_example_K)
8. [W3C Compatibility Matrix](#w3c-compatibility-matrix)
9. [Plugins Testing](#Plugins_Testing)
10. [Known Limitations](#Known_Limitations)
11. [Changelog](#Changelog)


<a id="recommendation"></a>

## Recommendation
1) When defining a large number of `soap-xml-handling` plugins (let's say +100), prefer using WSDL/XSD/XSLT definition in files rather than raw definitions. It drastically decreases the memory size of the Kong Gateway configuration sent by the Control Plane

2) Importing WSDL descriptions or XSD schemas:
    - When importing WSDL descriptions (by using `<wsdl:import>` tag), enable `wsdlApiRecursiveWsdlImport`
    - When importing XSD schemas in WSDL/XSD (by using `<xsd:import>` tag), it is recommended to configure the plugins preferably in this order:
      1) Put the content in a file (in case of high number of `soap-xml-handling` plugins) in `config.xsdSoapSchemaInclude`, `config.xsdSoap12SchemaInclude` and `config.xsdApiSchemaInclude`
      2) Put the raw content in `config.xsdSoapSchemaInclude`, `config.xsdSoap12SchemaInclude` and `config.xsdApiSchemaInclude`
      3) Really download the content (with http(s) protocol): Synchronous or Asynchronous. For Asynchronous (only), there is a prefetch WSDL/XSD validation for forcing the download of ìmported XSD ahead of the 1st request
      - If the WSDL uses `<xsd:import>` tag without `schemaLocation` atrribute, enable `wsdlApiSchemaForceSchemaLocation`

3) For simultaneous access to SOAP 1.1 and 1.2 to the same route:
    - `WSDL/XSD VALIDATION`:
      - Define `config.xsdSoapSchema` and `config.xsdSoapSchemaInclude` for SOAP 1.1 XSD schema and `config.xsdSoap12Schema` and `config.xsdSoap12SchemaInclude` for SOAP 1.2 XSD schema. The plugin automatically detects the SOAP version and uses the right XSD schema for validation. Do not swap the SOAP 1.1 and 1.2 XSD definitions (for instance: do not set the SOAP 1.2 definition in `xsdSoapSchema` and `xsdSoapSchemaInclude`)
      - To only allow SOAP 1.1 request and reject SOAP 1.2, set `config.xsdSoap12Schema` to `<!-- -->`
      - To reject SOAP 1.1 request and only allow SOAP 1.2, set `config.xsdSoapSchema` to `<!-- -->` and define `config.xsdSoap12Schema` and `config.xsdSoap12SchemaInclude`
    - `ROUTING BY XPATH`: define the targets twice in `config.RouteXPathTargets` one for SOAP 1.1 and another for SOAP 1.2
    - `XSLT TRANSFORMATION`: the same XSLT can be used for both SOAP versions
  
4) To completly disable the `WSDL/XSD VALIDATION`:
    - Change the SOAP 1.1 default value of `config.xsdSoapSchema` to `<!-- -->`
    - Do not set a SOAP 1.2 value (`config.xsdSoap12Schema`) or set `config.xsdSoap12Schema` to `<!-- -->`

5) `XSLT TRANSFORMATION`:
    - Use `libxslt` for XSLT 1.0 (default and recommended XSLT library)
    - Use `saxon` for XSLT 2.0 and 3.0, especially to apply JSON <-> XML transformation
    - Prefer disable `xsltRemoveEmptyNameSpace` for increasing performance. When the option is enabled it removes the `xmlns=""` in the XML trasformed by `XSLT`; it happens when an element, defined in the stylesheet, has no namespace. But it forces the following actions' plugin (`WSDL/XSD VALIDATION` or `ROUTING BY XPATH`) to parse again the XML that decreases a little bit the performance

6) It's recommendeded to redefine the maximum request body size allowed by Kong: adapt the value of [nginx_http_client_body_buffer_size](https://developer.konghq.com/gateway/configuration/#nginx-http-client-body-buffer-size) in regards of the XML body request size. The default value is `8k` bytes. The response body is not concerned and it has no limit.
In the event the request body size is reached:
    - A warning is raised by kong (see log), for instance: `a client request body is buffered to a temporary file /usr/local/kong/client_body_temp/0000000001`
    - Despite this warning the Request plugin reads the file content (by using a blocking I/O) and the regular process is achieved. The kong latency is increased due to I/O disk and it can impact other requests

7) It's recommended to enable `ignoreProcessIfServiceHttpError`: in case of the Backend Service returns an HTTP error (i.e: an HTTP code other than 200) the Response plugin ignores the SOAP/XML process and returns a generic SOAP Fault message

8) Pay attention to [Known Limitations](#known-limitations)

<a id="information"></a>

## Information
### XML Definitions in files
The XML definitions (for `WSDL/XSD VALIDATION` and `XSLT TRANSFORMATION`) can be put on the Kong Gateway file system rather using a raw definition. 
Example for `config.xsdApiSchema`:
  - File WSDL definition: `/usr/local/apiclient.wsdl`
    - The file name must not include space or tabulation
  - Raw WSDL definition: `<wsdl:definitions> ... </wsdl:definitions>`

The user is in charge of putting the XML definition files on the Kong Gateway file system.

### XSD Schema Import / External entities
WSDL and XSD definitions can import other XSD schemas by using `<xsd:import>` tag and `schemaLocation` attribute:
  - URL (`http(s)://`), example: `<import schemaLocation ="https://client.net/FaultMessage.xsd"/>`
  - File, example: `<import schemaLocation ="/usr/local/FaultMessage.xsd"/>`
    - The file name must not include space or tabulation

The XSD schema import is delivered by the `libxml2` - External entities.

In the event the `schemaLocation` attribute is nof defined in the `<import>` tag, the `wsdlApiSchemaForceSchemaLocation` can be enabled to automatically add the `schemaLocation` in <import> tag.

The plugins manage both types of import:
  - URL (`http(s)://`): the plugins synchronously or asynchronously download the XSD schema
  - File: the plugins read the XSD schema from the Kong Gateway file system
    - An absolute path can be used (like: `/usr/local/apiclient.wsdl`) and `config.filePathPrefix` is ignored
    - A relative path can be used (like: `../../apiclient.wsdl`) related to the `config.filePathPrefix`
  - **Even for URL or File import, the content of External Entities can be stored in the plugin configuration**. See just below

The XSD schema External entity is processed in this order:
  1) Get the raw schema from the plugin configuration (defined in `config.xsdSoapSchemaInclude` or `config.xsdSoap12SchemaInclude` or `config.xsdApiSchemaInclude`)
  2) Read the schema from the Kong Gateway file system (related to the `config.filePathPrefix`)
  3) Synchronously or Asynchronously download the external Entity URL (related to the `config.ExternalEntityLoader_Async`)

### WSDL Import
WSDL definitions can import other WSDL definitions by using `<wsdl:import>` tag and `location` attribute. By enabling `config.wsdlApiRecursiveWsdlImport` the plugins recursively import the WSDL dependencies and merge all of them in a new main WSDL

Example: `<wsdl:import location="calculator_BIND.wsdl" namespace="http://tempuri.org/bind"/>`

The WSDL schema import is delivered by the plugin itself.

The WSDL import is processed in this order:
  1) Get the WSDL raw content from the plugin configuration (defined in `config.xsdApiSchemaInclude`)
  2) Read the WSDL definition from the Kong Gateway file system (related to the `config.filePathPrefix`)
  - There is no support for http(s) download

### Caching
- The plugins compile/parse the `WSDL`/`SOAPAction`/`XSD`/`XSLT` (`customFaultXslt` included) definitions and keep them in a `kong_db_cache` memory cache for improving performance:
  - When the TTL is reached, the plugins compile/parse the definitions once more
  - When the plugin configuration is changed, all the caches are invalidated and the plugins compile/parse the definitions once more (even if there is a change in only one plugin)
- What's the behavior of plugins in the event of a compilation error (for instance due to an incorrect definition, e.g. missing a leading "<"):
  - `WSDL`/`XSD`: in case of error  the plugins compile/parse the definition again on each call
  - `XSLT`: the error message is kept in the cache
  - The difference in behavior (`WSDL`/`XSD` vs `XSLT`) comes from the external entities URL that can be downloaded without any guarantee of the result (and the download of external entities URL is only provided for `WSDL`/`XSD`)
- The caching is not compatible with Asynchronous download of External Entities URL (`config.ExternalEntityLoader_Async`=`true`)

### Error management
In case of misconfiguration or error from the Backend Service, the Plugins send to the Consumer a SOAP Fault (`HTTP 500 Internal Server Error`). The SOAP Version is first detected by analyzing the `Content-Type` request header, then potentially changed when SOAP envelope is parsed. The SOAP Fault follows the W3C specification:
- [SOAP Fault 1.1](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383507):
  - `<faultstring>`: name of the handling process of the plugin
  - `<faultcode>`: the values are `Client` (for a Consumer error) and `Server` (for a Server error: Kong or Backend Service)
- [SOAP Fault 1.2](https://www.w3.org/TR/soap12-part1/#soapfault):
  - `<Reason><Text>`: name of the handling process of the plugin
  - `<Code><Value>`: the values are `Sender` (for a Consumer error) and `Receiver` (for a Server error: Kong or Backend Service)

If `Verbose` is enabled:
- the `<errorMessage>` contains the detail of the error
- the `<backendHttpCode>` contains the Http status code:
  - `soap-xml-request-handling` retrieves the error code from other plugins (such as `401`, returned by the apikey plugin) or from a technical problem preventing access to the upstream server (invalid hostname or TCP port)
  - `soap-xml-response-handling` has the same behavior as `soap-xml-request-handling` and also retrieves the error code of the upstream server

The defaut HTTP code `HTTP 500 Internal Server Error` can be customized with `customFaultCode`. The default SOAP Fault can be customized with `customFaultXslt` that applies an XSLT Transformation.

<a id="configuration_reference"></a>

## `soap-xml-request-handling` and `soap-xml-response-handling` configuration reference
|FORM PARAMETER                 |DEFAULT          |DESCRIPTION                                                 |
|:------------------------------|:----------------|:-----------------------------------------------------------|
|config.customFaultCode|N/A|HTTP status code returned in case of a SOAP Fault or an error|
|config.customFaultXslt|N/A|`XSLT` definition to customize the SOAP Fault or the error. It can be a raw definition or a file name containing the definition|
|config.ExternalEntityLoader_Async|`false`|Asynchronously download the XSD schema from an external entity (i.e.: http(s)://). It executes a WSDL/XSD validation prefetch on the `configure` phase (for downloading the ìmported XSD ahead of the 1st request)|
|config.ExternalEntityLoader_CacheTTL|`3600`|Keep the XSD schema in Kong memory cache during the time specified (in second). It applies for synchronous and asynchronous XSD download. Plus, keep in `kong_db_cache` memory cache the compilation and parsing of `WSDL`/`SOAPAction`/`XSD`/`XSLT`/`RouteByXPath` definitions during the time specified|
|config.ExternalEntityLoader_Timeout|`1`|Timeout in second for XSD schema downloading. It applies for synchronous and asynchronous XSD download|
|config.filePathPrefix|N/A|File Path Prefix of external entity files and XML definition files. It works for `WSDL/XSD VALIDATION` and `XSLT TRANSFORMATION` (`customFaultXslt` included). The `filePathPrefix` is ignored if the file name starts by a `/`|
|config.ignoreProcessIfServiceHttpError|`false`|`soap-xml-response-handling` only: ignore the plugin process if the Backend Service returns an HTTP Error (i.e: an HTTP code other than 200) and returns a generic SOAP Fault|
|config.RouteXPathTargets|N/A|Array of targets for routing by XPath. The plugin executes all the XPath expressions until the condition is satisfied. If no condition is satisfied the plugin keeps the original Route without error|
|config.RouteXPathTargets.URL|N/A|URL to dynamically change the route to the Web Service. Syntax is: `scheme://kong_upstream/path` or `scheme://hostname[:port]/path`|
|config.RouteXPathTargets.XPath|N/A|XPath expression to extract a value from the request body and to compare it with `XPathCondition`|
|config.RouteXPathTargets.XPathCondition|N/A|XPath condition value to compare with the value extracted by `XPath` expression. If the condition is satisfied the route is changed to `URL`|
|config.RouteXPathRegisterNs|Pre-defined|Array of NameSpaces to be registered for applying XPath expression. The syntax is `prefix,namespace`. If this is the defauft Namespace without a prefix (like `xmlns=http://...` instead of `xmlns:xsd=http://...`) set a fake prefix like `myprefix,http://...`|
|config.SOAPAction_Header|`no`|`soap-xml-request-handling` only: validate the value of the `SOAPAction` Http header in conjonction with `WSDL/XSD VALIDATION`. If `yes` is set, the `xsdSoapSchema` must be defined with a WSDL 1.1 (including `<wsdl:binding>` and `soapAction` attributes) or with a WSDL 2.0 (including `<wsdl2:interface>` and `Action` attribute). For WSDL 1.1 the optional `soapActionRequired` attribute is considered and for WSDL 2.0 the default action pattern is used if no `Action` is set (as defined by the [W3C](https://www.w3.org/TR/2007/REC-ws-addr-metadata-20070904/#defactionwsdl20)). If `yes_null_allowed` is set, the plugin works as defined with `yes` configuration and on top of that it allows the request even if the `SOAPAction` is not present. The `SOAPAction` = `''` is not considered a valid value|
|config.VerboseRequest|`false`|`soap-xml-request-handling` only: enable a detailed error message sent to the Consumer. The syntax is `<detail>...</detail>` in the `<soap:Fault>` message|
|config.VerboseResponse|`false`|`soap-xml-response-handling` only: see above|
|config.wsdlApiRecursiveWsdlImport|`false`|Recursively import the WSDL dependencies in relation with `<wsdl:import>` tag|
|config.wsdlApiSchemaForceSchemaLocation|`false`|Force the injection of `schemaLocation` attribute in `<import>` tag defined in WSDL definition. And automatically put the related XSD definition in `xsdApiSchemaInclude` if it's not already included. This is required by `libxml2` because it only supports `schemaLocation` to get the imported XSD|
|config.xsdApiSchema|N/A|WSDL/XSD schema used by `WSDL/XSD VALIDATION` for the Web Service tags. It can be a raw definition or a file name containing the definition. Use `<!-- -->` value (an XML comment) or no value for disabling the validation|
|config.xsdApiSchemaInclude|N/A|XSD or WSDL content included in the plugin configuration. It's related to `xsdApiSchema`. It avoids downloading content from external entity (i.e.: http(s)://). The include has priority over the download from external entity. It can be a raw definition or a file name containing the definition|
|config.xsdSoapSchema|Pre-defined with `SOAP` 1.1|WSDL/XSD schema used by `WSDL/XSD VALIDATION` for the SOAP 1.1 tags: `<soap:Envelope>`, `<soap:Header>`, `<soap:Body>`. It can be a raw definition or a file name containing the definition. Use `<!-- -->` value (an XML comment) for disabling the validation|
|config.xsdSoapSchemaInclude|N/A|XSD content for SOAP 1.1 included in the plugin configuration. It's related to `xsdSoapSchema`. It avoids downloading content from external entity (i.e.: http(s)://). The include has priority over the download from external entity. It can be a raw definition or a file name containing the definition|
|config.xsdSoap12Schema|N/A|For SOAP 1.2. See `xsdSoapSchema` description|
|config.xsdSoap12SchemaInclude|N/A|For SOAP 1.2. See `xsdSoapSchemaInclude` description|
|config.xsltLibrary|`libxslt`|Library name for `XSLT TRANSFORMATION`. Select `saxon` for supporting XSLT 2.0 or 3.0
|config.xsltParams|N/A|Named parameter (`<xsl:param>`) to use in XSL schema. Used by `XSLT TRANSFORMATION` `BEFORE XSD` and `AFTER XSD`|
|config.xsltRemoveEmptyNameSpace|`true`|Remove the `xmlns=""` in the XML transformed by `XSLT`. It happens when an element, defined in the stylesheet, has no namespace. Therefore it forces the following actions' plugin (`WSDL/XSD VALIDATION` or `ROUTING BY XPATH`) to parse again the XML that decreases a little bit the performance|
|config.xsltTransformAfter|N/A|`XSLT` definition used by `XSLT TRANSFORMATION - AFTER XSD`. It can be a raw definition or a file name containing the definition|
|config.xsltTransformBefore|N/A|`XSLT` definition used by `XSLT TRANSFORMATION - BEFORE XSD`. It can be a raw definition or a file name containing the definition|

<a id="deployment"></a>

## How to deploy SOAP/XML Handling plugins

<a id="docker_compose"></a>

###  How to deploy SOAP/XML Handling plugins in Kong Gateway (standalone) | Docker Compose
1) Do a Git Clone of this repo
```sh
git clone https://github.com/jeromeguillaume/kong-plugin-soap-xml-handling.git
```
2) Provision a license of Kong Enterprise Edition and put the content in `KONG_LICENSE_DATA` environment variable. The following license is only an example. You must use the following format, but provide your own content
```sh
 export KONG_LICENSE_DATA='{"license":{"payload":{"admin_seats":"1","customer":"Example Company, Inc","dataplanes":"1","license_creation_date":"2023-04-07","license_expiration_date":"2023-04-07","license_key":"00141000017ODj3AAG_a1V41000004wT0OEAU","product_subscription":"Konnect Enterprise","support_plan":"None"},"signature":"6985968131533a967fcc721244a979948b1066967f1e9cd65dbd8eeabe060fc32d894a2945f5e4a03c1cd2198c74e058ac63d28b045c2f1fcec95877bd790e1b","version":"1"}}'
```
2) Go to the root directory for having access to [`docker-compose.yml`](/docker-compose.yml). Pay attention to [`.env`](/.env) file for Docker Compose configuration: architecture (arm64/amd64) and current direcory
```sh
cd ./kong-plugin-soap-xml-handling
```

3) Start the standalone Kong Gateway with a PostgreSQL
```sh
docker-compose up -d
```
<a id="Konnect_CP_for_Kong_Gateway"></a>

### How to deploy SOAP/XML Handling plugins **schema** in Konnect (Control Plane) for Kong Gateway
1) Do a Git Clone of this repo (if it’s not done yet):
```sh
git clone https://github.com/jeromeguillaume/kong-plugin-soap-xml-handling.git
```
2) Login to Konnect
3) Select the `Kong Gateway` in the Gateway Manager
4) Click on `Plugins`
5) Click on `+ New Plugin`
6) Click on `Custom Plugins`
7) Click on `Create` Custom Plugin
8) Click on `Select file` and open the [schema.lua](kong/plugins/soap-xml-request-handling/schema.lua) of `soap-xml-request-handling`
9) Click on `Save`

Repeat from step #6 and open the [schema.lua](kong/plugins/soap-xml-response-handling/schema.lua) of `soap-xml-response-handling`

<a id="Konnect_CP_for_KIC"></a>

### How to deploy SOAP/XML Handling plugins **schema** in Konnect (Control Plane) for Kong Ingress Controller (KIC)
1) Do a Git Clone of this repo (if it’s not done yet):
```sh
git clone https://github.com/jeromeguillaume/kong-plugin-soap-xml-handling.git
```
2) Login to Konnect
3) Create a Personal Access Token (starting by `kpat_`) or System Account Access Token (starting by `spat_`). [See documentation](https://developer.konghq.com/konnect-api/#konnect-api-authentication)
4) From the `Overview` page of KIC-Gateway manager page, get the KIC `id`
5) Upload the custom plugin schema of `soap-xml-request-handling` by using the Konnect API:
```sh
cd ./kong-plugin-soap-xml-handling/kong/plugins/soap-xml-request-handling
https -A bearer -a <**REPLACE_BY_ACCESS_TOKEN_VALUE**> eu.api.konghq.com/v2/control-planes/<**REPLACE_BY_KIC_ID**>/core-entities/plugin-schemas lua_schema=@schema.lua
```
The expected response is:
```
HTTP/1.1 201 Created
```
Repeat step #5 with the schema.lua of `soap-xml-response-handling` by changing the directory:
```sh 
cd -
cd ./kong-plugin-soap-xml-handling/kong/plugins/soap-xml-response-handling
```
<a id="Konnect_DP_for_K8S"></a>

### How to deploy SOAP/XML Handling plugins in Kong Gateway (Data Plane) | Kubernetes
1) Do a Git Clone of this repo (if it’s not done yet):
```sh
git clone https://github.com/jeromeguillaume/kong-plugin-soap-xml-handling.git
```
2) Create `configMaps`
- `configMaps` for the custom plugins (Request and Response)
```sh
cd ./kong-plugin-soap-xml-handling/kong/plugins
kubectl -n kong create configmap soap-xml-request-handling --from-file=./soap-xml-request-handling
kubectl -n kong create configmap soap-xml-response-handling --from-file=./soap-xml-response-handling
```
- Create a `configMap` for the shared library
```sh
kubectl -n kong create configmap soap-xml-handling-lib --from-file=./soap-xml-handling-lib
```
- Include `subdirectories` of the library
```sh
cd soap-xml-handling-lib

kubectl -n kong create configmap libxml2ex --from-file=./libxml2ex
kubectl -n kong create configmap libxslt --from-file=./libxslt
```
3) [See Kong Gateway in Kubernetes documentation](https://developer.konghq.com/gateway/install/kubernetes/konnect/) and add the following properties to the helm `values.yaml`:
```yaml
image:
  repository: kong/kong-gateway
  ...
env:
  plugins: bundled,soap-xml-request-handling,soap-xml-response-handling
...
plugins:
  configMaps:
  - pluginName: soap-xml-request-handling
    name: soap-xml-request-handling
  - pluginName: soap-xml-response-handling
    name: soap-xml-response-handling
  - pluginName: soap-xml-handling-lib
    name: soap-xml-handling-lib
    subdirectories:
    - name: libxml2ex
      path: libxml2ex
    - name: libxslt
      path: libxslt
```
4) Execute the `helm` command:
```sh
helm install kong kong/kong -n kong --values ./values.yaml
```
<a id="Quick_Test"></a>

## Quick Test: How to test an XML `calculator` Web Service without the plugins

<a id="Quick_Test_Kong_Gateway_online"></a>

### How to configure and test online `calculator` Web Service in Kong Gateway
1) Create a Kong Gateway Service named `calculator` with this URL: http://www.dneonline.com:80/calculator.asmx.
This simple backend Web Service adds or subtracts 2 numbers.

2) Create a Route on the `calculator` Service with the `path` value `/calculator`

3) Call the `calculator` through the Kong Gateway Route by using [httpie](https://httpie.io/) tool
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap:Body>
</soap:Envelope>'
```

The expected result is `12`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" ...>
  <soap:Body>
    <AddResponse xmlns="http://tempuri.org/">
      <AddResult>12</AddResult>
    </AddResponse>
  </soap:Body>
</soap:Envelope>
```

<a id="Quick_Test_Kong_Gateway_local_Docker"></a>

### How to configure and test local Docker `calculator` Docker Web Service in Kong Gateway
If you prefer to use the `calculator` Web Service deployed locally in Docker:
1) Create a `calculator` container
```shell
docker run --network=kong-net -d --name ws-soap-calulator --env X_SOAP_REGION=soap1 -p 8080:8080 jeromeguillaume/ws-soap-calculator
```
2) Create a Kong Gateway Service named `calculator` with this URL: http://ws-soap-calulator:8080/ws
3) Create a Route on the Service `calculator` with the `path` value `/calculator`
4) Call the `calculator` by seeing example in topic above (How to configure and test online `calculator` Web Service in Kong Gateway)

<a id="Quick_Test_KIC_online"></a>

### How to configure and test online `calculator` Web Service in Kong Ingress Controller (KIC)
1) Configure a Kubernetes `External Service` (to http://www.dneonline.com:80/calculator.asmx) with [kic/extService-Calculator-Ingress.yaml](kic/extService-Calculator-Ingress.yaml) and a related `Ingress` kind:
```sh
kubectl apply -f kic/extService-Calculator-Ingress.yaml
```
2) Call the `calculator` through the Kong Ingress. See example in topic above (How to configure and test online `calculator` Web Service in Kong Gateway). Replace `localhost:8000` by the `hostname:port` of the Kong gateway in Kurbenetes

<a id="Main_Example"></a>

## Main Example: How to test XML Handling plugins with `calculator`
Apply the following examples for testing all capabilities of both plugins. The examples (from Example #1 to Example #7) are related. So apply Example #1 first, then Example #2 (by keeping the configuration of Example #1), etc.

<a id="Main_Example_1"></a>

### Example #1: Request | `XSLT TRANSFORMATION - BEFORE XSD`: adding a Tag in XML request by using XSLT 

The plugin applies an XSLT Transformation on XML request **before** the XSD Validation.
In this example the XSLT **adds the value ```<intB>8</intB>```** which will not be present in the request.

Add `soap-xml-request-handling` plugin and configure the plugin with:
- `xsltRemoveEmptyNameSpace` disabled (for improving performance)
- `xsltTransformBefore` property with this XSLT definition:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:ns="http://tempuri.org/">
  <xsl:output method="xml" version="1.0" encoding="utf-8" omit-xml-declaration="no" indent="yes"/>
  <xsl:template match="node()|@*">
    <xsl:copy>
      <xsl:apply-templates select="node()|@*"/>
    </xsl:copy>
  </xsl:template>   
  <xsl:template match="//*[local-name()='intA']">
    <xsl:copy-of select="."/>
      <ns:intB>8</ns:intB>
  </xsl:template>
</xsl:stylesheet>
```
Use command defined at step #3, **remove `<intB>7</intB>`**, the expected result is no longer `12` but `13`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" ...>
  <soap:Body>
    <AddResponse xmlns="http://tempuri.org/">
      <AddResult>13</AddResult>
    </AddResponse>
  </soap:Body>
</soap:Envelope>
```

<a id="Main_Example_2"></a>

### Example #2: Request | `XSD VALIDATION`: calling incorrectly `calculator` and detecting issue on the Request with XSD schema
Calling incorrectly `calculator` and detecting issue in the Request with XSD schema. 
We call incorrectly the Service by injecting a SOAP error; the plugin detects it, sends an error message to the Consumer and Kong doesn't call the SOAP backend API.

Open `soap-xml-request-handling` plugin and configure the plugin with:
- `VerboseRequest` enabled
- `xsdApiSchema` property with this value:
```xml
<s:schema elementFormDefault="qualified" targetNamespace="http://tempuri.org/" xmlns:s="http://www.w3.org/2001/XMLSchema">
  <s:element name="Add">
    <s:complexType>
      <s:sequence>
        <s:element minOccurs="1" maxOccurs="1" name="intA" type="s:int" />
        <s:element minOccurs="1" maxOccurs="1" name="intB" type="s:int" />
      </s:sequence>
    </s:complexType>
  </s:element>
  <s:element name="Subtract">
    <s:complexType>
      <s:sequence>
        <s:element minOccurs="1" maxOccurs="1" name="intA" type="s:int" />
        <s:element minOccurs="1" maxOccurs="1" name="intB" type="s:int" />
      </s:sequence>
    </s:complexType>
  </s:element>
</s:schema>
```

Use command defined at step #3, **change** `<soap:Envelope>` by **`<soap:EnvelopeKong>`**  and **change** `</soap:Envelope>` by **`</soap:EnvelopeKong>`** => Kong says: 
```xml
HTTP/1.1 500 Internal Server Error
...
<faultstring>Request processing - XSD validation failed</faultstring>
<detail>
  <errorMessage>Error Node: EnvelopeKong, Error code: 1845, Line: 2, Message: Element '{http://schemas.xmlsoap.org/soap/envelope/}EnvelopeKong': No matching global declaration available for the validation root.</errorMessage>
<detail/>
</soap:Fault>
```
Use command defined at step #3, **remove ```<intA>5</intA>```** => there is an error because the ```<intA>``` tag has the ```minOccurs="1"``` XSD property and Kong says: 
```xml
HTTP/1.1 500 Internal Server Error
...
<faultstring>Request processing - XSD validation failed</faultstring>
<detail>
  <errorMessage>Error Node: Add, Error code: 1871, Line: 1, Message: Element '{http://tempuri.org/}Add': Missing child element(s). Expected is ( {http://tempuri.org/}intA ).</errorMessage>
<detail/>
```

<a id="Main_Example_3"></a>

### Example #3: Request | `XSLT TRANSFORMATION - AFTER XSD`:  renaming a Tag in XML request by using XSLT
The plugin applies an XSLT Transformation on XML request **after** the XSD Validation.
In this example we **change the Tag name from `<Subtract>...</Subtract>`** (present in the request) **to `<Add>...</Add>`**.

**Without XSLT**: Use command defined at step #3, rename the Tag `<Add>...</Add>`, to `<Subtract>...</Subtract>`, remove `<b>7</b>`, so the new command is:
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Subtract xmlns="http://tempuri.org/">
      <intA>5</intA>
    </Subtract>
  </soap:Body>
</soap:Envelope>'
```

The expected result is `-3`
```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" ...>
  <soap:Body>
    <SubtractResponse xmlns="http://tempuri.org/">
      <SubtractResult>-3</SubtractResult>
    </SubtractResponse>
  </soap:Body>
</soap:Envelope>
```

Open `soap-xml-request-handling` plugin and configure the plugin with:
- `xsltTransformAfter` property with this XSLT definition:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:output method="xml" version="1.0" encoding="utf-8" omit-xml-declaration="no" indent="yes"/>
  <xsl:template match="node()|@*">
    <xsl:copy>
      <xsl:apply-templates select="node()|@*"/>
    </xsl:copy>
  </xsl:template>   
  <xsl:template match="//*[local-name()='Subtract']">
    <Add xmlns="http://tempuri.org/"><xsl:apply-templates select="@*|node()" /></Add>
  </xsl:template>
</xsl:stylesheet>
```
**With XSLT**: Use previous command, the expected result is `13`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" ...>
  <soap:Body>
    <AddResponse xmlns="http://tempuri.org/">
      <AddResult>13</AddResult>
    </AddResponse>
  </soap:Body>
</soap:Envelope>
```

<a id="Main_Example_4"></a>

### Example #4: Request | `ROUTING BY XPATH`: change the Route of the request to a different hostname and path depending of XPath condition
The plugin executes an XPath expression and compares it to a Condition value. If this is the right Condition value, the plugin changes the host and the path of the Route. The plugin executes all the XPath expressions until the condition is satisfied. If no condition is satisfied the plugin keeps the original Route.

This example uses a new backend Web Service (https://calculator.apim.eu:443/ws), which provides the same capabilities as `calculator` Service (http://www.dneonline.com) defined at step #1. 

Add a Kong `Upstream` named `calculator.apim.eu` and defines a `target` with `calculator.apim.eu:443` value. 

Open `soap-xml-request-handling` plugin and configure it with:
- `RouteXPathRegisterNs` leave the default value and add `tempuri_kong,http://tempuri.org/`
- `RouteXPathTargets` add a new (target) item for SOAP 1.1 with:
  - `URL` property with the value `https://calculator.apim.eu:443/ws`
  - `XPath` property with the value `/soap:Envelope/soap:Body/*[local-name() = 'Add']/*[local-name() = 'intA']` or `/soap:Envelope/soap:Body/tempuri_kong:Add/tempuri_kong:intA`
  - `XPathCondition` property with the value `5`
- optional: `RouteXPathTargets` add a new (target) item for SOAP 1.2 with:
  - `URL` property with the value `https://calculator.apim.eu:443/ws`
  - `XPath` property with the value `/soap12:Envelope/soap12:Body/*[local-name() = 'Add']/*[local-name() = 'intA']` or `/soap12:Envelope/soap12:Body/tempuri_kong:Add/tempuri_kong:intA`
  - `XPathCondition` property with the value `5`

Use command defined at Example #3, the expected result is `13`. Pay attention to the `X-SOAP-Region` (http header in the response) added by `calculator.apim.eu`
```xml
HTTP/1.1 200 
X-SOAP-Region: soap1.apim.eu
...
<?xml version="1.0" encoding="utf-8" ?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Body>
    <AddResponse xmlns="http://tempuri.org/">
      <AddResult>13</AddResult>
    </AddResponse>
  </soap:Body>
</soap:Envelope>
```
For testing purposes only: one can play with the `RouteToPath` to raise a 503 error by temporarily replacing `calculator.apim.eu` by `calculator.apim.eu.WXYZ`

<a id="Main_Example_5"></a>

### Example #5: Response | `XSLT TRANSFORMATION - BEFORE XSD`: changing a Tag name in XML response by using XSLT
The plugin applies an XSLT Transformation on XML response **before** the XSD Validation.
In this example the XSLT **changes the Tag names**:
-  from `<AddResult>...</AddResult>` (present in the response) to **`<KongResult>...</KongResult>`**

Add `soap-xml-response-handling` plugin and configure the plugin with:
- `VerboseResponse` enabled
- `xsltRemoveEmptyNameSpace` disabled (for improving performance)
- `xsltTransformBefore` property with this XSLT definition:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:ns="http://tempuri.org/">
  <xsl:output method="xml" version="1.0" encoding="utf-8" omit-xml-declaration="no" indent="yes"/>
  <xsl:template match="@*|node()">
    <xsl:copy>
      <xsl:apply-templates select="@*|node()" />
    </xsl:copy>
  </xsl:template>
  <xsl:template match="//*[local-name()='AddResponse']">
  	<AddResponse xmlns="http://tempuri.org/" xmlns:ns="http://tempuri.org/"><xsl:apply-templates select="@*|node()" /></AddResponse>
  </xsl:template>
  <xsl:template match="//*[local-name()='AddResult']">
    <ns:KongResult><xsl:apply-templates select="@*|node()" /></ns:KongResult>
  </xsl:template>
</xsl:stylesheet>
```
Use command defined at Example #3, the expected result is `<KongResult>13</KongResult>`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope
	xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
	xmlns:xsd="http://www.w3.org/2001/XMLSchema"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	<soap:Body>
		<AddResponse xmlns="http://tempuri.org/" xmlns:ns="http://tempuri.org/">
			<ns:KongResult>13</ns:KongResult>
		</AddResponse>
	</soap:Body>
</soap:Envelope>
```

<a id="Main_Example_6"></a>

### Example #6: Response | `XSD VALIDATION`: checking validity of XML response with its XSD schema
Open `soap-xml-response-handling` plugin and configure the plugin with:
- `xsdApiSchema` property with this value:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="http://tempuri.org/" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="AddResponse" type="tem:AddResponseType" xmlns:tem="http://tempuri.org/"/>
  <xs:complexType name="AddResponseType">
    <xs:sequence>
      <xs:element type="xs:string" name="KongResult"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>
```
For testing purposes only: one can play with the XSD schema to raise an error by temporarily replacing `KongResult` by `KongResult2`

<a id="Main_Example_7"></a>

### Example #7: Response | `XSLT TRANSFORMATION - AFTER XSD`:  transforming the SOAP response to an XML response
In this example the XSLT removes all <soap> tags and **converts the response from SOAP to XML**.

Open `soap-xml-response-handling` plugin and configure the plugin with:
- `xsltTransformAfter` property with this value:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" exclude-result-prefixes="soapenv">
  <xsl:output method="xml" version="1.0" encoding="utf-8" omit-xml-declaration="no" indent="yes"/>
  <!-- remove all elements in the soapenv namespace -->
  <xsl:template match="soapenv:*">
    <xsl:apply-templates select="node()"/>
  </xsl:template>
  <!-- for the remaining elements (i.e. elements in the default namespace) ... -->
  <xsl:template match="*">
      <!-- ... create a new element with similar name in no-namespace -->
      <xsl:element name="{local-name()}">
          <xsl:apply-templates select="@*|node()"/>
      </xsl:element>
  </xsl:template>
  <!-- convert attributes to elements -->
  <xsl:template match="@*">
      <xsl:element name="{local-name()}">
          <xsl:value-of select="." />
      </xsl:element>
  </xsl:template>
</xsl:stylesheet>
```
Use command defined at Example #3, the expected result is:
```xml
<?xml version="1.0" encoding="utf-8"?>
<addResponse>
  <KongResult>13</KongResult>
</addResponse>
```
---

<a id="Miscellaneous_examples"></a>

## Miscellaneous examples

<a id="Miscellaneous_example_A"></a>

### Example (A): Response | Use a SOAP/XML WebService with a `Content-Encondig: gzip`
With `Content-Encondig: gzip` the SOAP/XML Response body is zipped. So the `soap-xml-response-handling` has to unzip the SOAP/XML Response body, applies XSD and XSLT handling and re-zips the SOAP/XML Response body.

In this example the XSLT converts the response from SOAP to XML

1) Create a new Kong Service named `apim.eu.calculator` with this URL: https://calculator.apim.eu:443/ws, which provides the `gzip` support and the same capabilities as `calculator` Service (http://www.dneonline.com) defined at step #1

2) Create a Route on the Service `apim.eu.calculator` with the `path` value `/apim.eu.calculator`

3) Add `soap-xml-response-handling` plugin and configure the plugin with:
- `xsltTransformAfter` property with this XSLT definition:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" exclude-result-prefixes="soapenv">
  <xsl:output method="xml" version="1.0" encoding="utf-8" omit-xml-declaration="no" indent="yes"/>
  <!-- remove all elements in the soapenv namespace -->
  <xsl:template match="soapenv:*">
    <xsl:apply-templates select="node()"/>
  </xsl:template>
  <!-- for the remaining elements (i.e. elements in the default namespace) ... -->
  <xsl:template match="*">
      <!-- ... create a new element with similar name in no-namespace -->
      <xsl:element name="{local-name()}">
          <xsl:apply-templates select="@*|node()"/>
      </xsl:element>
  </xsl:template>
  <!-- convert attributes to elements -->
  <xsl:template match="@*">
      <xsl:element name="{local-name()}">
          <xsl:value-of select="." />
      </xsl:element>
  </xsl:template>
</xsl:stylesheet>
```
4) Call the `apim.eu.calculator` through the Kong Gateway Route by using [httpie](https://httpie.io/) tool
```
http POST http://localhost:8000/apim.eu.calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Multiply xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Multiply>
  </soap:Body>
</soap:Envelope>'
```

The expected result is zipped with `Content-Encoding: gzip` header and we get an XML response (without SOAP tags)
```xml
...
HTTP/1.1 200 OK
Content-Encoding: gzip
...
<?xml version="1.0" encoding="utf-8"?>
<MultiplyResponse>
  <MultiplyResult>35</MultiplyResult>
</MultiplyResponse>
```

<a id="Miscellaneous_example_B"></a>

### Example (B): Request and Response | `WSDL VALIDATION`: use a WSDL definition, which imports XSD schemas from an external entity FILE (Example: `/usr/local/my.wsdl`)
Correctly call `calculator`. The XSD schema of SOAP and WSDL of API content is read from the Kong file system

0) Place the following files on the Kong Gateway file system. Feel free to adapt the directory name:
  - [`/kong-plugin/spec/fixtures/calculator/2_6_soap11.xsd`](/spec/fixtures/calculator/2_6_soap11.xsd)
  - [`/kong-plugin/spec/fixtures/calculator/2_6_WSDL11_soap12_file_import.wsdl`](/spec/fixtures/calculator/2_6_WSDL11_soap12_file_import.wsdl)
  - The WSDL imports 2 XSDs that need to be put on the filse system:
    - [`/kong-plugin/spec/fixtures/calculator/2_6_Add_XSD.xsd`](/spec/fixtures/calculator/2_6_Add_XSD.xsd)
    - [`/kong-plugin/spec/fixtures/calculator/2_6_Subtract_XSD.xsd`](/spec/fixtures/calculator/2_6_Subtract_XSD.xsd)
  
1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins 

2) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `VerboseRequest` enabled
- `filePathPrefix` property with this value: `/kong-plugin/spec/fixtures/calculator`
- `xsdSoapSchema` property with this value: `2_6_soap11.xsd`
- `xsdApiSchema`  property with this value: `2_6_WSDL11_soap12_file_import.wsdl`

3) Add `soap-xml-response-handling` plugin to `calculator` and configure the plugin with:
- `VerboseResponse` enabled
- `filePathPrefix` property with this value: `/kong-plugin/spec/fixtures/calculator`
- `xsdSoapSchema` property with this value: `2_6_soap11.xsd`
- `xsdApiSchema`  property with this value: `2_6_WSDL11_soap12_file_import.wsdl`

4) Call the `calculator` through the Kong Gateway Route
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap:Body>
</soap:Envelope>'
```

The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```

<a id="Miscellaneous_example_C1"></a>

### Example (C1): Request | `WSDL VALIDATION`: use a WSDL definition, which imports an XSD schema from the plugin configuration (no download)
Call incorrectly `calculator` and detect issue in the Request with a WSDL definition. The XSD schema content is configured in the plugin itself and it isn't downloaded from an external entity. 
1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins 

2) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `VerboseRequest` enabled
- `xsdApiSchema` property with this `WSDL` value:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<wsdl:definitions xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
                  xmlns:tns="http://tempuri.org/"
                  xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
                  xmlns:xsd="http://www.w3.org/2001/XMLSchema"
                  name="Tempuri.org"
                  targetNamespace="http://tempuri.org/">
  <wsdl:documentation>Tempuri.org - Add and Subtract calculation
  </wsdl:documentation>
  <wsdl:types>
    <!-- XSD schema for the Request and the Response -->
      <xsd:schema
        xmlns:tns="http://schemas.xmlsoap.org/soap/envelope/"
        targetNamespace="http://schemas.xmlsoap.org/soap/envelope/"
        attributeFormDefault="qualified"
        elementFormDefault="qualified">
      <xsd:import namespace="http://tempuri.org/" schemaLocation="http://localhost:8000/tempuri.org.request-response.xsd"/>
    </xsd:schema>
  </wsdl:types>
</wsdl:definitions>
```
- `xsdApiSchemaInclude` property with this value:
  - key: `http://localhost:8000/tempuri.org.request-response.xsd`
  - value: 
```xml
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="http://tempuri.org/" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Add" type="tem:AddType" xmlns:tem="http://tempuri.org/"/>
  <xs:complexType name="AddType">
    <xs:sequence>
      <xs:element type="xs:integer" name="intA" minOccurs="1"/>
      <xs:element type="xs:integer" name="intB" minOccurs="1"/>
    </xs:sequence>
  </xs:complexType>
  <xs:element name="AddResponse" type="tem:AddResponseType" xmlns:tem="http://tempuri.org/"/>
  <xs:complexType name="AddResponseType">
    <xs:sequence>
      <xs:element type="xs:string" name="AddResult"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>
```
  - Note: `xsdApiSchemaInclude` is type of `map`. You can add all the `XSD` entries required. There is no limit of XSD files.

3) Call the `calculator` through the Kong Gateway Route. Use command defined at step #4 of Example (B)

<a id="Miscellaneous_example_C2"></a>

### Example (C2): Request | `WSDL VALIDATION`: use a WSDL definition, which imports an XSD schema from the plugin configuration (no download) for Kong Ingress Controller (KIC)
1) If it’s not done yet, create the Kubernetes External Service and the related Ingress kind (see topic: `How to configure and test calculator Web Service in Kong Ingress Controller (KIC)`)
2) Create the Kubernetes `KongPlugin` of `soap-xml-request-handling`. The yaml file ([kic/kongPlugin-SOAP-XML-request.yaml](kic/kongPlugin-SOAP-XML-request.yaml)) is already configured in regards of `example #10-a`: `wsdl` in `xsdApiSchema` and `XSD` import in `xsdApiSchemaInclude`
```sh
kubectl apply -f kic/kongPlugin-SOAP-XML-request.yaml
```
3) Annotate the Ingress with `KongPlugin`
```sh
kubectl annotate ingress calculator-ingress konghq.com/plugins=calculator-soap-xml-request-handling
```
4) Call the `calculator` through the Kong Ingress. Use command defined at step #4 of Example (B). Replace `localhost:8000` by the `hostname:port` of the Kong gateway in Kurbenetes

<a id="Miscellaneous_example_D"></a>

### Example (D): Request | `WSDL VALIDATION`: use a WSDL definition, which imports an XSD schema from an external entity URL (i.e.: http(s)://)
Correctly call `calculator` and detect issue in the Request with a WSDL definition. The XSD schema content is not configured in the plugin itself but it's downloaded from an external entity. 
In this example we use the Kong Gateway itself to serve the XSD schema (through the WSDL definition), see the import in `wsdl`
```xml
<xsd:import namespace="http://tempuri.org/" schemaLocation="http://localhost:8000/tempuri.org.request-response.xsd"/>
```

1) Create a Kong Route named `tempuri.org.request-response.xsd` with the `path` value `/tempuri.org.request-response.xsd`

2) Add `Request Termination` plugin to this Route and configure the plugin with:
- `body` property with this `XSD` value:
```xml
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="http://tempuri.org/" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Add" type="tem:AddType" xmlns:tem="http://tempuri.org/"/>
  <xs:complexType name="AddType">
    <xs:sequence>
      <xs:element type="xs:integer" name="intA" minOccurs="1"/>
      <xs:element type="xs:integer" name="intB" minOccurs="1"/>
    </xs:sequence>
  </xs:complexType>
  <xs:element name="AddResponse" type="tem:AddResponseType" xmlns:tem="http://tempuri.org/"/>
  <xs:complexType name="AddResponseType">
    <xs:sequence>
      <xs:element type="xs:string" name="AddResult"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>
```
- `content_type` property with the value `text/xml`
- `status_code` property with the value `200`

3) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins 

4) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `ExternalEntityLoader_CacheTTL` property with the value `3600` seconds
- `VerboseRequest` enabled
- `xsdApiSchema` property with this `WSDL` value:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<wsdl:definitions xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
                  xmlns:tns="http://tempuri.org/"
                  xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
                  xmlns:xsd="http://www.w3.org/2001/XMLSchema"
                  name="Tempuri.org"
                  targetNamespace="http://tempuri.org/">
  <wsdl:documentation>Tempuri.org - Add and Subtract calculation
  </wsdl:documentation>
  <wsdl:types>
    <!-- XSD schema for the Request and the Response -->
      <xsd:schema
        xmlns:tns="http://schemas.xmlsoap.org/soap/envelope/"
        targetNamespace="http://schemas.xmlsoap.org/soap/envelope/"
        attributeFormDefault="qualified"
        elementFormDefault="qualified">
      <xsd:import namespace="http://tempuri.org/" schemaLocation="http://localhost:8000/tempuri.org.request-response.xsd"/>
    </xsd:schema>
  </wsdl:types>
</wsdl:definitions>
```

5) check prerequisite: **have at least 2 Nginx worker processes** because the External Entity loader uses the `socket.http` library which is a blocking library.
```
KONG_NGINX_WORKER_PROCESSES=2
```
Note: 
  - The non-blocking `resty.http` library cannot be used because it raises a conflict issue with `libxml2`: `attempt to yield across C-call boundary` 
  - To avoid this limitation please enable the experimental `ExternalEntityLoader_Async` property (which uses `resty.http`) or use `config.xsdApiSchemaInclude` and `config.xsdSoapSchemaInclude` and `config.xsdSoap12SchemaInclude`

6) Call the `calculator` through the Kong Gateway Route
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap:Body>
</soap:Envelope>'
```

The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```
Use previous command defined, **remove ```<intA>5</intA>```** => there is an error because the ```<intA>``` tag has the ```minOccurs="1"``` XSD property and Kong says: 
```xml
HTTP/1.1 500 Internal Server Error
...
<faultstring>Request processing - XSD validation failed</faultstring>
<detail>
   <errorMessage>Error Node: intB, Error code: 1871, Line: 5, Message: Element '{http://tempuri.org/}intB': This element is not expected. Expected is ( {http://tempuri.org/}intA ). </errorMessage>
<detail/>
```

<a id="Miscellaneous_example_E"></a>

### Example (E): Request | Use a WSDL definition, which imports XSD schemas without `schemaLocation`
Correctly call `calculator`. Validate the request with a WSDL that imports XSDs without `schemaLocation` attribute. As the WSDL expects `<ns_param_calc_c:intC>` and `<ns_param_calc_d:intD>` and `<ns_param_calc_e:intE>` that `calculator` doesn't know, an XSLT is used to remvove them. The `<ns_param_calc_*>` are imported without `schemaLocation`

1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins
2) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `VerboseRequest` enabled
- `wsdlApiSchemaForceSchemaLocation` enabled
- `xsdApiSchema` property with this `WSDL` value: [request-response-import-without-schemaLocation.wsdl](/_tmp.dneonline.com/dneonline.com.request-response-import-without-schemaLocation.wsdl)
- `xsltTransformAfter` property with this `XSLT` value:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:output version="1.0" method="xml" encoding="utf-8" omit-xml-declaration="no"/>
  <xsl:template match="node()|@*">
    <xsl:copy>
      <xsl:apply-templates select="node()|@*"/>
    </xsl:copy>
  </xsl:template> 

  <!-- Remove paramCalc:IntC, intD, intE parameters -->
  <xsl:template match="//*[local-name()='intC']"/>
  <xsl:template match="//*[local-name()='intD']"/>
  <xsl:template match="//*[local-name()='intE']"/>
</xsl:stylesheet>
```
4) Call the `calculator` through the Kong Gateway Route
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
xmlns:ns_param_calc_c="http://tempuri.org/paramCalcIntC/"  
xmlns:ns_param_calc_d="http://tempuri.org/paramCalcIntD/" 
xmlns:ns_param_calc_e="http://tempuri.org/paramCalcIntE/" 
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
      <ns_param_calc_c:intC>1</ns_param_calc_c:intC>
      <ns_param_calc_d:intD>2</ns_param_calc_d:intD>
      <ns_param_calc_e:intE>3</ns_param_calc_e:intE>
    </Add>
  </soap:Body>
</soap:Envelope>'
```

The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```

<a id="Miscellaneous_example_F"></a>

### Example (F): Request | Use a WSDL definition, which imports other WSDL definitions with `location` atrribute
Correctly call `calculator`. Validate the request with a WSDL that imports other WSDL definitions with the `<wsdl:import>` tag and its `location` attribute

1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins
2) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `VerboseRequest` enabled
- `wsdlApiRecursiveWsdlImport` enabled
- `xsdApiSchema` property with this `WSDL` value:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<wsdl:definitions xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
                  xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
                  xmlns:bind="http://tempuri.org/bind"                  
                  name="calculator"
                  targetNamespace="http://tempuri.org/">
  
  <wsdl:import location="calculator_BIND.wsdl" namespace="http://tempuri.org/bind"/>
  
  <wsdl:service name="Calculator">
    <wsdl:port name="CalculatorPort" binding="bind:CalculatorBinding">
      <soap:address location="http://tempuri.org/" />
    </wsdl:port>
  </wsdl:service>

</wsdl:definitions>
```
- `xsdApiSchemaInclude` property with these values:
  - key: `calculator_BIND.wsdl`
  - value: get the value from [calculator_BIND.wsdl](/_tmp.tempuri.org/calculator_BIND.wsdl)
  - key: `calculator_DEFINITION.wsdl`
  - value: get the value from [calculator_DEFINITION.wsdl](/_tmp.tempuri.org/calculator_DEFINITION.wsdl)
  - key: `calculator.request.xsd`
  - value: get the value from [calculator.request.xsd](/_tmp.tempuri.org/calculator.request.xsd)

3) Call the `calculator` through the Kong Gateway Route
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap:Body>
</soap:Envelope>'
```

The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```

<a id="Miscellaneous_example_G"></a>

### Example (G): Request and Response | `XSLT 3.0 TRANSFORMATION` for JSON<->XML with the `saxon` library
See [SAXON.md](SAXON.md)
- Request and Response | `XSLT 3.0 TRANSFORMATION`: JSON (client) to SOAP/XML (server): [here](SAXON.md#example-a-request-and-response--xslt-30-transformation-json-client-to-soapxml-server)
- Request and Response | `XSLT 3.0 TRANSFORMATION`: XML (client) to JSON (server): [here](SAXON.md#example-b-request-and-response--xslt-30-transformation-xml-client-to-json-server)

<a id="Miscellaneous_example_H"></a>

### Example (H): Request and Response | `SOAP 1.2` (and `SOAP 1.1`) `XSD VALIDATION`: Use a `SOAP 1.2` `XSD` definition and the `calculator` API `XSD` definition
Correctly call `calculator` by using a `SOAP 1.2` enveloppe. The `SOAP 1.2` XSD imports `http://www.w3.org/2001/xml.xsd` schema. This XSD schema content is configured in the plugin itself and it isn't downloaded from an external entity
1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins

2) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `VerboseRequest` enabled
- `xsdSoap12Schema` property with this value: [www.w3.org/2003/05/soap-envelope.xsd](./_tmp.w3.org/www.w3.org|2003|05|soap-envelope.xsd)
- `xsdSoap12SchemaInclude` property with this value:
  - key: `http://www.w3.org/2001/xml.xsd`
  - value: see value in [http://www.w3.org/2001/xml.xsd](_tmp.w3.org/www.w3.org|2001|xml.xsd)
- `xsdApiSchema` property with this `XSD` value:
```xml
<s:schema elementFormDefault="qualified" targetNamespace="http://tempuri.org/" xmlns:s="http://www.w3.org/2001/XMLSchema">
  <s:element name="Add">
    <s:complexType>
      <s:sequence>
        <s:element minOccurs="1" maxOccurs="1" name="intA" type="s:int" />
        <s:element minOccurs="1" maxOccurs="1" name="intB" type="s:int" />
      </s:sequence>
    </s:complexType>
  </s:element>
</s:schema>
```
3) Add `soap-xml-response-handling` plugin to `calculator` and configure the plugin with:
- `VerboseResponse` enabled
- `xsdSoap12Schema` property:  replace the default value by [www.w3.org/2003/05/soap-envelope.xsd](./_tmp.w3.org/www.w3.org|2003|05|soap-envelope.xsd)
- `xsdSoap12SchemaInclude` property with this value:
  - key: `http://www.w3.org/2001/xml.xsd`
  - value: see value in [http://www.w3.org/2001/xml.xsd](_tmp.w3.org/www.w3.org|2001|xml.xsd)
- `xsdApiSchema` property with this `XSD` value:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="http://tempuri.org/" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="AddResponse" type="tem:AddResponseType" xmlns:tem="http://tempuri.org/"/>
  <xs:complexType name="AddResponseType">
    <xs:sequence>
      <xs:element type="xs:string" name="AddResult"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>
```

4) Call the `calculator` through the Kong Gateway Route by using a SOAP 1.2 envelope
```
http POST http://localhost:8000/calculator \
Content-Type:'application/soap+xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap12:Envelope xmlns:soap12="http://www.w3.org/2003/05/soap-envelope">
  <soap12:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap12:Body>
</soap12:Envelope>'
```

The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```

5) Try the configuration by using a SOAP 1.1 envelope. As `xsdSoapSchema` is predefined with SOAP 1.1 there is need to change the configuration
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap:Body>
</soap:Envelope>'
```

The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```
<a id="Miscellaneous_example_I"></a>

### Example (I): Request | `WSDL VALIDATION`: Validate the `SOAPAction` Http header
Correctly call `calculator` by setting the expected `SOAPAction` Http header. The header name depends of the SOAP version:
- SOAP 1.1: `SOAPAction` Http header
- SOAP 1.2: `action` in `Content-Type` Http header

The WSDL v1.1 and WSDL v2.0 differ in how they define the `SOAPAction`:
- WSDL 1.1: `soapAction` attribute
- WSDL 2.0: `Action` attribute

#### For WSDL 1.1 | SOAP 1.1:
1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins

2) Change the URL of `calculator` Gateway Service: https://calculator.apim.eu:443/ws

3) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `SOAPAction_Header` property with the value `yes`
- `VerboseRequest` enabled
- `xsdApiSchema` property with this `WSDL 1.1` value: [dneonline.com.wsdl (v1.1)](/_tmp.dneonline.com/dneonline.com.binding_soap1.1_soap1.2.wsdl)

4) Call the `calculator` through the Kong Gateway Route. As the `Àdd` operation name is requested (see `soapActionRequired="true"` in WSDL), the `SOAPAction` has the `http://tempuri.org/Add` value as defined in the WSDL
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
SOAPAction:"http://tempuri.org/Add" \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap:Body>
</soap:Envelope>'
```

The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```
5) If the `SOAPAction` is not set correctly regarding the `WSDL`, the plugin detects it and sends an error message
- Use previous command defined, **remove ```SOAPAction```** and Kong says: 
```xml
HTTP/1.1 500 Internal Server Error
...
<faultstring>Request processing - XSD validation failed</faultstring>
<detail>
   <errorMessage>Validation of 'SOAPAction' header: The 'SOAPAction' header is not set but according to the WSDL this value is 'Required'</errorMessage>
</detail>
```
- Use previous command defined, **set ```SOAPAction:"http://tempuri.org/Subtract"```** and Kong says: 
```xml
HTTP/1.1 500 Internal Server Error
...
<faultstring>Request processing - XSD validation failed</faultstring>
<detail>
   <errorMessage>Validation of 'SOAPAction' header: The Operation Name found in 'soap:Body' is 'Add'. According to the WSDL the 'SOAPAction' should be 'http://tempuri.org/Add' and not 'http://tempuri.org/Subtract'</errorMessage>
</detail>
```

6) If the `SOAPAction` is not set but there is `soapActionRequired="false"` (in the WSDL) for `Subtract` operation, the plugin allows the request
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Subtract xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Subtract>
  </soap:Body>
</soap:Envelope>'
```
The expected result is: 
```xml
...
<SubtractResult>-2</SubtractResult>
...
```

#### For WSDL 1.1 | SOAP 1.2:
1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins

2) Change the URL of `calculator` GW Service: https://calculator.apim.eu:443/ws

3) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `SOAPAction_Header` property with the value `yes`
- `VerboseRequest` enabled
- `xsdApiSchema` property with this `WSDL 1.1` value: [dneonline.com.wsdl (v1.1)](/_tmp.dneonline.com/dneonline.com.binding_soap1.1_soap1.2.wsdl)
- `xsdSoap12Schema` property: replace the default value by [www.w3.org/2003/05/soap-envelope.xsd](./_tmp.w3.org/www.w3.org|2003|05|soap-envelope.xsd)
- `xsdSoap12SchemaInclude` property with this value:
  - key: `http://www.w3.org/2001/xml.xsd`
  - value: see value in [http://www.w3.org/2001/xml.xsd](_tmp.w3.org/www.w3.org|2001|xml.xsd)

4) Call the `calculator` through the Kong Gateway Route. As the `Àdd` operation name is requested (see `soapActionRequired="true"` in WSDL), the `action` has the `http://tempuri.org/Add` value as defined in the WSDL
```
http POST http://localhost:8000/calculator \
Content-Type:'application/soap+xml; charset=utf-8; action="http://tempuri.org/Add"' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap12:Envelope xmlns:soap12="http://www.w3.org/2003/05/soap-envelope">
  <soap12:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap12:Body>
</soap12:Envelope>'
```
The expected result is: 
```xml
...
<AddResult>12</AddResult>
...
```

#### For WSDL 2.0 | SOAP 1.1:
Follow the steps defined for WSDL 1.1 | SOAP 1.1 and specifically configure the plugin with: 
- `xsdApiSchema` property with this `WSDL 2.0` value: [dneonline.com.wsdl (v2.0)](/_tmp.dneonline.com/dneonline.com.wsdlv2_defaultNS_xsd_NSPrefix.wsdl)

##### Add operation
Call the `Add` operation with a SOAP 1.1 envelope and `SOAPAction:"http://tempuri.org/Add"` as there is a defined value for the `Action` attribute

##### Subtract operation
Call the `Subtract` operation with a SOAP 1.1 envelope and `SOAPAction:"http://tempuri.org/SubtractInterface/SubtractRequest"` as there is not defined value for the `Action` attribute. So the default action pattern is used as defined by the [W3C](https://www.w3.org/TR/2007/REC-ws-addr-metadata-20070904/#defactionwsdl20)

#### For WSDL 2.0 | SOAP 1.2:
Follow the steps defined for WSDL 1.1 | SOAP 1.2 and specifically configure the plugin with: 
- `xsdApiSchema` property with this `WSDL 2.0` value: [dneonline.com.wsdl (v2.0)](/_tmp.dneonline.com/dneonline.com.wsdlv2_defaultNS_xsd_NSPrefix.wsdl)

##### Add operation
Call the `Add` operation with a SOAP 1.2 envelope and `Content-Type:'application/soap+xml; charset=utf-8; action="http://tempuri.org/Add"'` as there is a defined value for the `Action` attribute

##### Subtract operation
Call the `Subtract` operation with a SOAP 1.2 envelope `Content-Type:'application/soap+xml; charset=utf-8; action="http://tempuri.org/SubtractInterface/SubtractRequest"'` as there is not defined value for the `Action` attribute. So the default action pattern is used as defined by the [W3C](https://www.w3.org/TR/2007/REC-ws-addr-metadata-20070904/#defactionwsdl20)

<a id="Miscellaneous_example_J"></a>

### Example (J): Request | `XSLT TRANSFORMATION` with Parameters applied by the `libxslt` (or `saxon`) library
The plugin applies an XSLT Transformation on XML request by using `<xsl:param>` defined in the plugin `config`. The transformations are:
- `<intA>` value transformed to `1111`
- `<intB>` value transformed to `3333`
- `<Username>` value transformed to `KongUser` referenced in a Vault `{vault://env/soap-username}`
- `<Password>` value transformed to `KongP@sswOrd!` referenced in a Vault `{vault://env/soap-password}`
0) Add the following environment variables at the Kong Linux level, for instance for a Docker Compose deployment (see [docker-compose.yml](docker-compose.yml)):
```sh
-e "SOAP_USERNAME=KongUser" \
-e "SOAP_PASSWORD=KongP@sswOrd!" \
-e "KONG_LOG_LEVEL=debug" \
```
Restart the Kong node and pay attention to the `KONG_LOG_LEVEL=debug` as it will be useful later
1) Create 2 x Vault environment variables
- Go on `Vaults`
- Create the 1st Vault with:
  - `Environment Variables` selected
  - `Environment Variable Prefix` with `env` value
  - `Prefix` with `soap-username` value
- Create the 2nd Vault with:
  - `Environment Variables` selected
  - `Environment Variable Prefix` with `env` value
  - `Prefix` with `soap-password` value
2) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins 
3) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `VerboseRequest` enabled
- `xsltLibrary` property with `libxslt` or `saxon` value
- `xsltTransformBefore` property with this XSLT definition:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
   <xsl:param name="intA_param" select="1"/>
   <xsl:param name="intB_param" select="2"/>
   <xsl:param name="SOAP_USERNAME" select="MyUser"/>
   <xsl:param name="SOAP_PASSWORD" select="MyPassword"/>
  <xsl:output version="1.0" method="xml" encoding="utf-8" omit-xml-declaration="no"/>
  <xsl:template match="node()|@*">
    <xsl:copy>
      <xsl:apply-templates select="node()|@*"/>
    </xsl:copy>
  </xsl:template>   
  <xsl:template match="//*[local-name()='Username']">
      <Username><xsl:value-of select="$SOAP_USERNAME"/></Username>
  </xsl:template>
  <xsl:template match="//*[local-name()='Password']">
      <Password><xsl:value-of select="$SOAP_PASSWORD"/></Password>
  </xsl:template>
  <xsl:template match="//*[local-name()='intA']">
      <intA><xsl:value-of select="$intA_param"/></intA>
  </xsl:template>
  <xsl:template match="//*[local-name()='intB']">
      <intB><xsl:value-of select="$intB_param"/></intB>
  </xsl:template>
</xsl:stylesheet>
```
- `XsltParams` property with these values:
  - key: `intA_param`
  - value: `1111`
  - key: `intB_param`
  - value: `3333`
  - key: `SOAP_USERNAME`
  - value: `{vault://env/soap-username}`
  - key: `SOAP_PASSWORD`
  - value: `{vault://env/soap-password}`
4) Call the `calculator` through the Kong Gateway Route
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soapenv:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
  <soapenv:Header xmlns:auth="http://wwww.example.com">
    <auth:Authentication xmlns:auth="http://example.com/auth">
      <Username>**TO_BE_CHANGED**</Username>
      <Password>**TO_BE_CHANGED**</Password>
    </auth:Authentication>
  </soapenv:Header>
  <soapenv:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soapenv:Body>
</soapenv:Envelope>'
```
The expected result is no longer `12` but `4444`:
```xml
...
<AddResult>4444</AddResult>
...
```
As the `calculator` service doesn't check the `<Username>` and `<Password>` values open the Kong Log and look for `XSLT transformation, END` debug and see the transformation applied by using the Vault referenced values.
The expected result is:
- `<Username>` value is transformed to `KongUser` referenced in the Vault
- `<Password>` value is transformed to `KongP@sswOrd!` referenced in the Vault
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soapenv:Header xmlns:auth="http://wwww.example.com">
    <auth:Authentication xmlns:auth="http://example.com/auth">
      <Username>KongUser</Username>
      <Password>KongP@sswOrd!</Password>
    </auth:Authentication>
  </soapenv:Header>
  <soapenv:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>1111</intA>
      <intB>3333</intB>
    </Add>
  </soapenv:Body>
</soapenv:Envelope>
```

<a id="Miscellaneous_example_K"></a>

### Example (K): Request | Customize the HTTP status code and the SOAP Fault by applying an `XSLT TRANSFORMATION`
Incorrectly call `calculator`. Customize the Http status code and the SOAP Fault.

1) 'Reset' the configuration of `calculator`: remove the `soap-xml-request-handling` and `soap-xml-response-handling` plugins 

2) Add `soap-xml-request-handling` plugin to `calculator` and configure the plugin with:
- `VerboseRequest` enabled
- `customFaultCode` property with the value `501`
- `customFaultXslt` with this `XSLT` value:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:output method="xml" version="1.0" encoding="utf-8" omit-xml-declaration="no" indent="yes"/>
  <xsl:template match="@*|node()">
    <xsl:copy>
      <xsl:apply-templates select="@*|node()" />
    </xsl:copy>
  </xsl:template>
  <xsl:variable name="backendHttpCode" select="//*[local-name()='backendHttpCode']"/>
  <xsl:template match="//*[local-name()='faultstring']">
    <faultstring>**** My Error custom **** ('<xsl:apply-templates select="@*|node()" />')</faultstring>
  </xsl:template>
  <xsl:template match="//*[local-name()='detail']">
  	<detail>
      <errorMessage>REDACTED</errorMessage>
      <xsl:if test="$backendHttpCode!=''">
        <backendHttpCode><xsl:value-of select="$backendHttpCode"/></backendHttpCode>
      </xsl:if>
    </detail>
  </xsl:template>
</xsl:stylesheet>
```

3) Incorrectly call the `calculator` through the Kong Gateway Route by setting a tag error: `<soap:EnvelopeInvalid>` instead of `<soap:Envelope>`
```
http POST http://localhost:8000/calculator \
Content-Type:'text/xml; charset=utf-8' \
--raw '<?xml version="1.0" encoding="utf-8"?>
<soap:EnvelopeInvalid xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <intA>5</intA>
      <intB>7</intB>
    </Add>
  </soap:Body>
</soap:EnvelopeInvalid>'
```

The Fault is customized. Pay attention to the Http status code (`501`), the `<faultstring>` that is overwritten and `<errorMessage>` that is redacted.
```xml
HTTP/1.1 501 Not Implemented
...
<faultcode>soap:Client</faultcode>
<faultstring>**** My Error custom **** ('Request processing - XSD validation failed')</faultstring>
<detail>
  <errorMessage>REDACTED</errorMessage>
</detail>
```

#### How to return a `200 Ok` in case of an error
In the event you wish to hide all errors and return `200 Ok` with `<root>ok</root>` body response, use this configuration as an example:
- `customFaultCode` property with the value `200`
- `customFaultXslt` with this `XSLT` value:
```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:output method="xml" version="1.0" encoding="utf-8" omit-xml-declaration="no" indent="yes"/>
  <xsl:template match="@*|node()">
  	 <root xmlns="">ok</root>
  </xsl:template>
</xsl:stylesheet>
```

<a id="W3C_Compatibility_Matrix"></a>

## W3C Compatibility Matrix
|SOAP/XML       |Plugin         |libxml2        |libxlt         |saxon HE       |W3C URL        |Comment        |
|:--------------|:--------------|:--------------|:--------------|:--------------|:--------------|:--------------|
|SOAP 1.1 Envelope|All (except for plugin features not supported by the library)|✅|✅|✅|http://schemas.xmlsoap.org/soap/envelope/|The `Content-Type` is `text/xml` for SOAP 1.1|
|SOAP 1.2 Envelope|All (except for plugin features not supported by the library)|✅|✅|✅|http://www.w3.org/2003/05/soap-envelope|The `Content-Type` is `application/soap+xml` for SOAP 1.2|
|XSLT 1.0|`XSLT TRANSFORMATION`|N/A|✅|✅|http://www.w3.org/1999/XSL/Transform|See `version=1.0` attribute in XSLT|
|XSLT 2.0/3.0|`XSLT TRANSFORMATION`|N/A|❌|✅|http://www.w3.org/1999/XSL/Transform|See `version=2.0` or `version=3.0` attribute in XSLT|
|Schema XML 1.0|`WSDL/XSD VALIDATION`|✅|N/A|⬛|http://www.w3.org/2001/XMLSchema|
|WSDL 1.1|`WSDL/XSD VALIDATION`|🟧|N/A|⬛|http://schemas.xmlsoap.org/wsdl/|See `<definitions>` in WSDL 1.0|
|WSDL 2.0|`WSDL/XSD VALIDATION`|🟧|N/A|⬛|http://www.w3.org/ns/wsdl|See `<description>` in WSDL 2.0|
|SOAPAction|`WSDL/XSD VALIDATION`|✅|N/A|⬛|http://schemas.xmlsoap.org/wsdl/ (WSDL 1.1) and http://www.w3.org/ns/wsdl (WSDL 2.0)|`SOAPAction` Http header for SOAP 1.1 and `action` in `Content-Type` Http header for SOAP 1.2|
|XPath 1.0|`ROUTING BY XPATH`|✅|N/A|⬛|https://www.w3.org/TR/xpath-10/||
1) Table legend
- ✅: supported by the library
- 🟧: partially supported by the library (because there is no native support for WSDL). See [Known Limitations](#known-limitations)
- ❌: not supported by the library
- ⬛: supported by the library but not available due to license restriction (it only concerns `saxon HE` that stands for Home Edition)
- N/A: not applicable

2) Libraries availability
- The `libxml2` and `libxlt` libraries are already included in [kong/kong-gateway](https://hub.docker.com/r/kong/kong-gateway) Enterprise Edition Docker image
- The `saxon HE` library is not included in the Kong Docker image, see [SAXON.md](SAXON.md) for how to integrate saxon with Kong

<a id="Plugins_Testing"></a>

## Plugins Testing
### Functional testing
The functional testing is available through [pongo](https://github.com/Kong/kong-pongo)
1) Download `pongo`
2) Initialize `pongo`
3) Run tests with [pongo.sh](pongo.sh) and **adapt the `KONG_IMAGE` value** according to expectations

Note: If the Kong Docker image with `saxon` has been rebuilt, run a `pongo clean` for rebuilding the Pongo image

### Load testing benchmark
The Load testing benchmark is performed with K6. See [LOADTESTING.md](LOADTESTING.md)

<a id="Known_Limitations"></a>

## Known Limitations
1) Kong Gateway version v3.8 (or less): the `soap-xml-response-handling` plugin doesn't work for HTTP/2
- It's due to a Nginx limitation. See [Kong Gateway doc](https://developer.konghq.com/gateway/entities/plugin/#plugin-contexts)
- No HTTP/2 restriction for Kong Gateway version v3.9 or higher
2) The `WSDL VALIDATION` has following limitations:
- The validation is provided by `libxml2` library that supports XML and XSD but it doesn't natively support WSDL. So, some specific WSDL elements are not supported by the plugin. For instance the [`include`](https://www.w3.org/TR/2007/REC-wsdl20-20070626/#includes) WSDL 2.0 element (offering a way to modularize the WSDL 2.0 description) is not supported
3) The `WSDL/XSD VALIDATION` has following limitations:
- If the WSDL/XSD schema imports an XSD from external entity, it uses a callback function (i.e. `libxml2ex.xmlMyExternalEntityLoader` called by `libxml2`). As it's a non-yield function it must use the `socket.http` (blocking library). To avoid this limitation please:
  - Use `config.xsdApiSchemaInclude`, `config.xsdSoapSchemaInclude` and `config.xsdSoap12SchemaInclude` **or**
  - Have at least 2 Nginx worker processes **or**
  - Enable the experimental `ExternalEntityLoader_Async` property (which uses `resty.http`)
- The Asynchronous download of the XSD schemas (with `config.ExternalEntityLoader_Async`) uses a LRU cache (Least Recently Used) for storing the content of XSD schema. The default size is `2000` entries. When the limit has been reached there is a warning message in the Kong log
4) `XSLT TRANSFORMATION` can be simultaneously applied for SOAP 1.1 or SOAP 1.2 if there is no specific reference to the `<soap:Envelope>` and `<soap:Body>` (or `<soap12:Envelope>` and `<soap12:Body>`). In the event those tags are used, please create one Kong route per SOAP version
5) `XSLT TRANSFORMATION` only for `saxon` library: when two (or more) `configure` phases are triggered (due to a plugin configuration change), an error message could be sent to the Client (`Invalid Pointers Cache Table`) for pending request(s). **It only concerns plugins, configured with XSLT saxon, that have been deleted**. It's related to the XSLT definitions (that are compiled/parsed and kept in memory) that are freed at the 2nd `configure` phase. It is recommended to:
    - Have at least one SOAP/XML plugin for freeing the memory at the 2nd `configure` phase
    - Not change the plugin configuration too frequently. In other words, and to avoid error, the 2nd `configure` phase should occur after the end of the maximum timeout of the GW service using the removed `soap-xml-handling` plugin
6) The `soap-xml-response-handling` and `Forward Proxy Advanced` plugins cannot be used simultaneously on the same service or route. It's related to the nature of `Forward Proxy Advanced` plugin that overwrites the normal behavior to send the upstream response (headers and body). It's a Kong PDK limitation. In the event both plugins are enabled simultaneously, an error message is sent to the Consumer. To avoid this limitation please:
    - Declare 2 Gateway services: 
      - 1 x GW svc with `soap-xml-response-handling`
      - 1 x GW svc with `forward-proxy`
    - Configure the GW svc (that handles `soap-xml-response-handling`) to execute a loopback call:
      - Host: `localhost:8000`
      - Path: URL of the route of GW svc that handles `forward-proxy`
7) In the event the plugins change the HTTP status code (which was not initially `200 Ok`, but for example `502`) to a standard `500 Internal Server Error`, an unnecessary entry is created in the Kong logs. Don't take into account this message. For instance:
    - `[error] attempt to set status 502 via ngx.exit after sending out the response status 500`

<a id="Changelog"></a>

## Changelog
- v1.0.0:
  - Initial Release
- v1.0.1:
  - Improved the behavior of SOAP/XML Handling plugins in conjunction with the Kong System plugins: Rate Limiting, Auth (OIDC, basic-auth, etc.)
  - Reformated the JSON Error messages (of Kong System plugins) to a SOAP/XML `<soap:Fault>` error
- v1.0.2:
  - Added the capacity to provide `wsdl` content to `xsdApiSchema`. The raw `<xs:schema>` is still valid
- v1.0.3:
  - When `VerboseRequest` or `VerboseResponse` are disabled, the plugins no longer send the detailed error to the logs
- v1.0.4:
  - Improved the log error management by initializing it in the `init_worker` phase
- v1.0.5:
  - Added an external loader (http)
- v1.0.6: 
  - Added `Timeout` and `Cache_TTL` parameters related to the External Entity Loader (http(s))
  - Put the detailed error message in `<detail>` of `<soap:Fault>` message in case `VerboseRequest` or `VerboseResponse` is enabled
  - Adapted the `schema.lua` to be Konnect compatible
- v1.0.7: 
  - Changed example material from `https://ecs.syr.edu` (no longer available) to `http://www.dneonline.com`
  - Improved `Routing By XPath` by putting in one plugin property the complete routing URL and by enabling the usage of a Host (not only a Kong Upstream)
  - Added experimental `ExternalEntityLoader_Async` capacity for downloading Asynchronously the XSD External Entities
- v1.0.8: 
  - Added https support to Synchronous external loader (https)
  - `WSDL validation`: Get the Namespace definitons found in `<wsdl:definitions>` and add them in `<xsd:schema>` (if they don't exist)
- v1.0.9: 
  - In case of `request-termination` plugin there is no longer SOAP/XML - 200 error
  - `xsdApiSchemaInclude`: support the inclusion of multiple XSD schemas in the plugin configuration (without download external entity)
  - Enhanced the documentation for Kubernetes, Konnect and KIC
- v1.0.10:
  - Due to Kong v3.6+, updated the Kong's library used for gzip compression (from `kong.tools.utils` to `kong.tools.gzip`)
- v1.0.11:
  - Added `pongo` tests
- v1.1.0:
  - Added `saxon` Home Edition (v12.5) library for supporting XSLT 2.0 or 3.0
  - Fixed a free memory issue for `libxslt` (and avoid `[alert] 1#0: worker process **** exited on signal 11` error during Nginx shutdown)
  - Added an `Error Handler` for `libxslt` to detect correctly the unsupported XLST 2.0 or 3.0
  - Added `jit.off()` for `libxml` to avoid `nginx: lua atpanic: Lua VM crashed, reason: bad callback` error
- v1.1.1:
  - Added the `saxon` notices files (related to the Saxon license distribution)
  - Added support for `XML` to `JSON` transformation
  - Renamed the `kong-saxon-initcontainer` and `kong-saxon` docker images
- v1.1.2:
  - `saxon` library: removed the `xsltSaxonTemplate` and `xsltSaxonTemplateParam` parameters and use `XSLT` without `<xsl:template name="main">`
  - Added `conf/saxonConf.xml` for `saxon` configuration file 
  - Added nginx `pid` for `saxon` logs
- v1.1.3:
  - Loaded `saxon` library during the `configure` nginx phase only if necessary
- v1.1.4:
  - `ExternalEntityLoader_Async`: replaced `nginx.timer.at` by `kong.tools.queue`
- v1.1.5:
  - Removed the `require("kong.plugins.soap-xml-handling-lib.xmlgeneral")` declared in each phase to a global definition
  - `ExternalEntityLoader_Async`: replace the `kong.xmlSoapAsync.entityLoader.urls` to a LRU cache
  - Replaced `plugin.PRIORITY` by `plugin.__plugin_id` regarding the Error management
- v1.1.6:
  - `ExternalEntityLoader_Async`: used a `kong.tools.queue` to execute a WSDL/XSD validation prefetch in the `configure` nginx phase (for downloading the `ìmport`ed XSD)
- v1.2.0:
  - Improved support for `SOAP` v1.1 and v1.2, which does an `ìmport` (that can be included in a new property: `xsdSoapSchemaInclude`)
  - Added the validation of the `SOAPAction` Http header
  - `xmlgeneral.pluginConfigure`: enabled the `XSD_Validation_Prefetch` for `saxon` library (not only `libxslt`)
  - Added a `Known Limitations` section in the README.md
  - If `stream_listen` is enabled, send an error message in the log and forces the synchronous download by using `socket.http` (blocking library)
- v1.2.1
  - Added a table of contents in the README.md
  - Added support of `WSDL` 2.0 (for `WSDL/XSD Validation`)
  - `WSDL/XSD Validation`: Handle correctly the case where the Namespace (associated with `http://www.w3.org/ns/wsdl` or `http://www.w3.org/2001/XMLSchema`) has no prefix
  - `xmlgeneral.addNamespaces`: fixed a memory issue when the prefix is NULL (example: `xmlns="http://www.w3.org/ns/wsdl"` instead of `xmlns:wsdl="http://www.w3.org/ns/wsdl"`)
  - Send the correct detailed error message (instead `Ko`) in case there is no Operation in `<soap:Body>`  
  - Optimized the `WSDL` validation (in case of multiple `<xs:schema>`): match the Operation in `<soap:Body>` with its associated `<xs:element name=` in `<xs:schema>`
  - Have a dynamic loading of the Kong's library used for gzip compression regarding the Kong version: `kong.tools.utils` for version < 3.6 and `kong.tools.gzip`for version >= 3.6
  - Replaced the usage of `https://ecs.syr.edu` by a local calculator
  - Included the Kong version in the docker image related to `saxon` (example: `jeromeguillaume/kong-soap-xml:3.8.1.0-1.2.1-12.5`)
  - Included the Lua code SOAP/XML plugins in the docker images related to `saxon`
  - Pongo (Tests): removed the external dependencies (from `http://www.dneonline.com:80/calculator.asmx` to `jeromeguillaume/ws-soap-calculator` Docker image and from `http://httpbin.apim.eu` to `svenwal/httpbin` Docker image)
- v1.2.2
  - `saxon` - `XSLT Transformation`: removed empty Namespace (example: `xmlns=""`)
  - `XSLT Transformation`: Improved error message in case XSLT definition or XML input is not correct
  - `WSDL/XSD Validation`: Improved error message in case WSDL/XSD schema or XML input is not correct
  - `WSDL/XSD Validation`: Improved the validation mechanism in case of multiple schemas to have a better match between the XML ad its WSDL/XSD schema (by leveraging the error code `1845` - `No matching global declaration available for the validation root` on `xmlSchemaValidateOneElement` call)
  - `soap-xml-response-handling`: removed the call of `xmlgeneral.sleepForPrefetchEnd` due to `ngx.sleep` that is not allowed in `header` phase
- v1.2.3
  - Validation of `SOAPAction` Http header: fixed the header name detection for SOAP 1.2 (from `SOAPAction` to `action` in `Content-Type`)
  - Validation of `SOAPAction` Http header: handled the default namespace for `soap`, `soap12`, `wsdl` (example: `xmlns="http://www.w3.org/ns/wsdl"` instead of `xmlns:wsdl="http://www.w3.org/ns/wsdl"`) 
- v1.2.4
  - Validation of `SOAPAction` Http header: added WSDL 2.0 support
  - Added the Lua code checking that the pointer passed to `ffi.string` is not `ffi.NULL` (and avoid a crash: `[alert] 1#0: worker process XXXX exited on signal 11`)
  - Added a `W3C Compatibility Matrix` section in the README.md
  - `pongo` tests: removed `it()` from `lazy_setup()` and removed `teardown()` and put `helpers.stop_kong()` in `lazy_teardown()`
- v1.2.5
  - Fixed a memory leak in XSLT Transformation due to the `libxslt` taking ownership of the pointer returned by `xmlReadMemory` (see comments in `libxml2ex.lua` for `xmlReadMemory`)
  - Added Load testing benchmark. See [LOADTESTING.md](/LOADTESTING.md)
- v1.2.6
  - Added `xsltParams`: named parameter (`<xsl:param>`) to use in `XSLT Transformation`
- v1.2.7
  - Added `pongo` tests for `xsltParams`
  - Added the detection of non existing symbols in `libsaxon4kong.lua`
- v1.3.0
  - `ROUTING BY XPATH`: added multiple targets in the plugin configuration. Breaking change: former parameters `RouteToPath`, `RouteXPath` and `RouteXPathCondition` have been replaced by `RouteXPathTargets[].URL`, `RouteXPathTargets[].XPath` and `RouteXPathTargets[].XPathCondition`
- v1.3.1
  - Changed the `SOAP Fault` message format following the W3C specification for [SOAP 1.1](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383507) and [SOAP 1.2](https://www.w3.org/TR/soap12-part1/#soapfault)
  - Added a MIME type detection of the request for answering with the same type of MIME on error (For SOAP 1.1: `Content-Type: text/xml` and for SOAP 1.2: `Content-Type: application/soap+xml`)
  - Renamed the docker image to `jeromeguillaume/kong-soap-xml` (former name: `jeromeguillaume/kong-saxon`) and `jeromeguillaume/kong-soap-xml-initcontainer` (former name: `jeromeguillaume/kong-saxon-initcontainer`)
- v1.4.0
  - Added the file support for `WSDL`, `XSD` and `XSLT definitions`. The raw WSDL content (example: `<wsdl:definitions...</wsdl:definitions>`) can be replaced by a file path (example: `/usr/local/kongxml-files/mycontent.wsdl`). The user is in charge of putting the XML definition files on the Kong Gateway file system
  - Improved the performance by compiling and parsing `WSDL`, `SOAPAction`, `XSD`, `XSLT` and `Route By XPath` definitions only once per plugin and stored in `kong_db_cache` memory cache (except for Saxon XSLT in `kong.xmlSoapSaxonPtrCache.plugins[plugin_id]`), so:
    - The Kong memory usage is 4x lower
    - The throughput is ~2.4x higher
  - Saxon: fixed a string memory issue (by using `strcpy` in `kong-adapter.cpp`.`getErrMessage`)
  - Added schema controls:
    - Check that the Asynchronous External Entity Loader and the Schema inclusion are not simutaneously enabled
    - Check that if `SchemaInclude` are defined the corresponding root definitions are also defined in `xsdSoapSchema` and `xsdApiSchema`
    - Check that if `SOAPAction_Header` is enabled the `xsdApiSchema` is also defined
  - Fixed a bug by replacing `plugin.__plugin_id` (that doesn't exist except for `configure` phase) by `kong.plugin.get_id()`
  - Removed useless `formatCerr` in `libsaxon-4-kong`
- v1.4.1
  - Detect the usage of a large body request greater than `KONG_NGINX_HTTP_CLIENT_BODY_BUFFER_SIZE` and avoid a Lua `unexpected error occurred`
  - Bumped `saxon` Home Edition from v12.5 to v12.8
  - `saxon`: removed useless carriage returns in the event of error (corrupting JSON message)
  - Moved from `docker run` sample to `docker compose` sample
  - Improved the calls of `kong.log.debug` and `kong.log.err`: removed strings contanenation and replaced them by parameters (in the event of a `nil` paramater value the `kong.log` detects it and retuns a `nil` string)
- v1.4.2
  - Added `wsdlApiSchemaForceSchemaLocation`: forces the injection of `schemaLocation` attribute in `<import>` for WSDL definition
  - Bumped to Kong Gateway v3.12.0.1
  - Added restriction in this documentation related to the support of `WSDL Validation`
  - Fixed the detection of `ffi.NULL` pointer in `libxml2ex.formatErrMsg` related to `libxml2` v2.13+
- v1.4.3
  - Bumped to Kong Gateway v3.12.0.2
  - Bumped `saxon` Home Edition from v12.8 to v12.9
  - Added simultaneous support to SOAP 1.1 and 1.2 for `XSD VALIDATION`. Breaking change: 2 parameters have been added for SOAP v1.2 `xsdSoap12Schema` and `xsdSoap12SchemaInclude`
  - `http/2`: removed the restriction for `soap-xml-response-handling` plugin and for Kong Gateway v3.9+
  - `wsdlApiSchemaForceSchemaLocation`: fixed an issue in the event the XSD definition related to an `<import>` is not found in the WSDL
  - If `stream_listen` is enabled the `kong.cache:get` isn't used anymore for external entities (because it leads to a [alert] 1#0: worker process ABCD exited on signal 11)
  - Added schema control:
    - Check that if `wsdlApiSchemaForceSchemaLocation` is defined the `xsdApiSchema` is defined too
- v1.4.4
  - Bumped to Kong Gateway v3.13.0.0
  - Removed the `stream_listen` limitation: it can be enabled without impacting the plugins' behavior
  - Improved the performance by drastically reduce the number of `xmlReadMemory`. In previous versions, the `xmlReadMemory` was made for each plugin action (`XSLT TRANSFORMATION`, `XSD VALIDATION`, `ROUTING BY XPATH`). Currently there is only one `xmlReadMemory` call per plugin instance
  - `XSLT TRANSFORMATION`: added `xsltRemoveEmptyNameSpace` to enable/disable the deletion of `xmlns=""` automatically added in the transformed  XML; it concerns elements in the stylesheet without namespace. In previous versions, this mechanism was provided by default without a way to disable it
  - `ROUTING BY XPATH`:
    - Checked correctly if `RouteXPathTargets` is empty; it avoids useless execution code
    - Added an error detection: return an error message to the client (`Failure to register NS` or `Context issue with xmlXPathNewContext`)
    - Changed the `xmlCtxtReadMemory` to `xmlReadMemory` for improving performance (see above)
  - `ExternalEntityLoader_Async`: improved the mechanism:
    - Called `sleepForPrefetchEnd` one time per plugin call
    - Added the detection of `Failed to locate a schema at location` error message
  - `WSDL/XSD Validation`: enabled an XML comment (`<!-- -->`) in definition that stands for no definition and no validation. Useful for completly disable the SOAP 1.1 XSD Validation that is enabled by default
  - Aligned the SOAP Fault version (sent by the plugin in the event of error) to the Consumer SOAP version that is dynamically detected by the Request `XSD VALIDATION`. For instance, the plugin sends a SOAP Fault v1.1 if the Request `XSD VALIDATION` detects a Consumer SOAP 1.1 envelope, even if the request `Content-Type` header is SOAP 1.2
  - Removed `split_version` and `compare_versions` functions and used the regular `kong.version_num`
  - Added `ignoreProcessIfServiceHttpError`: ignores the SOAP/XML process of plugin Response in case of the Backend Service returns an HTTP error (i.e: an HTTP code other than 200) and returns a generic SOAP Fault message
  - Improved the Request plugin in the event of large request body size: if the request body size is greater than `nginx_http_client_body_buffer_size`, the plugin reads the request body from a buffered file and applies the regular process (without sending an error to the Consumer)
- v1.4.5:
  - Bumped to Kong Gateway v3.13.0.1
  - `WSDL Validation`: provided a support of `<wsdl:import>` tag to recursively import the wsdl dependencies
  - Validation of `SOAPAction` Http header: Changed the `xmlCtxtReadMemory` to `xmlReadMemory` for improving performance
- v1.4.6:
  - Bumped to Kong Gateway v3.13.0.2
  - `soap-xml-response-handling` with `Forward Proxy Advanced` plugin:
    - Added a control to avoid a Lua exception when `get_raw_body()` is called: it happens when the `Forward Proxy Advanced` and `soap-xml-response-handling` plugins are configured simultaneously on the same service or route
    - Added a topic in `Known Limitations` section
  - Enhanced the error management:
    - Forced the HTTP status code to a default 500 in the event there is a plugin error or an upstream server error (4XX or 5XX)
    - Added a feature to customize HTTP status code and the Fault (by using a stylesheet transformation - XSLT)
- v1.4.7:
  - Bumped to Kong Gateway v3.14.0.5
  - `WSDL Validation`: improved the recursive import of wsdl dependencies (related to `wsdlApiRecursiveWsdlImport`) and taked into account more that one `<wsdl:import>` in the same WSDL file
  - Added `XML_PARSE_NOBLANKS` (to `xmlReadMemory`) for improving performance in case of highly indented XML files (lots of whitespace) and for a human readable file (`xmlDumpToFile`)
- v1.4.8:
  - Bumped to Kong Gateway v3.15.0.1
  - Bumped `saxon` Home Edition from v12.9 to v12.10
  - `WSDL Validation`: added controls to recursively import the wsdl dependencies by:
    - Checking & preventing circular `<import>`s
    - Limiting the maximum recursive import depth
  - Validation of `SOAPAction` Http header: removed the inappropiated usage of `loadXMLwithRecursiveImport` (and replaced it by `xmlReadMemory`) for asynchronous download
- v1.5.0:
  - Deprecated sync/async
  - Improved detection of error messages when multiple XSD files are present, some of which are correctly defined while others are not
