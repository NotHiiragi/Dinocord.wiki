# Getting started with Dinocord

Here is a quick tutorial on how to get started with Dinocord, first you have to make sure you have the correct software downloaded, I would suggest [Visual Studio Code](https://code.visualstudio.com/download) if you are going to host it locally. You also need [Deno](deno.land) installed to run the bot. Now when that is done lets begin.

## Importing and making the client

First we have to import the library which you do by doing this
```typescript
import { Client, createMessage } from 'https://deno.land/x/dinocord@v0.0.4/mod.ts';
```
Now that makes it so we wont get any errors when running the file since it has everything defined in this mod.ts file.
To continue we have to make the bot so it knows when to run and we also need the connect function so it connects to Discord
```typescript
const client = new Client();

client.connect("TOKEN");
```

When that is done we can run the command to start the bot in the CMD/terminal (Which is ``` deno run --allow-all (filename).ts ```)

## Ready function

Now we can see that the bot is online we can add a ready function to see it in the console instead. This is by using the client we made in the last step

```typescript
client.on('ready', () => {
    console.log('Ready!');
});
```

That there will send a message in the console that says "Ready!" when the bot has connected to discord.

## Sending messages

To send messages with the bot we have to use the createMessage function we imported earlier

I will show you an example on how to do that
```typescript
client.on('message', async (message: any) => {
    console.log(message);
    if (message.content == 's') {
        await createMessage('I am a bot!', message.channel_id);
    }
});
```

If you have copy pasted that code in the main file start it and send "s" in the server the bot is in and it will return "I am a bot!" Congrats you have made a working bot in a WIP discord library. 

## TL;DR

Here is an example that you can use if you dont want to read it all.

```typescript
import { Client, createMessage } from 'https://deno.land/x/dinocord@v0.0.4/mod.ts';

const client = new Client();

client.on('ready', () => {
    console.log('Ready!');
});

client.on('message', async (message: any) => {
    console.log(message);
    if (message.content == 's') {
        await createMessage('I am a bot!', message.channel_id);
    }
});

client.connect("TOKEN");
```