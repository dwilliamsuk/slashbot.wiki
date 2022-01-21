Firstly, invite the bot to the guild you would like using the following format:

`https://discord.com/api/oauth2/authorize?client_id=<CLIENT ID>&scope=applications.commands`

Filling in the Client ID with the Client ID of your bot.

Then, you need to clone the repository

`git clone https://github.com/TheJaffaMeme/slashbot.git`

Next, you need to satisfy SlashBot requirements by running

`pip install -r requirements.txt`

To run the bot for testing you need the following environment variables setup:

| Variable| Explanation|
| ------------- |-------------|
| DISCORD_CLIENT_ID | This should be the Client ID of the bot you are running SlashBot on |
| DISCORD_PUBLIC_KEY | This should be the Public Key of the bot you are running SlashBot on |
| DISCORD_CLIENT_SECRET | This should be the Client Secret of the bot you are running SlashBot on |
| owmkey | This should be an OpenWeatherMap API key for the weather command (this is optional and the bot can run without, albeit with a non functioning weather command) |
| owner | This should be the owners discord user ID (this is no longer used but I may use this in the future for testing commands) |
| TEST_MODE | This should be set to 1 if you are testing SlashBot on a local machine in a single guild (much faster command update times) |
| TESTING_GUILD | This is the ID of the guild that you are testing SlashBot in (required when in TEST_MODE) |
| REDIS_CACHE | Set to "True" if Redis cache should be used (currently used for image command) |
| REDIS_IP | Your Redis instance IP (required when using REDIS_CACHE) |
| REDIS_PORT | Your Redis instance port (required when using REDIS_CACHE) |
| REDIS_AUTH | Your Redis instance pre shared key (required when using REDIS_CACHE) |

Then, to actually run the bot you must use gunicorn.

To make this easier here is the script I use to launch SlashBot on Linux:

```
#!/bin/bash

export DISCORD_CLIENT_ID=
export DISCORD_PUBLIC_KEY=
export DISCORD_CLIENT_SECRET=
export owmkey=
export owner=
export TEST_MODE=1
export TESTING_GUILD=
export REDIS_CACHE=
export REDIS_IP=
export REDIS_PORT=
export REDIS_AUTH=

gunicorn --bind :5000 --workers 1 --threads 8 --timeout 0 main:app
```

Now, discord needs to know where to push bot command requests to. Normally this step would require port forwarding and SSL certificates to be setup so that discord is able to access the web server on your machine.

Rather than setting all that up for testing I recommend the use of a tool called [ngrok](https://ngrok.com/). ngrok allows you to easily forward requests to your instance and SSL is all handled for you. The command that you would use for ngrok is `ngrok http 5000`. This forwards all requests from the HTTPS URL it gives you to your machine at port 5000, where SlashBot will be running.

Once you have your HTTPS URL, you can give this to discord as the Interactions Endpoint URL. It should be provided in the following format:

`https://<ngrok URL>/interactions`

Discord will then send 2 requests to your instance as a challenge. One will error out and one will succeed, this is expected behaviour. The guild that you have invited the bot to should now have SlashBot commands.

Hopefully this helps anyone who may want to run SlashBot. I've always used SlashBot on my own so as you can imagine it's fairly difficult to make sure I've got every step down. If you have any difficulties with this don't fret to throw an issue my way and I'll try and help the best I can. 