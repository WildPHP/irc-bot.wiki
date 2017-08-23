# Events
Below is a list of events you may listen on.

General notes:
* [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) refers to an instance of `\WildPHP\Core\Users\User`
* [Channel](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Channels/Channel.php) refers to an instance of `\WildPHP\Core\Channels\Channel`
* [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) refers to an instance of `\WildPHP\Core\Connection\Queue`
* Any IRC message has the respective class in `\WildPHP\Core\Connection\IRCMessages`.

This list is sorted alphabetically based on the class they are emitted in.

# Table of contents
* [Bootstrap](#bootstrap)
    * [wildphp.init-modules.after](#wildphpinit-modulesafter)
* [WildPHP\Core\Channels\ChannelStateManager](#wildphpcorechannelschannelstatemanager)
    * [channel.topic](#channeltopic)
* [WildPHP\Core\Commands\CommandHandler](#wildphpcorecommandscommandhandler)
    * [irc.command](#irccommand)
* [WildPHP\Core\Connection\CapabilityHandler](#wildphpcoreconnectioncapabilityhandler)
    * [irc.cap.acknowledged](#irccapacknowledged)
    * [irc.cap.acknowledged.{capability}](#irccapacknowledgedcapability)
    * [irc.cap.end](#irccapend)
    * [irc.cap.ls](#irccapls)
    * [irc.cap.notAcknowledged](#irccapnotacknowledged)
    * [irc.cap.notAcknowledged.{capability}](#irccapnotacknowledgedcapability)
* [WildPHP\Core\Connection\IrcConnection](#wildphpcoreconnectionircconnection)
    * [irc.line.out](#irclineout)
    * [irc.line.out.{message verb}](#irclineoutmessage-verb)
    * [stream.created](#streamcreated)
    * [stream.data.in](#streamdatain)
    * [stream.data.out](#streamdataout)
    * [stream.closed](#streamclosed)
* [WildPHP\Core\Connection\Parser](#wildphpcoreconnectionparser)
    * [irc.line.in](#irclinein)
    * [irc.line.in.{message verb}](#irclineinmessage-verb)
    * [stream.line.in](#streamlinein)
* [WildPHP\Core\Connection\PingPongHandler](#wildphpcoreconnectionpingponghandler)
    * [irc.force.close](#ircforceclose)
* [WildPHP\Core\Connection\SASL](#wildphpcoreconnectionsasl)
    * [irc.sasl.complete](#ircsaslcomplete)
* [WildPHP\Core\Users\UserStateManager](#wildphpcoreusersuserstatemanager)
    * [user.account.changed](#useraccountchanged)
    * [user.host](#userhost)
    * [user.join](#userjoin)
    * [user.left](#userleft)
    * [user.mode](#usermode)
    * [user.mode.channel](#usermodechannel)
    * [user.nick](#usernick)
    * [user.quit](#userquit)
    
## Bootstrap
### wildphp.init-modules.after
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
_None_

Emits after all modules have been initialized.

## WildPHP\Core\Channels\ChannelStateManager
### channel.topic
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [Channel](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Channels/Channel.php) $channel
2. `string` $newTopic

Emits when a User joins the specified Channel.

## WildPHP\Core\Commands\CommandHandler
### irc.command
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `string` $command
2. [Channel](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Channels/Channel.php) $source
3. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
4. `array` $args
5. [ComponentContainer](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/ComponentContainer.php) $container

Emits when a command is called by a user. This event does NOT mean that a command was executed, just that one was found.

## WildPHP\Core\Connection\CapabilityHandler
### irc.cap.acknowledged
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `array` $acknowledgedCapabilities
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when one or more capabilities have been acknowledged by the server.

***

### irc.cap.acknowledged.{capability}
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when one or more capabilities have been acknowledged by the server.

***

### irc.cap.end
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:** none

Called when capability negotiation has ended (`CAP END` was sent).

***

### irc.cap.ls
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `array` $capabilities
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when the list of available capabilities has been received from the server.

***

### irc.cap.notAcknowledged
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `array` $notAcknowledgedCapabilities
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits after one or more capabilities have NOT been acknowledged by the server.

### irc.cap.notAcknowledged.{capability}
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits after one or more capabilities have NOT been acknowledged by the server.

## WildPHP\Core\Connection\IrcConnection
### irc.line.out
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [QueueItem](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/QueueItem.php) $item
2. [ComponentContainer](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/ComponentContainer.php) $container

Emits after the QueueItem is added to the Queue (e.g. a message is sent)

***

### stream.created
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits after the connection is set up.

***

### stream.data.in
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `string` $data

Emits after data has been received from the socket. This event MUST NOT be used to listen for incoming IRC data (use `irc.line.in` instead).

***

### stream.data.out
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `string` $data

Emits after data has been sent to the socket.

***

### stream.closed
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:** none

Emits after the socket has been closed.

## WildPHP\Core\Connection\Parser
### irc.line.in
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [IncomingIrcMessage](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/IncomingIrcMessage.php) $ircMessage
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits after data has been received and parsed into an instance of [IncomingIrcMessage](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/IncomingIrcMessage.php).

***

### irc.line.in.{message verb}
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `{message verb}` $ircMessage
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits after data has been received and parsed, but emits only on a specific verb.
For example, when listening for `PRIVMSG` messages, one can listen to `irc.line.in.privmsg`.
 
When a specialized message class cannot be found in `WildPHP\Core\Connection\IRCMessages`,
this event carries an instance of [IncomingIrcMessage](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/IncomingIrcMessage.php) instead.

***

### stream.line.in
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `string` $line

Emits after a full (and probably consumable) line of data is received. This event MUST NOT be used to listen for incoming IRC data (use `irc.line.in` instead).

## WildPHP\Core\Connection\PingPongHandler
### irc.force.close
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:** none

Emits after the connection timeout has been reached and the connection should be forcibly closed.
 
## WildPHP\Core\Connection\SASL
### irc.sasl.complete
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. `array` $array
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

The first parameter is an array to maintain compatibility with the CapabilityHandler class.

Emits after SASL authentication has passed and authentication was successful.

## WildPHP\Core\Users\UserStateManager
### user.account.changed
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when the user details have been updated for the specified user.

***

### user.host
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
2. `string` $newUsername
3. `string` $newHostname
4. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits after a user's host has been updated (requires chghost capability).

***

### user.join
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
2. [Channel](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Channels/Channel.php) $channel
3. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when a User joins the specified Channel.

***

### user.left
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [Channel](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Channels/Channel.php) $channel
2. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
3. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when a User parts or is removed from the specified Channel.

***

### user.mode
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
2. `string` $mode
3. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
4. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when the mode is changed for a user.

***

### user.mode.channel
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [Channel](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Channels/Channel.php) $channel
2. `string` $mode
3. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
4. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when the mode is changed for a user *in a channel*.

***

### user.nick
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
2. `string` $oldNickname
3. `string` $newNickname
4. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when the nickname has been changed from $oldNickname to $newNickname for the specified user.

***

### user.quit
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user
2. [Queue](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Connection/Queue.php) $queue

Emits when the specified user has quit from the server.

***

### user.updated
**Introduced in:** WildPHP 3.0 Beta 1

**Parameters passed:**
1. [User](https://github.com/WildPHP/Wild-IRC-Bot/blob/master/src/Users/User.php) $user

Emits when a User has had its information updated (e.g. by a WHOX reply).