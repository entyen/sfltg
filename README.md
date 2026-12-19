# Sunflower Land Telegram companion

A Node.js Telegram bot that links a Sunflower Land farm to a chat, reads the farm's inventory, and sends alerts when tracked resources are ready. The player can toggle alerts in a grammY menu. Mongoose stores farm and notification state, and a scheduled job checks which reminders are due.

**Entry point:** [`bot.js`](./bot.js) (`npm start`). The project expects MongoDB, a local `config.json`, Telegram bot credentials, and access to the game data and blockchain services it reads. The public repository is a source snapshot, not a hosted bot; compatibility with the current game services has not been verified.
