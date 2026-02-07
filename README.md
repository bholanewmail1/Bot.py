## Railway Deploy

Upload these files to Railway (make sure they are at ROOT, not inside a folder).

### Variables (Railway -> Service -> Variables)
- BOT_TOKEN = your bot token
- DB_FILE = /data/userbot_data.db

### Volume (Recommended)
Railway -> Service -> Volumes -> Add Volume
Mount path: /data
