# Anit-spammer bot (Asby)

Asby is an discord bot for catching spammers, inspired by [honey pot bot](https://www.honeypotbot.com/)

Bots commands :
- /csch - create new spam-room
- /ssch - set the current chat to spam-room
- /config - config bots parameters for the guild
- /acquit - cancel all the punishments includes the continouesly message deletation state.


---
## How can I host Asby

First, you need a Docker environment installed on your machine:

- **Docker Engine** (v20.10 or higher)
- **Docker Compose** (v2.0 or higher)

> **Note:** On Windows and macOS, installing [Docker Desktop](https://docker.com) also includes both tools out of the box.

---
### 1. create bot

1.1 Create the client 
- Go to [Discord developers portal](https://discord.com/developers/applications/) and go to `New Application` to create your first bot.

1.2 Config permission 
- Go to `Bot` -> `Privileged Gateway Intents` and check all box.

1.3 Get your bot token 
- Go to `reset token` botton in `Bot` page (same page as the number 2), the token will show up only one time so make sure you copy the token or you will have to click the reset token again ( the old token will not be useable anymore ).


1.4 Invite your bot to your guild 
- Go to `Installation` -> `Default Install Settings` -> `Scopes`, and add `bot`. Then at the `Permissions` field, add `Administrator`.
- now at `Install Link` you should be able to see the URL like `https://discord.com/oauth2/...`, go to that link, and it should leads you to bot invite page.

**Don't forget to save your change in every actions you made.**

> **Warning :** Don't let anyone get this token, or they will have an access to your bot. 

---

### 2. setup environments file

2.1 rename the file `example-env` to `.env`

2.2 replace `BOT_TOKEN` filed with your bot token

2.3 replace `POSTGRES_PASSWORD` with your password, this is the password to access database so don't let it expose.

---
### 3. run your bot.

build the container and start the bot :
```bash
docker compose up --build
```

if you want to stop the bot :
```bash
docker compose down
```

reset bots database :
```bash
docker compose down -v
```
---

## Database fields :
| name | note | data type |
|---|---|---|
| guild | primary key | int |
| chids | spam room channel IDs | array | 
| punishment | ban/ kick/ timeout | string |
| timeoutDuration | second | int |
| minRooms | minimum of send msg spam room | int |
| msgCacheDelAmount | max 50 | int |
| msgCacheDelTime | max 1800 second | int |
| msgCachingDuration | max 1800 second | int |
| msgCachingAmount | max 50 | int |
| timeGap | max 50 | int |
---