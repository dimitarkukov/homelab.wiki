<pre>
import discord
import requests #allow to make https requests to api
import json #api returns json
import random

client = discord.Client()
sad_words = ["sad", "unhappy"]
enc_words = ["cheer up","hang in there", "hang in there"]

def get_quote():
    response = requests.get("https://zenquotes.io/api/random")
    #convert response to json
    json_data = json.loads(response.text)
    quote = json_data[0]['q']  + " -" + json_data[0]['a']
    return(quote)


@client.event
async def on_ready():
    print("we have logged in as {0.user}".format(client))

@client.event
async def on_message(message):
    if message.author == client.user:
        return
    msg = message.content

    #the bots answers only if the msg from user is $hello
    if message.content.startswith("$inspire"):
        quote = get_quote()
        await message.channel.send(quote)
    if any(word in msg for word in sad_words):
        await message.channel.send(random.choice(enc_words))

#running the bot with its token
client.run("ODQzMTEzMDQ2MTU1MzI5NTY3.YJ_INg.UgIElDHizSdGNylhBc4B61cFlkA")
</pre>