/*
Project: Minecraft Bot Web Panel (single-file demo)
Type: code/react (previewable)

What this package provides:
- A React frontend (App) that shows server IP and provides a command input.
- Example backend (Node.js + Express + Socket.IO + mineflayer) included below as server.js content in a comment block.
- README and run instructions included here.

IMPORTANT:
- This is a developer starter project. You must run the backend (server.js) on a machine that can reach the target Minecraft server.
- This example uses mineflayer (Minecraft Java edition bot). For Bedrock, a different library is required.
- You must supply valid Minecraft account credentials or use an offline-mode server. Be careful: storing credentials is sensitive.
- I cannot deploy servers for you; I provide code and instructions so you can run it locally or on a VPS.

--- README ---

# Minecraft Bot Web Panel (Starter)

Features:
- Show a configured Minecraft server IP/port.
- Connects a bot to the server using mineflayer.
- Web UI to send chat commands to the bot and see bot messages.

Components:
- Frontend: React (single-file App) — served by a static server or dev server.
- Backend: Node.js + Express + Socket.IO + mineflayer.

Security notes:
- Do NOT commit Minecraft account passwords to public repos.
- Prefer using a throwaway account or an offline-mode server for testing.

--- Frontend (App.jsx) ---

import React, { useEffect, useState } from 'react';
import io from 'socket.io-client';

// Adjust this to the URL where your backend runs (same-origin or full URL)
const SOCKET_URL = (window.location.hostname === 'localhost') ? 'http://localhost:3001' : window.location.origin;

export default function App() {
  const [socket, setSocket] = useState(null);
  const [logs, setLogs] = useState([]);
  const [command, setCommand] = useState('');
  const [serverInfo, setServerInfo] = useState({ ip: 'play.example.com', port: 25565 });
  const [botStatus, setBotStatus] = useState('disconnected');
  const [username, setUsername] = useState('web-bot');

  useEffect(() => {
    const s = io(SOCKET_URL, { transports: ['websocket'] });
    setSocket(s);

    s.on('connect', () => appendLog('Connected to backend'));
    s.on('bot-status', (st) => setBotStatus(st));
    s.on('bot-log', (msg) => appendLog(msg));
    s.on('server-info', (info) => setServerInfo(info));

    return () => s.close();
  }, []);

  function appendLog(msg) {
    setLogs(l => [...l.slice(-200), `[${new Date().toLocaleTimeString()}] ${msg}`]);
  }

  function sendCommand(e) {
    e.preventDefault();
    if (!command.trim()) return;
    socket.emit('bot-command', { cmd: command });
    appendLog(`> ${command}`);
    setCommand('');
  }

  function connectBot() {
    socket.emit('bot-connect', { username });
  }

  function disconnectBot() {
    socket.emit('bot-disconnect');
  }

  return (
    <div className="min-h-screen bg-slate-50 p-6">
      <div className="max-w-3xl mx-auto bg-white rounded-2xl shadow p-6">
        <h1 className="text-2xl font-bold mb-2">Minecraft Bot Web Panel</h1>
        <p className="text-sm text-gray-600 mb-4">Server IP: <strong>{serverInfo.ip}:{serverInfo.port}</strong></p>

        <div className="mb-4">
          <label className="block text-sm">Bot username</label>
          <input value={username} onChange={e => setUsername(e.target.value)} className="w-full p-2 border rounded" />
        </div>

        <div className="flex gap-2 mb-4">
          <button onClick={connectBot} className="px-4 py-2 rounded bg-blue-600 text-white">Connect Bot</button>
          <button onClick={disconnectBot} className="px-4 py-2 rounded bg-red-500 text-white">Disconnect Bot</button>
          <span className="ml-auto text-sm">Status: <strong>{botStatus}</strong></span>
        </div>

        <form onSubmit={sendCommand} className="mb-4">
          <input value={command} onChange={e => setCommand(e.target.value)} placeholder="Type a command or chat message for the bot" className="w-full p-2 border rounded" />
        </form>

        <div className="bg-black text-white rounded p-3 h-64 overflow-y-auto font-mono text-sm">
          {logs.map((l, idx) => <div key={idx}>{l}</div>)}
        </div>

        <p className="text-xs text-gray-500 mt-3">Note: This is a local demo. Backend must be run separately.</p>
      </div>
    </div>
  );
}

/*
--- Backend (server.js) ---

// Node.js backend using Express, Socket.IO, and mineflayer
// Save as server.js and run `npm install express socket.io mineflayer` first.

const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const mineflayer = require('mineflayer');

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: '*' } });

app.use(express.static('public'));

let bot = null;
let currentServer = { ip: 'play.example.com', port: 25565 };

io.on('connection', (socket) => {
  console.log('web client connected');
  socket.emit('server-info', currentServer);

  socket.on('bot-connect', async ({ username, password, host, port }) => {
    if (bot) {
      socket.emit('bot-log', 'Bot already connected');
      return;
    }
    const options = {
      host: host || currentServer.ip,
      port: port || currentServer.port,
      username: username || 'web-bot',
      // password: password, // optional — for online-mode servers with email accounts
      version: false,
    };
    try {
      bot = mineflayer.createBot(options);
      socket.emit('bot-status', 'connecting');

      bot.on('login', () => {
        io.emit('bot-status', 'connected');
        io.emit('bot-log', `Bot logged in as ${bot.username}`);
      });

      bot.on('end', () => {
        io.emit('bot-status', 'disconnected');
        io.emit('bot-log', 'Bot connection ended');
        bot = null;
      });

      bot.on('chat', (username, message) => {
        io.emit('bot-log', `<chat> ${username}: ${message}`);
      });

      bot.on('error', (err) => {
        io.emit('bot-log', `<error> ${err.message}`);
      });

    } catch (err) {
      socket.emit('bot-log', `Failed to create bot: ${err.message}`);
      bot = null;
    }
  });

  socket.on('bot-disconnect', () => {
    if (bot) {
      bot.quit('Disconnect requested by web UI');
    }
  });

  socket.on('bot-command', ({ cmd }) => {
    if (!bot) {
      socket.emit('bot-log', 'Bot is not connected');
      return;
    }
    // Simple handling: if command starts with '/', send bot.chat as chat or command
    if (cmd.startsWith('/')) {
      // execute as command (via chat) — server must accept commands for bot user
      bot.chat(cmd);
      io.emit('bot-log', `<sent command> ${cmd}`);
    } else {
      bot.chat(cmd);
      io.emit('bot-log', `<sent chat> ${cmd}`);
    }
  });
});

const PORT = process.env.PORT || 3001;
server.listen(PORT, () => console.log(`Server listening on ${PORT}`));

*/

/*
--- How to run locally ---
1. Create a new folder. Put the frontend React app (App.jsx) inside a React project (e.g., created with Vite or Create React App).
2. Save server.js to the project root and run: `npm init -y && npm install express socket.io mineflayer`
3. Start the backend: `node server.js` (ensure Node.js v18+)
4. Start the frontend dev server (e.g., `npm run dev` for Vite).
5. Open the frontend, click Connect Bot. The backend will create a mineflayer bot and emit logs to the UI.

--- Notes & Next steps ---
- For authenticated Microsoft accounts, you'll need to follow mineflayer's auth docs (using `client.auth` or environment variables).
- For Bedrock edition, consider using `bedrock-protocol` or `node-minecraft-protocol` variants.
- To host publicly, deploy backend to a VPS and open port 3001. Use HTTPS and secure the Socket.IO connection.
*/
