[2/22, 08:32] Adv. Sheikh Tayyab: {
  "name": "qh-ludochess-backend",
  "version": "1.0.0",
  "description": "Skill Gaming Platform",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "socket.io": "^4.6.1",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "express-validator": "^7.0.1",
    "axios": "^1.5.0",
    "uuid": "^9.0.0",
    "moment": "^2.29.4",
    "helmet": "^7.0.0",
    "express-rate-limit": "^6.10.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  },
  "engines": {
    "node": ">=16.0.0"
  }
}
[2/22, 08:32] Adv. Sheikh Tayyab: const express = require('express');
const http = require('http');
const socketIo = require('socket.io');
const mongoose = require('mongoose');
const cors = require('cors');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
require('dotenv').config();

const app = express();
const server = http.createServer(app);

// Socket.io setup
const io = socketIo(server, {
  cors: {
    origin: "*",
    methods: ["GET", "POST"]
  },
  transports: ['websocket', 'polling']
});

// Security Middleware
app.use(helmet());
app.use(cors());
app.use(express.json({ limit: '10mb' }));

// Rate Limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
});
app.use('/api/', limiter);

// MongoDB Connection
const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true
    });
    console.log('✅ MongoDB Connected');
  } catch (err) {
    console.error('❌ MongoDB Error:', err);
    process.exit(1);
  }
};
connectDB();

// Routes
app.use('/api/auth', require('./routes/auth'));
app.use('/api/games', require('./routes/games'));
app.use('/api/wallet', require('./routes/wallet'));
app.use('/api/admin', require('./routes/admin'));

// Socket.io Game Logic
require('./socket/gameSocket')(io);

// Health Check
app.get('/', (req, res) => {
  res.json({ 
    status: 'QH LudoChess Server Running',
    version: '1.0.0',
    timestamp: new Date().toISOString(),
    env: process.env.NODE_ENV || 'development'
  });
});

// Error Handling
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ 
    success: false, 
    message: 'Something went wrong!',
    error: process.env.NODE_ENV === 'development' ? err.message : undefined
  });
});

const PORT = process.env.PORT || 5000;
server.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
});
[2/22, 08:32] Adv. Sheikh Tayyab: NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://qhadmin:5050_PASSWORD@qh-ludochess-cluster.xxxxx.mongodb.net/qhludochess?retryWrites=true&w=majority
JWT_SECRET=QH_LudoChess_Secret_Key_2026_Random_String
[2/22, 08:33] Adv. Sheikh Tayyab: config/
models/
routes/
middleware/
socket/
utils/
[2/22, 08:33] Adv. Sheikh Tayyab: const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGODB_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log(`MongoDB Connected: ${conn.connection.host}`);
  } catch (error) {
    console.error(`Error: ${error.message}`);
    process.exit(1);
  }
};

module.exports = connectDB;
[2/22, 08:34] Adv. Sheikh Tayyab: const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  phone: {
    type: String,
    required: true,
    unique: true,
    trim: true
  },
  username: {
    type: String,
    required: true,
    unique: true,
    trim: true,
    minlength: 3,
    maxlength: 20
  },
  password: {
    type: String,
    required: true
  },
  wallet: {
    balance: { type: Number, default: 0 },
    deposited: { type: Number, default: 0 },
    withdrawn: { type: Number, default: 0 },
    winnings: { type: Number, default: 0 }
  },
  stats: {
    gamesPlayed: { type: Number, default: 0 },
    wins: { type: Number, default: 0 },
    losses: { type: Number, default: 0 },
    draws: { type: Number, default: 0 },
    totalEarnings: { type: Number, default: 0 },
    rank: { type: Number, default: 0 },
    rating: { type: Number, default: 1000 }
  },
  referralCode: {
    type: String,
    unique: true
  },
  referredBy: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    default: null
  },
  referrals: [{
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    earned: { type: Number, default: 0 },
    date: { type: Date, default: Date.now }
  }],
  isVerified: { type: Boolean, default: false },
  isActive: { type: Boolean, default: true },
  isAdmin: { type: Boolean, default: false },
  lastLogin: { type: Date },
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
});

userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

userSchema.pre('save', function(next) {
  if (!this.referralCode) {
    this.referralCode = 'QH' + Math.random().toString(36).substring(2, 8).toUpperCase();
  }
  next();
});

module.exports = mongoose.model('User', userSchema);
[2/22, 08:34] Adv. Sheikh Tayyab: const mongoose = require('mongoose');

const gameSchema = new mongoose.Schema({
  gameType: {
    type: String,
    enum: ['ludo', 'chess'],
    required: true
  },
  players: [{
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    color: String,
    status: { type: String, enum: ['playing', 'left', 'won', 'lost', 'draw'], default: 'playing' },
    position: mongoose.Schema.Types.Mixed,
    ratingChange: { type: Number, default: 0 }
  }],
  status: {
    type: String,
    enum: ['waiting', 'active', 'paused', 'completed', 'cancelled'],
    default: 'waiting'
  },
  currentTurn: {
    player: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    color: String,
    startedAt: { type: Date }
  },
  moves: [{
    player: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    move: mongoose.Schema.Types.Mixed,
    timestamp: { type: Date, default: Date.now }
  }],
  tournament: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Tournament',
    default: null
  },
  entryFee: { type: Number, default: 0 },
  prizePool: { type: Number, default: 0 },
  winner: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    default: null
  },
  timeControl: {
    initial: { type: Number, default: 600 },
    increment: { type: Number, default: 0 }
  },
  startedAt: { type: Date },
  endedAt: { type: Date },
  chat: [{
    sender: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    message: String,
    timestamp: { type: Date, default: Date.now }
  }],
  createdAt: { type: Date, default: Date.now }
});

module.exports = mongoose.model('Game', gameSchema);
[2/22, 08:34] Adv. Sheikh Tayyab: const mongoose = require('mongoose');

const tournamentSchema = new mongoose.Schema({
  name: { type: String, required: true },
  gameType: {
    type: String,
    enum: ['ludo', 'chess'],
    required: true
  },
  status: {
    type: String,
    enum: ['registration_open', 'registration_closed', 'live', 'completed', 'cancelled'],
    default: 'registration_open'
  },
  maxPlayers: { type: Number, required: true },
  minPlayers: { type: Number, default: 2 },
  entryFee: { type: Number, default: 0 },
  prizePool: { type: Number, default: 0 },
  prizes: {
    first: { type: Number, default: 0 },
    second: { type: Number, default: 0 },
    third: { type: Number, default: 0 }
  },
  participants: [{
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    joinedAt: { type: Date, default: Date.now },
    status: { type: String, enum: ['active', 'eliminated', 'winner'], default: 'active' }
  }],
  game: { type: mongoose.Schema.Types.ObjectId, ref: 'Game', default: null },
  scheduledAt: { type: Date, required: true },
  startedAt: { type: Date },
  completedAt: { type: Date },
  createdAt: { type: Date, default: Date.now }
});

module.exports = mongoose.model('Tournament', tournamentSchema);
[2/22, 08:34] Adv. Sheikh Tayyab: const mongoose = require('mongoose');

const transactionSchema = new mongoose.Schema({
  user: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  type: {
    type: String,
    enum: ['deposit', 'withdrawal', 'entry_fee', 'prize', 'referral_bonus', 'refund'],
    required: true
  },
  amount: {
    type: Number,
    required: true
  },
  method: {
    type: String,
    enum: ['easypaisa', 'jazzcash', 'bank_transfer', 'wallet'],
    required: true
  },
  status: {
    type: String,
    enum: ['pending', 'processing', 'completed', 'failed', 'cancelled'],
    default: 'pending'
  },
  gateway: {
    name: String,
    transactionId: String,
    reference: String,
    response: mongoose.Schema.Types.Mixed
  },
  relatedTo: {
    model: { type: String, enum: ['Game', 'Tournament'] },
    id: { type: mongoose.Schema.Types.ObjectId }
  },
  description: { type: String },
  createdAt: { type: Date, default: Date.now },
  processedAt: { type: Date },
  completedAt: { type: Date }
});

module.exports = mongoose.model('Transaction', transactionSchema);
[2/22, 08:34] Adv. Sheikh Tayyab: const express = require('express');
const router = express.Router();
const jwt = require('jsonwebtoken');
const { body, validationResult } = require('express-validator');
const User = require('../models/User');

const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';

const generateToken = (userId) => {
  return jwt.sign({ userId }, JWT_SECRET, { expiresIn: '7d' });
};

// Register
router.post('/register', [
  body('phone').isMobilePhone().withMessage('Valid phone required'),
  body('username').isLength({ min: 3, max: 20 }).withMessage('Username 3-20 chars'),
  body('password').isLength({ min: 6 }).withMessage('Password min 6 chars')
], async (req, res) => {
  try {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ success: false, errors: errors.array() });
    }

    const { phone, username, password, referralCode } = req.body;

    const existingUser = await User.findOne({ $or: [{ phone }, { username }] });
    if (existingUser) {
      return res.status(400).json({ 
        success: false, 
        message: 'Phone or username already exists' 
      });
    }

    const user = new User({ phone, username, password });

    if (referralCode) {
      const referrer = await User.findOne({ referralCode });
      if (referrer) {
        user.referredBy = referrer._id;
        referrer.referrals.push({ user: user._id });
        await referrer.save();
      }
    }

    await user.save();
    const token = generateToken(user._id);

    res.json({
      success: true,
      message: 'Registration successful',
      token,
      user: {
        id: user._id,
        username: user.username,
        phone: user.phone,
        wallet: user.wallet,
        referralCode: user.referralCode
      }
    });

  } catch (error) {
    console.error(error);
    res.status(500).json({ success: false, message: 'Server error' });
  }
});

// Login
router.post('/login', async (req, res) => {
  try {
    const { phone, password } = req.body;

    const user = await User.findOne({ phone });
    if (!user) {
      return res.status(400).json({ success: false, message: 'Invalid credentials' });
    }

    const isMatch = await user.comparePassword(password);
    if (!isMatch) {
      return res.status(400).json({ success: false, message: 'Invalid credentials' });
    }

    user.lastLogin = new Date();
    await user.save();

    const token = generateToken(user._id);

    res.json({
      success: true,
      token,
      user: {
        id: user._id,
        username: user.username,
        phone: user.phone,
        wallet: user.wallet,
        stats: user.stats,
        referralCode: user.referralCode
      }
    });

  } catch (error) {
    console.error(error);
    res.status(500).json({ success: false, message: 'Server error' });
  }
});

module.exports = router;
[2/22, 08:35] Adv. Sheikh Tayyab: const express = require('express');
const router = express.Router();
const Game = require('../models/Game');
const Tournament = require('../models/Tournament');
const User = require('../models/User');

// Get tournaments
router.get('/tournaments', async (req, res) => {
  try {
    const { gameType, status } = req.query;
    const query = {};
    if (gameType) query.gameType = gameType;
    if (status) query.status = status;
    else query.status = { $in: ['registration_open', 'live'] };

    const tournaments = await Tournament.find(query)
      .populate('participants.user', 'username stats.rating')
      .sort({ scheduledAt: 1 });

    res.json({ success: true, tournaments });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Join tournament
router.post('/join', async (req, res) => {
  try {
    const { tournamentId, userId } = req.body;
    
    const tournament = await Tournament.findById(tournamentId);
    if (!tournament) {
      return res.status(404).json({ success: false, message: 'Tournament not found' });
    }

    const alreadyJoined = tournament.participants.some(p => p.user.toString() === userId);
    if (alreadyJoined) {
      return res.status(400).json({ success: false, message: 'Already joined' });
    }

    if (tournament.participants.length >= tournament.maxPlayers) {
      return res.status(400).json({ success: false, message: 'Tournament full' });
    }

    const user = await User.findById(userId);
    if (user.wallet.balance < tournament.entryFee) {
      return res.status(400).json({ success: false, message: 'Insufficient balance' });
    }

    user.wallet.balance -= tournament.entryFee;
    await user.save();

    tournament.participants.push({ user: userId });
    await tournament.save();

    res.json({ 
      success: true, 
      message: 'Joined successfully',
      tournament,
      balance: user.wallet.balance
    });

  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

module.exports = router;
[2/22, 08:35] Adv. Sheikh Tayyab: const express = require('express');
const router = express.Router();
const User = require('../models/User');
const Transaction = require('../models/Transaction');

// Get wallet balance
router.get('/balance/:userId', async (req, res) => {
  try {
    const user = await User.findById(req.params.userId).select('wallet');
    if (!user) {
      return res.status(404).json({ success: false, message: 'User not found' });
    }
    res.json({ success: true, wallet: user.wallet });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Get transactions
router.get('/transactions/:userId', async (req, res) => {
  try {
    const transactions = await Transaction.find({ user: req.params.userId })
      .sort({ createdAt: -1 })
      .limit(50);
    res.json({ success: true, transactions });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

module.exports = router;
[2/22, 08:35] Adv. Sheikh Tayyab: const express = require('express');
const router = express.Router();
const User = require('../models/User');
const Game = require('../models/Game');
const Tournament = require('../models/Tournament');

// Get dashboard stats
router.get('/stats', async (req, res) => {
  try {
    const totalUsers = await User.countDocuments();
    const totalGames = await Game.countDocuments();
    const totalTournaments = await Tournament.countDocuments();
    const activeTournaments = await Tournament.countDocuments({ status: 'live' });

    res.json({
      success: true,
      stats: {
        totalUsers,
        totalGames,
        totalTournaments,
        activeTournaments
      }
    });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

module.exports = router;
[2/22, 08:35] Adv. Sheikh Tayyab: const jwt = require('jsonwebtoken');
const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';

module.exports = (req, res, next) => {
  try {
    const token = req.header('Authorization')?.replace('Bearer ', '');
    if (!token) {
      return res.status(401).json({ success: false, message: 'No token, authorization denied' });
    }

    const decoded = jwt.verify(token, JWT_SECRET);
    req.userId = decoded.userId;
    next();
  } catch (error) {
    res.status(401).json({ success: false, message: 'Token is not valid' });
  }
};
[2/22, 08:35] Adv. Sheikh Tayyab: const Game = require('../models/Game');
const User = require('../models/User');

module.exports = (io) => {
  const games = new Map();
  
  io.on('connection', (socket) => {
    console.log('User connected:', socket.id);
    
    socket.on('join-game', async (data) => {
      const { gameId, userId } = data;
      socket.join(gameId);
      socket.gameId = gameId;
      socket.userId = userId;
      
      if (!games.has(gameId)) {
        const game = await Game.findById(gameId).populate('players.user');
        games.set(gameId, {
          game: game,
          state: initializeGameState(game),
          sockets: new Map()
        });
      }
      
      const gameRoom = games.get(gameId);
      gameRoom.sockets.set(userId, socket);
      socket.emit('game-state', gameRoom.state);
      socket.to(gameId).emit('player-joined', { userId });
      
      if (gameRoom.sockets.size === gameRoom.game.players.length) {
        startGame(gameId);
      }
    });
    
    socket.on('make-move', async (data) => {
      const { gameId, move } = data;
      const gameRoom = games.get(gameId);
      if (!gameRoom) return;
      
      updateGameState(gameRoom, move);
      
      await Game.findByIdAndUpdate(gameId, {
        $push: { moves: { player: socket.userId, move: move } }
      });
      
      io.to(gameId).emit('move-made', {
        player: socket.userId,
        move: move,
        state: gameRoom.state
      });
    });
    
    socket.on('send-message', (data) => {
      const { gameId, message } = data;
      io.to(gameId).emit('new-message', {
        sender: socket.userId,
        message: message,
        timestamp: new Date()
      });
    });
    
    socket.on('disconnect', () => {
      console.log('User disconnected:', socket.id);
      if (socket.gameId && socket.userId) {
        const gameRoom = games.get(socket.gameId);
        if (gameRoom) {
          gameRoom.sockets.delete(socket.userId);
          io.to(socket.gameId).emit('player-disconnected', { userId: socket.userId });
        }
      }
    });
  });
  
  function initializeGameState(game) {
    if (game.gameType === 'ludo') {
      return {
        type: 'ludo',
        currentPlayer: 0,
        dice: null,
        positions: {
          red: [0, 0, 0, 0],
          green: [0, 0, 0, 0],
          yellow: [0, 0, 0, 0],
          blue: [0, 0, 0, 0]
        }
      };
    } else {
      return {
        type: 'chess',
        currentPlayer: 'white',
        board: initializeChessBoard()
      };
    }
  }
  
  function initializeChessBoard() {
    // Simplified chess board
    return [];
  }
  
  function startGame(gameId) {
    const gameRoom = games.get(gameId);
    gameRoom.game.status = 'active';
    gameRoom.game.startedAt = new Date();
    gameRoom.game.save();
    io.to(gameId).emit('game-started', { state: gameRoom.state });
  }
  
  function updateGameState(gameRoom, move) {
    // Game-specific logic
  }
};
[2/22, 08:36] Adv. Sheikh Tayyab: // EasyPaisa / JazzCash integration placeholder
const processPayment = async (amount, method, userId) => {
  // Implementation for Pakistani payment gateways
  return { success: true, transactionId: 'TXN' + Date.now() };
};

module.exports = { processPayment };
[2/22, 08:36] Adv. Sheikh Tayyab: const generateReferralCode = () => {
  return 'QH' + Math.random().toString(36).substring(2, 8).toUpperCase();
};

const calculatePrize = (entryFee, players) => {
  return entryFee * players * 0.9; // 90% prize pool, 10% commission
};

module.exports = { generateReferralCode, calculatePrize };
[2/22, 08:36] Adv. Sheikh Tayyab: cd QH-LudoChess-Backend
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/QH-LudoChess-Backend.git
git push -u origin main