This document describes features in the web client with an eye toward limiting functionality for a `Viasat Connect` version.  Some features can be disabled through permissions, and others will require dev work in order to remove them.  

[This issue upstream](https://forums.rocket.chat/t/the-ability-to-configure-what-user-preferences-options-are-visible-to-users/2382) begins a discussion for configurability in the `User Preferences` options. 

### Create New Channel

[[images/CreateNewChannelButton.png]]

- Disable the ability to create public channels.  This can be done by an admin through permissions, but the option is still visible although greyed out.
- `Read Only` and `Broadcast` are not currently configurable by an admin. Do we want to disable them?

[[images/CreateNewChannel.jpeg]]

### Directory

[[images/DirectoryButton.png]]

- The directory button allows the user to search all `channels` and all `users`.  We may want to disable that.

[[images/Directory.png]]