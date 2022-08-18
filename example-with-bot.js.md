```js
/*
This is free and unencumbered software released into the public domain.
For more information, please refer to <https://unlicense.org>
*/
const express = require('express');
const session = require('express-session');
const { EasyDiscord, DiscordBot } = require ('./discordtoolkit/index.js');
const app = express();

const discord = new EasyDiscord({
  id: '',
  secret: '',
}, 'http://localhost:3000/callback'); //see line app.get('/callback'
const bot = new DiscordBot();
const botConfig = {
  token: '',
  guild: '', //id
  role: '', //id
};

app.use(session({
  secret: 'no',
  resave: false,
  saveUninitialized: false,
}));

app.get('/', (req, res) => {
  req.session.dauth = false;
  res.end(`Hi!`);
});

app.get('/discord', (req, res) => {
  req.session.dauth = true;
  discord.request(req, res);
});

app.get('/callback', async function (req, res) {
  if (req.session.dauth) {
    req.session.dresult = await discord.response(req);
    res.redirect("/data");
  } else res.redirect("/");
});

app.get('/data', async (req, res) => {
  if (req.session.dauth) {
    const result = req.session.dresult;
    if (!result.object) res.redirect('/error');
    else {
      const isAuth = await bot.hasUserRole(botConfig.guild, result.object.id, botConfig.role);
      let response;
      if (isAuth) response = "Hi, my VIP";
      else response = "Nope. Don't try";
      res.end(response);
    }
  } else {
    res.redirect("/");
  }
});

app.get('/error', (req, res) => {
  if (req.session.dauth) {
    const result = req.session.dresult;
    let response;
    if (result.cancel_by_user) response = "Canceled by user"
    else if (result.error) response = `Error: ${JSON.stringify(result.error)}`;
    else response = 'Unknown error';

    res.end(response);
  } else {
    res.redirect("/");
  }
});

bot.start(botConfig.token)
  .then(() => app.listen(3000, () => console.log('Server ready')));

```