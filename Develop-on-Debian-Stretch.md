# Develop on Debian Stretch (Debian 9)

Debian is a good candidate to get a working and stable environment to compile and develop on _Melo_.
We recommend to use the latest stable version of Debian which is currently _Stretch_.

## Install essential build tools

In order to compile _Melo_, some essential tools are needed like _git_, _gcc_, _autotools_, and _pkg-config_.
To install the essential tools on Debian, use the following command:

```sh
sudo apt-get install git build-essential automake pkg-config libtool gtk-doc-tools
```

## Install dependencies

_Melo_ is designed upon several open source libraries which need to be installed before getting compilation successful. The main libraries are:
* _GLib 2.0_ (version >= 2.40) for Object system and many utils,
* _LibSoup 2.4_ for HTTP server and client support,
* _JSON-glib_ (version >= 1.0.2) for JSON parser and generator (it used for JSON-RPC 2.0 support),
* _Gstreamer 1.0_ (version >= 1.8.3) for audio pipelines,
* _Gstreamer plugins base 1.0_ for some utils like tags support,
* _SQLite 3_ for embedded data base support,
* _Avahi gobject_ for Zeroconf and Avahi support (service publishing on network),
* _OpenSSL_ for RSA and AES encryption support (used for Airplay service),
* _Rygel_ for UPnP / DLNA support (used for MediaRenderer),
* _GUPnP_ and _Gee_ needed by _Rygel_.

```sh
sudo apt-get install libglib2.0-dev libsoup2.4-dev libjson-glib-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libsqlite3-dev libavahi-gobject-dev libssl-dev rygel-2.6-dev libgupnp-av-1.0-dev libgee-0.8-dev
```

## Build _Melo_ on your system

When your Debian system is ready for compilation, you can run the following commands:

```sh
git clone https://github.com/dillya/melo.git
cd melo
./autogen.sh
./configure
make
```

For more details, please refer to [Developer](https://github.com/dillya/melo/wiki/Developer) Wiki page.