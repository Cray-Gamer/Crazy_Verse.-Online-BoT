const mineflayer = require('mineflayer');
require('./keep_alive');

const BOT_USERNAME = 'AFKBot';
const SERVER_HOST = 'play-Crazy_Verse.aternos.me';
const SERVER_PORT = 54885;
const VERSION = '1.21.1';

function createBot() {
  console.log('Connecting to server...');
  
  const bot = mineflayer.createClient({
    host: SERVER_HOST,
    port: SERVER_PORT,
    username: BOT_USERNAME,
    version: VERSION,
  });

  bot.on('spawn', () => {
    console.log('✅ Bot spawned! AFK running...');
    startAFK(bot);
  });

  bot.on('chat', (username, message) => {
    console.log(`💬 ${username}: ${message}`);
  });

  bot.on('kicked', (reason) => {
    console.log('❌ Kicked:', reason);
    console.log('🔄 Reconnecting in 15s...');
    setTimeout(createBot, 15000);
  });

  bot.on('error', (err) => {
    console.log('⚠️ Error:', err.message);
    console.log('🔄 Reconnecting in 15s...');
    setTimeout(createBot, 15000);
  });

  bot.on('end', () => {
    console.log('🔌 Disconnected');
    console.log('🔄 Reconnecting in 15s...');
    setTimeout(createBot, 15000);
  });
}

function startAFK(bot) {
  // Rotate head to avoid AFK kick
  setInterval(() => {
    bot.look(bot.entity.yaw + 0.1, bot.entity.pitch, false);
  }, 1000);

  // Jump every 4 minutes
  setInterval(() => {
    bot.setControlState('jump', true);
    setTimeout(() => bot.setControlState('jump', false), 500);
  }, 240000);

  // Small walk every 3 minutes
  setInterval(() => {
    bot.setControlState('forward', true);
    setTimeout(() => bot.setControlState('forward', false), 1000);
  }, 180000);
}

createBot();
