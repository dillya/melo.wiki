# Airplay module

This MeloModule intends to support wireless audio streaming offered by Airtunes / Airplay technology from Apple.

## Features

The current version available of MeloAirplay module supports:
* RSA encrypted (Airport Express) and not encrypted audio,
* Audio packets encoded with ALAC (AppleLossless Audio Codec),
* All metadatas (volume, progression, media tags and cover art),
* Packet retransmission (in UDP mode) for robust and better playback,
* UDP transport mode,
* Deprecated TCP transport mode for old client (like Pulseaudio),
* Password protection,
* Up to 5 users at the same time. 

## Work in progress

Some features are still in progress and should be implemented soon:
* Audio packets in PCM format,
* Audio packets encoded with AAC and AAC-ELD,
* Clock synchronization (for multiple mode),
* Airplay support (without video decoding / display),
* Fairplay encryption.