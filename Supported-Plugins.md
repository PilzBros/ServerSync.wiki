# Vault
[Vault](http://dev.bukkit.org/bukkit-plugins/vault/) is an economy plugin used to store server player's money. ServerSync has perfected the sync of player balances across all of your servers. This is great for just about any type of server setup, large or small. More Information

Vault Permissions coming soon!

### Outgoing
Vault balances for players is only outwardly sync for players who have joined the server since it's last restart. Essentially, ServerSync will only keep track of and send the Vault data of users who actively joined the server since it was last turned on. This will not effect the incoming sync.

### Incoming
Although ServerSync will only send data outwards from a player who joined since the last restart, the list of players who have done so will most likely vary across you different servers. ServerSync will accept and sync data for any player, online or offline, if another server sends that data to a hub.
For example, if Steve played on Server1 but not Server2, Server1 will send the data and Server2 will receive it, even though Steve hasn't played on Server 2 since it's last boot up.

### Changes
ServerSync tracks the changes in a players money balance. It will only sync the balance if the balance has changed since the last sync!

# Player Points
[PlayerPoints](http://dev.bukkit.org/bukkit-plugins/playerpoints/) - Player Points is a plugin that allows you and other plugins to award player points on your server. Points can be redeemed for various things, such as shops. ServerSync syncs player's points across all of your servers

# Future
* Vault Permissions (PEX, etc)

If you have a plugin you'd like ServerSync to support, please leave a comment on ServerSync's main page. We're always looking for new plugins to integrate, so long as they have an API!