Welcome to this short Tutorial on how to set up the bot.

If you look in the `bot` folder, you'll see a `config.json`.
This is what you need to modify.
You can open it in whatever text editor you like, but I'd recommend using an IDE.

You will need to use IDs. You can get those by going to User `Settings -> Advanced` and turn on `Developer Mode`.
If you now right click on something like a text channel, you'll see an option called `Copy ID`. If you click it the ID will be copied to your clipboard.
To get the ID of the server, simply right click on the server icon

Make sure to not remove the **parentheses** or the **quotation marks**.

* `server_id`: The ID of the server on which the bot should be used.
* `channels`
  * `chat_for_game_code`: The ID of the channel in which the Game Codes should be posted or `0` if the code shouldn't be posted.
  * `call_to_display_game_code`: The ID of the voice channel that should be renamed to the Game Code or `0` if no channel should be renamed.
  * `among_us_call`: The ID of the voice channel in which the event should be hosted. (If you set `0` it won't work)
  * `chat_for_admins`: The ID of the text channel in which host options should be displayed.
  * `use_german`: Set this to `true` if you want the messages to be german.
