Facebook Thrift [![Build Status](https://travis-ci.org/facebook/fbthrift.svg?branch=master)](https://travis-ci.org/facebook/fbthrift)
--------------------------------------------

Thrift is a serialization and RPC framework for service communication. Thrift enables these features in all major languages, and there is strong support at Facebook for hack, c++, java, and python. Most services at Facebook are written using Thrift for RPC, and some storage systems use Thrift for serializing records on disk.

At a high level, Thrift is three major things:
### A Code Generator
Thrift has a code generator to allow you to generate structures that can be serialized using Thrift, and client/server stubs for RPC, in different languages.

### A Serialization Framework
Thrift has a set of protocols for serialization that you can use in different languages to serialize the generated structures created from the code generator.

### An RPC Framework
Thrift has a framework to frame messages to send between clients and servers, and to call user defined callbacks when receiving messages in different languages.

There are several key goals for these components.
* Ease of use  
  Thrift takes care of the boilerplate of serialization and RPC, and enables you to focus on the schema of your structs and interface of your services.

* Cross language support  
  Thrift has strong support for C++, Python, Hack, and Java.

* Performance  
  Thrift structures and services are strongly typed to enable fast serialization and deserialization, and its RPC protocol and frameworks are designed with performance as a feature.

* Backwards compatibility  
  Thrift allows you to add and remove fields from structs in a manner that enables backwards compatibility.

## Building

### Dependencies
Please install the following dependencies before building Facebook Thrift:

**System**: [Flex](https://www.gnu.org/software/flex), [Bison](https://www.gnu.org/software/bison), [Krb5](https://web.mit.edu/kerberos), [Zlib](https://zlib.net), [PThreads](https://computing.llnl.gov/tutorials/pthreads). *MacOSX*: [OpenSSLv1.0.2g](https://www.openssl.org)

**External**: [Double Conversion](https://github.com/google/double-conversion), [GFlags](https://github.com/gflags/gflags), [GLog](https://github.com/google/glog), [Mstch](https://github.com/no1msd/mstch)

**Facebook**: [Folly](https://github.com/facebook/folly), [Wangle](https://github.com/facebook/wangle), [Zstd](https://github.com/facebook/zstd)

### Build
git clone https://github.com/facebook/fbthrift
cd build
cmake .. # Add -DOPENSSL_ROOT_DIR for MacOSX. Usually in /usr/local/ssl
make # or make install

This will create:
* thrift1: The thrift compiler binary

*Note*: On MacOSX you need to specify -DOPENSSL_ROOT_DIR

Docs
----

Some docs on the new cpp2 server are at:
https://github.com/facebook/fbthrift/blob/master/thrift/doc/Cpp2.md

C++ Static Reflection
---------------------

Information regarding C++ Static Reflection support can be found under the [static reflection library directory](thrift/lib/cpp2/fatal/), in the corresponding [`README` file](thrift/lib/cpp2/fatal/README.md).