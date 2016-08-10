#Syncing

#Transmission Encryption
Players act as the connection between the servers using ServerSync, meaning the data transmitted to be sync passes through them. It is possible for players to modify this data, which is why ServerSync offers the ability to encrypt the data being transmitted with an encryption key of your choice.

If you setup transmission encryption, you must do so on ALL of your ServerSync servers. The ServerSync Bungeecord Plugin does not read transmitted data, thus there is no configuration for transmission encryption required on your Bungeecord Hub. You can also disable encryption just as easy as you can enable it, at any time. 

To setup transmission encryption, see the [setup guide] (https://github.com/austinpilz/ServerSync/wiki/Setup-Guide#transmission-encryption)


#Command Relay
In addition to syncing data across your servers, ServerSync allows you to execute a command across all servers on your network. This makes executing commands like player permission updates easier.

When you execute a command relay, the command is executed on the server it originated from, and is then sent to all other servers to be executed.

To use command relay, please see the [commands] (https://github.com/austinpilz/ServerSync/wiki/Commands) page