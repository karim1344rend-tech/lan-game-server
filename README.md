const express = require('express');
const http = require('http');
const socketIO = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = socketIO(server, {
  cors: {
    origin: "*",
  }
});

// وقتی کاربر وصل میشه
io.on('connection', (socket) => {
  console.log('یک بازیکن وصل شد:', socket.id);

  // وقتی از یک اتاق پیام میاد
  socket.on('join-room', (room) => {
    socket.join(room);
    console.log(`کاربر ${socket.id} وارد اتاق ${room} شد`);
  });

  socket.on('send-data', (data) => {
    // ارسال به همه در همان اتاق
    io.to(data.room).emit('receive-data', data.message);
  });

  // وقتی قطع اتصال
  socket.on('disconnect', () => {
    console.log('یک بازیکن خارج شد:', socket.id);
  });
});

// پورت برای Render
const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`🚀 سرور روی پورت ${PORT} فعال شد`);
});
