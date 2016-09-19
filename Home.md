# Welcome to the soupbot wiki!
## Basic Rules
1. Commands must be named uniquely, two commands with the same name will result in an error.
2. Commands must share a name with a function in your plugin file.
3. Command functions must be all lowercased. All commands are forced to lowercase to reduce user error.

## Getting Messages from Twitch Chat

Soupbot watches all messages, but only responds to those that are prepended with an exclamation mark (!) and a command.

    !helloWorld

If 'helloworld' is listed as a command for your plugin, soupBot will run it as a function.

    plugin.helloworld(twitch, channel, user, message, fullMessage, self, mod)

## Variables passed to plugin functions
* twitch (Object) - The tmi.js connection, documentation available at https://docs.tmijs.org/
* channel (String) - Channel the message was received from
* user (Object) - The user that submitted the command. Username available at user.username
* message (String) - Original message in lowercase
* fullMessage (String) - Original message with capitalization intact
* self (Bool) - If message orginated from soupbot
* mod (Bool) - Whether the message came from a chat moderator or the channel owner

## Responding to Commands
Upon receiving !helloWorld the plugin is passed access to the twitch connection via the first argument. To respond the correct channel, the second argument (channel) is also passed.

    plugin.helloworld(twitch, channel, user, message, fullMessage, self, mod){
        twitch.say(channel, 'Hello World! Hello '+user.username);
    }