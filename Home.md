# Melo: your personal music hub

Melo is an embedded application to play music content from anywhere on any speaker.

## Description

Melo is intended to create a music hub on any device running Linux, anywhere in a house or a company. It brings capabilities to play any audio content from anywhere on speakers connected directly to the device running Melo, or to remote speakers.

Melo is a plugin based software which offers possibility to any developer to create and add its personal plugin. An internal mixer will selects and aggregate all audio input stream to render the most accurate final stream to render on a local speaker or on any remote speakers through many protocols.

For remote control, Melo follows JSON-RPC 2.0 specifications described at http://www.jsonrpc.org/specification, to be the most easy to interface with any control application. The remote procedure call (RPC) is accessible through HTTP (POST method).

The program is based on GLib, GStreamer and LibSoup frameworks to add support of many audio file format and codec, input and output stream (local and remote protocols like HTTP, Samba, ...) and a reliable HTTP Client/Server solution for remote control of Melo.


## Features

Melo comes with many features by default: _(Coming soon...)_
* Most of file format supported: mp3, mp4, m4a, ogg, wav, wma, avi, mkv, ...
* A huge range of audio codec supported: MP3, AAC, Vorbis, WMA, WAV, FLAC, ...
* Many file network protocols: NFS, Samba, HTTP, FTP, ...
* An enhanced library to manage all your local and remote files
* Shoutcast and Icecast Webradio supported
* Airtunes / Airplay supported
* UPnP / DLNA supported

These features can be increased through the integrated plugins manager.

## Licensing

Melo is licensed under the GPLv2. For more details about the license, please visit the following website: http://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html