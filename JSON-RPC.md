# Melo JSON-RPC implementation

This page intends to present basics mechanism to communicate with Melo through JSON-RPC and to present the available methods in Melo.

## Protocol and transport layer

Melo uses as Remote Procedure Call system based on the JSON-RPC 2.0 specification which can be found at the following address: http://www.jsonrpc.org/specification

Currently, Melo supports only one transport layer for RPC requests: HTTP. Websocket or TCP should be added later. So, now, user can only use HTTP POST request to send requests or notifications.

## Methods

JSON-RPC are split in groups which correspond to a part of Melo: _module_, _player_, _browser_, _playlist_, _config_, ...
We use groups to be more flexible on method name because we could have a _get_list_ method for group **module** and for group **player**.

### Module

Group name for _Module_ is **module.**, which means all methods will have the following format: **module.**_METHOD_.
The following methods are available:
* **.get_list**: to get a list of registered modules. An array of objects is returned, containing module ID and details (see module.get_info for more details),
* **.get_info**: to get details of a module (name, description, ...),
* **.get_browser_list**: to get a list of attached browsers to a module. An array of objects is returned, containing ID and details (see browser.get_info for more details), 
* **.get_player_list**: to get a list of attached players to a module. An array of strings is returned, containing ID,
* **.get_full_list**: to get a list of registered modules, with the respective attached browsers and players to each modules (see .get_list, .get_browser_list and .get_player_list for more details).

### Browser

Group name for _Browser_ is **browser.**, which means all methods will have the following format: **browser.**_METHOD_.
The following methods are available:
* **.get_info**:
* **.get_list**:
* **.search**:
* **.search_hint**:
* **.get_tags**:
* **.play**:
* **.add**:
* **.remove**:

### Player

Group name for _Player_ is **player.**, which means all methods will have the following format: **player.**_METHOD_.
The following methods are available:
* **.get_list**:
* **.get_info**:
* **.set_state**:
* **.set_pos**:
* **.set_volume**:
* **.set_mute**:
* **.get_status**:
* **.prev**:
* **.next**:

### Playlist

Group name for _Playlist_ is **playlist.**, which means all methods will have the following format: **playlist.**_METHOD_.
The following methods are available:
* **.get_list**:
* **.get_tags**:
* **.play**:
* **.sort**:
* **.move**:
* **.move_to**:
* **.remove**:
* **.empty**:

### Config

Group name for _Config_ is **config.**, which means all methods will have the following format: **config.**_METHOD_.
The following methods are available:
* **.get**:
* **.set**:

### Sink

Group name for _Sink_ is **sink.**, which means all methods will have the following format: **sink.**_METHOD_.
The following methods are available:
* **.get_list**:
* **.get**:
* **.set**: