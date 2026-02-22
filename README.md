# 🎮 QH LudoChess Backend

A comprehensive Node.js/Express backend for the **QH LudoChess Skill Gaming Platform** - featuring real-time Ludo and Chess games, tournaments, wallet management, and referral system.

---

## ✨ Features

- 🎯 **Real-time Gaming** - Ludo & Chess with Socket.io
- 🏆 **Tournament System** - Create and manage tournaments
- 💰 **Wallet Management** - Balance tracking, deposits, withdrawals
- 👥 **Referral Program** - Earn commissions from referrals
- 🔐 **Secure Authentication** - JWT-based auth with bcrypt hashing
- 📊 **Player Stats** - Ratings, rankings, win/loss tracking
- 💬 **In-game Chat** - Real-time messaging during games
- 🛡️ **Security** - Helmet, Rate Limiting, Input Validation

---

## 🚀 Quick Start (3 Commands)

```bash
cd qkadmin
bash setup.sh
npm install
npm start
```

That's it! The `setup.sh` script creates everything automatically.

---

## 📋 Installation Steps

### Option 1: Auto-Install (Recommended)
```bash
# 1. Clone the repository
git clone https://github.com/sheikhTayyab365/qkadmin.git
cd qkadmin

# 2. Run the setup script (creates all files)
bash setup.sh

# 3. Install dependencies
npm install

# 4. Edit .env and add your MongoDB password
nano .env

# 5. Start the server
npm start
```

### Option 2: Manual Installation
```bash
npm install
npm start
```

---

## 📁 Project Structure

```
qkadmin/
├── config/
│   └── db.js                 # MongoDB connection
├── models/
│   ├── User.js              # User schema with wallet & stats
│   ├── Game.js              # Game schema for Ludo/Chess
│   ├── Tournament.js        # Tournament management
│   └── Transaction.js       # Payment transactions
├── routes/
│   ├── auth.js              # Authentication endpoints
│   ├── games.js             # Game & tournament routes
│   ├── wallet.js            # Wallet operations
│   └── admin.js             # Admin dashboard
├── middleware/
│   └── auth.js              # JWT verification
├── socket/
│   └── gameSocket.js        # Real-time game events
├── utils/
│   ├── payment.js           # Payment processing
│   └── helpers.js           # Utility functions
├── server.js                # Main server file
├── package.json             # Dependencies
├── .env                     # Environment variables
└── .gitignore              # Git ignore rules
```

---

## 🔌 API Endpoints

### Authentication
```
POST   /api/auth/register     # Register new user
POST   /api/auth/login        # Login user
```

### Games & Tournaments
```
GET    /api/games/tournaments           # List all tournaments
POST   /api/games/join                  # Join a tournament
```

### Wallet
```
GET    /api/wallet/balance/:userId      # Get wallet balance
GET    /api/wallet/transactions/:userId # Get transactions
```

### Admin
```
GET    /api/admin/stats                 # Get platform statistics
```

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://qhadmin:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/qhludochess?retryWrites=true&w=majority
JWT_SECRET=QH_LudoChess_Secret_2026_Random_String_12345
```

**Important:** Replace `YOUR_PASSWORD` with your actual MongoDB password!

---

## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| **express** | Web framework |
| **mongoose** | MongoDB ODM |
| **socket.io** | Real-time communication |
| **jsonwebtoken** | JWT authentication |
| **bcryptjs** | Password hashing |
| **cors** | Cross-origin requests |
| **helmet** | Security headers |
| **express-rate-limit** | Rate limiting |
| **express-validator** | Input validation |

---

## 🛠️ Development

Run with auto-reload using nodemon:

```bash
npm run dev
```

---

## 📊 Database Models

### User
- Phone, Username, Password (hashed)
- Wallet (balance, deposited, withdrawn, winnings)
- Stats (gamesPlayed, wins, losses, rating, rank)
- Referral system with commission tracking

### Game
- Players with color assignment
- Move history with timestamps
- Tournament reference
- Chat messages
- Time controls (for chess)

### Tournament
- Entry fees and prize distribution
- Participant management
- Status tracking (registration, live, completed)
- Scheduled time

### Transaction
- Type (deposit, withdrawal, entry fee, prize, referral)
- Payment method (EasyPaisa, JazzCash, Bank, Wallet)
- Status tracking (pending, processing, completed)

---

## 🎮 Socket Events

### Game Events
```javascript
'join-game'          // Player joins game
'make-move'          // Player makes a move
'game-started'       // Game starts
'move-made'          // Broadcast move to players
'send-message'       // In-game chat
'new-message'        # Broadcast message
'player-disconnected' // Player left game
```

---

## 🔒 Security Features

- ✅ JWT token-based authentication
- ✅ Bcrypt password hashing (12 rounds)
- ✅ Rate limiting (100 requests per 15 min)
- ✅ CORS configuration
- ✅ Helmet security headers
- ✅ Input validation with express-validator
- ✅ MongoDB injection protection

---

## 📝 Sample Request

### Register User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "+923001234567",
    "username": "player123",
    "password": "securepass123",
    "referralCode": "QH1A2B3C"
  }'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "+923001234567",
    "password": "securepass123"
  }'
```

---

## 🐛 Troubleshooting

**MongoDB Connection Error?**
- Check your `.env` file
- Verify MongoDB password is correct
- Ensure IP whitelist in MongoDB Atlas

**Port 5000 already in use?**
```bash
PORT=3000 npm start
```

**Socket.io connection issues?**
- Check CORS settings in `server.js`
- Ensure WebSocket is enabled on your server

---

## 👨‍💻 Author

**Sheikh Tayyab** - Full Stack Developer  
GitHub: [@sheikhTayyab365](https://github.com/sheikhTayyab365)

---

## 📄 License

This project is proprietary. All rights reserved.

---

## 🤝 Support

For issues and questions, please open an issue on GitHub.

**Happy Gaming! 🎮✨**