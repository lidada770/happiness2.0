需要实现一个网页版小游戏，游戏的主要功能是在240S内，通过电脑键盘左右方向键或手机屏幕滑动操作游戏人物来接住从天而降的福袋，获得积分。
游戏一共由三个页面构成，分别为:欢迎页、游戏也、结算弹窗页。
1.欢迎页:    
页面构成:  
    欢迎页由“背景”和“开始接宠”按钮组成。“开始接宠”按钮在页面2/3高度的位置。
功能操作:
    点击“开始接福”按钮，进入“游戏页”，并开始播放背景音乐。
 2.游戏页(重要页面):
页面构成:
    由(1)背景图，(2)财宝掉落，(3)玩家角色，(4)淘气值计算 (5)游戏倒计时 组成。游戏页面画面分布:
    背景图
    顶部信息栏
        50%通明底色
        淘气值
        倒计时
游戏画面
    底部有玩家角色
    画面顶部财宝掉落
功能操作(主要游戏逻辑，重点实现)
    1.游戏开始，倒计时自动开始240s计时。计时期间，从**屏幕顶部**自动不断掉落不同的“财宝”和“炸弹”。
    2.用户可通过**使用键盘的左、右键或者手机屏幕**滑动，来操作底部的人物，在底部左右平移滑动，接住掉落的“财宝”，每接住1个财宝，就记10分淘气值。如果接住掉落的“炸弹”则游戏结束。
    3.左上角显示的福气值和30s倒计时，实时计数。4.**当倒计时结束或接到“炸弹”时**，游戏结束。同时，**掉落物暂停**，弹出“结算弹窗”。
3.结算弹窗页:
    当倒计时结束或接到“炸弹”时，弹出“结算弹窗”。
    无需新起一个页面，直接在游戏页中弹出，停止游戏，掉落物暂停，弹出结算弹窗
    弹窗构成:
    1.页面居中弹窗
    2.标题:游戏结束
    3.小标题:淘气值小标题下方:{最终分数}
    4.弹窗下方是一个“再来亿次!”按钮，点击返回游戏欢迎页。
4.图片素材
已准备好游戏图片素材，在当前工程的image文件夹中:
1.欢迎页-背景:welcome_background.png
2.游戏页-背景:game_background.png
3.掉落物素材及对应的图片名:
元宝:yuanbao.png
红包:hongbao.png
福袋:fudai.png
金砖:jintiao.png
钻石:zhuanshi.pngjpg
支红包:zhihongbao.png
双红包:dahongbao.png
用户人物:user.jepg
玩家角色(user.jepg):120x120px掉落物品大小统一:50x50px
5.音频素材
当前已准备好需要用到的音频素材，在当前工程的music文件夹中。
全局背景音乐，持续循环播放:background__music.mp3
开始游戏和再来按钮的按钮点击音效:button.mp3
接住炸弹时的音效:bomb.mp3
接住元宝、红包的音效:music1.mp3
接住福袋、金砖的音效:music2.mp3
接住钻石、支红包的音效:music3.mp3
接住双红包的音效:music4.mp3
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>接宠小游戏</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            width: 100vw;
            height: 100vh;
            overflow: hidden;
            font-family: 'Microsoft YaHei', Arial, sans-serif;
            background: #000;
            touch-action: none;
        }

        /* ========== 预加载页 ========== */
        #loadingPage {
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            position: absolute;
            z-index: 1000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .loading-logo {
            width: 120px;
            height: 120px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 30px;
            animation: pulse 1.5s ease-in-out infinite;
        }

        .loading-logo::before {
            content: '🐱';
            font-size: 60px;
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
                opacity: 1;
            }
            50% {
                transform: scale(1.1);
                opacity: 0.8;
            }
        }

        .loading-text {
            color: white;
            font-size: 24px;
            margin-bottom: 20px;
            font-weight: bold;
        }

        .loading-bar {
            width: 300px;
            height: 8px;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 4px;
            overflow: hidden;
            position: relative;
        }

        .loading-progress {
            height: 100%;
            background: linear-gradient(90deg, #ffd700, #ffed4e);
            border-radius: 4px;
            width: 0%;
            transition: width 0.3s ease;
        }

        .loading-percent {
            color: white;
            font-size: 16px;
            margin-top: 10px;
        }

        /* ========== 欢迎页 ========== */
        #welcomePage {
            width: 100%;
            height: 100%;
            background: url('./image/welcome_background.png') no-repeat center center;
            background-size: cover;
            position: absolute;
            z-index: 10;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        #startBtn {
            margin-top: 66vh;
            padding: 15px 60px;
            font-size: 24px;
            background: linear-gradient(135deg, #ff6b6b, #ee5a5a);
            color: white;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        #startBtn:active {
            transform: scale(0.95);
            box-shadow: 0 2px 8px rgba(255, 107, 107, 0.4);
        }

        /* ========== 游戏页 ========== */
        #gamePage {
            width: 100%;
            height: 100%;
            background: url('./image/game_background.png') no-repeat center center;
            background-size: cover;
            position: absolute;
            z-index: 5;
            display: none;
            overflow: hidden;
        }

        /* 顶部信息栏 */
        #infoBar {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 60px;
            background: rgba(255, 255, 255, 0.5);
            display: flex;
            justify-content: space-around;
            align-items: center;
            z-index: 100;
        }

        .info-item {
            font-size: 20px;
            font-weight: bold;
            color: #d4380d;
        }

        .info-item span {
            color: #ff4d4f;
            font-size: 24px;
        }

        /* ========== 玩家角色 ✅ 修改：user.jepg 改为 user.png ========== */
        #player {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            width: 120px;
            height: 120px;
            background: url('./image/user.png') no-repeat center center;
            background-size: contain;
            background-position: center center;
            z-index: 50;
            will-change: transform, left;
            image-rendering: -webkit-optimize-contrast;
            background-repeat: no-repeat;
        }

        /* 掉落物 */
        .dropItem {
            position: absolute;
            width: 50px;
            height: 50px;
            background-size: contain;
            background-repeat: no-repeat;
            background-position: center;
            z-index: 40;
            will-change: top;
        }

        /* ========== 结算弹窗 ========== */
        #resultModal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
            z-index: 200;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background: linear-gradient(135deg, #fff5e6, #ffe6cc);
            border-radius: 20px;
            padding: 40px 60px;
            text-align: center;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            animation: modalPop 0.3s ease-out;
        }

        @keyframes modalPop {
            from {
                transform: scale(0.8);
                opacity: 0;
            }
            to {
                transform: scale(1);
                opacity: 1;
            }
        }

        .modal-title {
            font-size: 32px;
            color: #d4380d;
            margin-bottom: 20px;
        }

        .modal-score {
            font-size: 18px;
            color: #666;
            margin-bottom: 10px;
        }

        .modal-final-score {
            font-size: 48px;
            color: #ff4d4f;
            font-weight: bold;
            margin-bottom: 30px;
        }

        #restartBtn {
            padding: 12px 50px;
            font-size: 20px;
            background: linear-gradient(135deg, #52c41a, #389e0d);
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(82, 196, 26, 0.4);
        }

        #restartBtn:active {
            transform: scale(0.95);
        }

        /* 移动端适配 */
        @media (max-width: 768px) {
            #player {
                width: 100px;
                height: 100px;
            }
            .dropItem {
                width: 40px;
                height: 40px;
            }
            #startBtn {
                padding: 12px 40px;
                font-size: 20px;
            }
            .loading-bar {
                width: 200px;
            }
        }
    </style>
</head>
<body>
    <!-- 预加载页 -->
    <div id="loadingPage">
        <div class="loading-logo"></div>
        <div class="loading-text">正在加载资源...</div>
        <div class="loading-bar">
            <div class="loading-progress" id="loadingProgress"></div>
        </div>
        <div class="loading-percent" id="loadingPercent">0%</div>
    </div>

    <!-- 欢迎页 -->
    <div id="welcomePage">
        <button id="startBtn">开始接宠</button>
    </div>

    <!-- 游戏页 -->
    <div id="gamePage">
        <div id="infoBar">
            <div class="info-item">淘气值：<span id="score">0</span></div>
            <div class="info-item">倒计时：<span id="timer">240</span>s</div>
        </div>
        <div id="player"></div>
    </div>

    <!-- 结算弹窗 -->
    <div id="resultModal">
        <div class="modal-content">
            <div class="modal-title">游戏结束</div>
            <div class="modal-score">淘气值</div>
            <div class="modal-final-score" id="finalScore">0</div>
            <button id="restartBtn">再来亿次!</button>
        </div>
    </div>

    <!-- 背景音乐 -->
    <audio id="bgMusic" loop preload="auto" playsinline webkit-playsinline>
        <source src="./music/background_music.mp3" type="audio/mpeg">
    </audio>

    <script>
        // ========== 游戏配置 ==========
        const CONFIG = {
            GAME_DURATION: 240,
            DROP_INTERVAL_START: 800,
            DROP_INTERVAL_END: 400,
            DROP_SPEED: 3,
            PLAYER_SPEED: 8,
            PLAYER_ACCELERATION: 1.5,
            PLAYER_MAX_SPEED: 12,
            PLAYER_FRICTION: 0.9,
            TREASURES: [
                { name: 'yuanbao', img: 'yuanbao.png', music: 'music1', score: 10 },
                { name: 'hongbao', img: 'hongbao.png', music: 'music1', score: 10 },
                { name: 'fudai', img: 'fudai.png', music: 'music2', score: 10 },
                { name: 'jintiao', img: 'jintiao.png', music: 'music2', score: 10 },
                { name: 'zhuanshi', img: 'zhuanshi.png', music: 'music3', score: 20 },
                { name: 'zhihongbao', img: 'zhihongbao.png', music: 'music3', score: 20 },
                { name: 'dahongbao', img: 'dahongbao.png', music: 'music4', score: 50 }
            ],
            BOMB: { name: 'bomb', img: 'bomb.png' },
            BOMB_RATE: 0.2
        };

        // ========== 资源列表 ✅ 修改：user.jepg 改为 user.png ==========
        const RESOURCES = {
            images: [
                './image/welcome_background.png',
                './image/game_background.png',
                './image/user.png',  // ✅ 已修改
                './image/yuanbao.png',
                './image/hongbao.png',
                './image/fudai.png',
                './image/jintiao.png',
                './image/zhuanshi.png',
                './image/zhihongbao.png',
                './image/dahongbao.png',
                './image/bomb.png'
            ],
            audio: [
                './music/background_music.mp3',
                './music/button.mp3',
                './music/bomb.mp3',
                './music/music1.mp3',
                './music/music2.mp3',
                './music/music3.mp3',
                './music/music4.mp3'
            ]
        };

        // ========== 音频管理器 ==========
        const AudioManager = {
            isUnlocked: false,
            bgMusic: null,
            soundPool: {},
            soundPaths: {
                'btnSound': './music/button.mp3',
                'bombSound': './music/bomb.mp3',
                'music1': './music/music1.mp3',
                'music2': './music/music2.mp3',
                'music3': './music/music3.mp3',
                'music4': './music/music4.mp3'
            },
            
            init() {
                this.bgMusic = document.getElementById('bgMusic');
                this.bgMusic.volume = 0.3;
                this.setupSoundPool();
                this.bindUnlockEvents();
            },
            
            setupSoundPool() {
                Object.keys(this.soundPaths).forEach(key => {
                    this.soundPool[key] = [];
                    for (let i = 0; i < 5; i++) {
                        const audio = new Audio(this.soundPaths[key]);
                        audio.preload = 'auto';
                        audio.volume = 0.5;
                        audio.load();
                        this.soundPool[key].push(audio);
                    }
                });
            },
            
            bindUnlockEvents() {
                const unlock = () => {
                    if (!this.isUnlocked) {
                        this.isUnlocked = true;
                        if (this.bgMusic) {
                            this.bgMusic.play().then(() => {
                                this.bgMusic.pause();
                                this.bgMusic.currentTime = 0;
                            }).catch(e => {});
                        }
                    }
                };
                document.addEventListener('click', unlock, { once: true });
                document.addEventListener('touchstart', unlock, { once: true });
                document.addEventListener('keydown', unlock, { once: true });
            },
            
            playBackgroundMusic() {
                if (!this.isUnlocked) this.isUnlocked = true;
                if (this.bgMusic) {
                    this.bgMusic.currentTime = 0;
                    this.bgMusic.play().catch(e => {});
                }
            },
            
            playSound(soundKey) {
                if (!this.soundPool[soundKey]) return;
                const audio = this.soundPool[soundKey].find(a => a.paused || a.ended);
                if (audio) {
                    audio.currentTime = 0;
                    audio.play().catch(e => {});
                } else {
                    const newAudio = new Audio(this.soundPaths[soundKey]);
                    newAudio.volume = 0.5;
                    newAudio.play().catch(e => {});
                }
            },
            
            getTreasureMusic(treasureName) {
                const treasure = CONFIG.TREASURES.find(t => t.name === treasureName);
                return treasure ? treasure.music : 'music1';
            }
        };

        // ========== 预加载管理器 ==========
        const LoadingManager = {
            total: 0,
            loaded: 0,
            progressEl: document.getElementById('loadingProgress'),
            percentEl: document.getElementById('loadingPercent'),
            loadingPage: document.getElementById('loadingPage'),
            welcomePage: document.getElementById('welcomePage'),
            
            start() {
                this.total = RESOURCES.images.length + RESOURCES.audio.length;
                this.loadImages();
                this.loadAudio();
            },
            
            loadImages() {
                RESOURCES.images.forEach(src => {
                    const img = new Image();
                    img.src = src;
                    img.onload = () => this.updateProgress();
                    img.onerror = () => {
                        console.warn('⚠ 图片加载失败:', src);
                        this.updateProgress();
                    };
                });
            },
            
            loadAudio() {
                RESOURCES.audio.forEach(src => {
                    const audio = new Audio();
                    audio.src = src;
                    audio.addEventListener('canplaythrough', () => this.updateProgress(), { once: true });
                    audio.addEventListener('error', () => {
                        console.warn('⚠ 音频加载失败:', src);
                        this.updateProgress();
                    });
                    audio.load();
                });
            },
            
            updateProgress() {
                this.loaded++;
                const percent = Math.round((this.loaded / this.total) * 100);
                this.progressEl.style.width = percent + '%';
                this.percentEl.textContent = percent + '%';
                
                if (this.loaded >= this.total) {
                    setTimeout(() => this.complete(), 500);
                }
            },
            
            complete() {
                console.log('✓ 所有资源加载完成');
                this.loadingPage.style.display = 'none';
                this.welcomePage.style.display = 'flex';
                AudioManager.init();
            }
        };

        // ========== 游戏状态 ==========
        let gameState = {
            score: 0,
            timeLeft: CONFIG.GAME_DURATION,
            isPlaying: false,
            playerX: 50,
            playerVelocity: 0,
            moveLeft: false,
            moveRight: false,
            dropItems: [],
            timerInterval: null,
            dropInterval: null,
            animationFrame: null,
            currentDropInterval: CONFIG.DROP_INTERVAL_START
        };

        // ========== DOM 元素 ==========
        const welcomePage = document.getElementById('welcomePage');
        const gamePage = document.getElementById('gamePage');
        const resultModal = document.getElementById('resultModal');
        const startBtn = document.getElementById('startBtn');
        const restartBtn = document.getElementById('restartBtn');
        const player = document.getElementById('player');
        const scoreEl = document.getElementById('score');
        const timerEl = document.getElementById('timer');
        const finalScoreEl = document.getElementById('finalScore');

        // ========== 页面加载 ==========
        window.addEventListener('load', () => {
            console.log('✓ 页面加载完成，开始预加载资源...');
            LoadingManager.start();
        });

        // ========== 计算当前掉落间隔 ==========
        function calculateDropInterval() {
            const totalTime = CONFIG.GAME_DURATION;
            const elapsedTime = totalTime - gameState.timeLeft;
            const progress = elapsedTime / totalTime;
            const interval = CONFIG.DROP_INTERVAL_START - 
                (CONFIG.DROP_INTERVAL_START - CONFIG.DROP_INTERVAL_END) * progress;
            return Math.round(interval);
        }

        // ========== 更新掉落速度 ==========
        function updateDropSpeed() {
            const newInterval = calculateDropInterval();
            if (Math.abs(newInterval - gameState.currentDropInterval) > 50) {
                gameState.currentDropInterval = newInterval;
                clearInterval(gameState.dropInterval);
                gameState.dropInterval = setInterval(createDropItem, newInterval);
            }
        }

        // ========== 玩家移动 ==========
        function updatePlayerMovement() {
            if (!gameState.isPlaying) return;
            
            const gameWidth = gamePage.offsetWidth;
            const playerWidth = player.offsetWidth;
            const minX = (playerWidth / 2 / gameWidth) * 100;
            const maxX = 100 - minX;
            
            if (gameState.moveLeft && !gameState.moveRight) {
                gameState.playerVelocity -= CONFIG.PLAYER_ACCELERATION;
            } else if (gameState.moveRight && !gameState.moveLeft) {
                gameState.playerVelocity += CONFIG.PLAYER_ACCELERATION;
            } else {
                gameState.playerVelocity *= CONFIG.PLAYER_FRICTION;
            }
            
            gameState.playerVelocity = Math.max(
                -CONFIG.PLAYER_MAX_SPEED,
                Math.min(CONFIG.PLAYER_MAX_SPEED, gameState.playerVelocity)
            );
            
            if (Math.abs(gameState.playerVelocity) < 0.1) {
                gameState.playerVelocity = 0;
            }
            
            gameState.playerX += (gameState.playerVelocity / gameWidth) * 100;
            gameState.playerX = Math.max(minX, Math.min(maxX, gameState.playerX));
            
            player.style.left = gameState.playerX + '%';
            player.style.transform = `translateX(-50%) scaleX(${gameState.moveLeft ? -1 : 1})`;
        }

        function updatePlayerPosition() {
            player.style.left = gameState.playerX + '%';
        }

        // ========== 游戏开始 ==========
        function startGame() {
            AudioManager.playSound('btnSound');
            
            if (welcomePage.style.display !== 'none') {
                AudioManager.playBackgroundMusic();
            }
            
            welcomePage.style.display = 'none';
            gamePage.style.display = 'block';
            resultModal.style.display = 'none';

            gameState.score = 0;
            gameState.timeLeft = CONFIG.GAME_DURATION;
            gameState.isPlaying = true;
            gameState.playerX = 50;
            gameState.playerVelocity = 0;
            gameState.moveLeft = false;
            gameState.moveRight = false;
            gameState.dropItems = [];
            gameState.currentDropInterval = CONFIG.DROP_INTERVAL_START;

            document.querySelectorAll('.dropItem').forEach(el => el.remove());

            scoreEl.textContent = '0';
            timerEl.textContent = CONFIG.GAME_DURATION;
            updatePlayerPosition();

            gameState.timerInterval = setInterval(() => {
                gameState.timeLeft--;
                timerEl.textContent = gameState.timeLeft;
                updateDropSpeed();
                if (gameState.timeLeft <= 0) {
                    endGame('time');
                }
            }, 1000);

            gameState.dropInterval = setInterval(createDropItem, gameState.currentDropInterval);
            gameLoop();
        }

        // ========== 创建掉落物 ==========
        function createDropItem() {
            if (!gameState.isPlaying) return;

            const isBomb = Math.random() < CONFIG.BOMB_RATE;
            const item = document.createElement('div');
            item.className = 'dropItem';
            
            let treasureName, scoreValue;
            
            if (isBomb) {
                item.style.backgroundImage = `url('./image/bomb.png')`;
                treasureName = 'bomb';
                scoreValue = 0;
            } else {
                const treasure = CONFIG.TREASURES[Math.floor(Math.random() * CONFIG.TREASURES.length)];
                item.style.backgroundImage = `url('./image/${treasure.img}')`;
                treasureName = treasure.name;
                scoreValue = treasure.score;
            }

            item.style.left = Math.random() * (gamePage.offsetWidth - 50) + 'px';
            item.style.top = '-50px';
            item.dataset.type = isBomb ? 'bomb' : 'treasure';
            item.dataset.treasureName = treasureName;
            item.dataset.score = scoreValue;

            gamePage.appendChild(item);
            gameState.dropItems.push({
                element: item,
                x: parseFloat(item.style.left),
                y: -50,
                type: item.dataset.type,
                treasureName: treasureName,
                score: scoreValue
            });
        }

        // ========== 游戏主循环 ==========
        function gameLoop() {
            if (!gameState.isPlaying) return;

            updatePlayerMovement();
            const playerRect = player.getBoundingClientRect();
            const itemsToCheck = [...gameState.dropItems];
            
            itemsToCheck.forEach((item) => {
                if (!item.element || !item.element.parentNode) return;
                
                item.y += CONFIG.DROP_SPEED;
                item.element.style.top = item.y + 'px';
                const itemRect = item.element.getBoundingClientRect();
                
                const isColliding = 
                    itemRect.left < playerRect.right - 20 &&
                    itemRect.right > playerRect.left + 20 &&
                    itemRect.bottom > playerRect.top + 50 &&
                    itemRect.bottom < playerRect.bottom &&
                    itemRect.top < playerRect.bottom;

                if (isColliding) {
                    if (item.type === 'bomb') {
                        AudioManager.playSound('bombSound');
                        endGame('bomb');
                    } else {
                        gameState.score += item.score;
                        scoreEl.textContent = gameState.score;
                        AudioManager.playSound(AudioManager.getTreasureMusic(item.treasureName));
                        showScorePopup(item.x, item.y, item.score);
                        if (item.element.parentNode) item.element.remove();
                        const index = gameState.dropItems.indexOf(item);
                        if (index > -1) gameState.dropItems.splice(index, 1);
                    }
                }

                if (item.y > gamePage.offsetHeight && item.element.parentNode) {
                    item.element.remove();
                    const index = gameState.dropItems.indexOf(item);
                    if (index > -1) gameState.dropItems.splice(index, 1);
                }
            });

            gameState.animationFrame = requestAnimationFrame(gameLoop);
        }

        // ========== 显示得分提示 ==========
        function showScorePopup(x, y, score) {
            const popup = document.createElement('div');
            popup.textContent = `+${score}`;
            popup.style.cssText = `
                position: absolute;
                left: ${x}px;
                top: ${y}px;
                color: ${score >= 50 ? '#ff4d4f' : score >= 20 ? '#faad14' : '#52c41a'};
                font-size: 24px;
                font-weight: bold;
                text-shadow: 0 0 10px rgba(255,255,255,0.8);
                pointer-events: none;
                z-index: 150;
                animation: scorePopup 1s ease-out forwards;
            `;
            
            if (!document.getElementById('scorePopupStyle')) {
                const style = document.createElement('style');
                style.id = 'scorePopupStyle';
                style.textContent = `
                    @keyframes scorePopup {
                        0% { opacity: 1; transform: translateY(0) scale(1); }
                        100% { opacity: 0; transform: translateY(-50px) scale(1.5); }
                    }
                `;
                document.head.appendChild(style);
            }
            
            gamePage.appendChild(popup);
            setTimeout(() => { if (popup.parentNode) popup.remove(); }, 1000);
        }

        // ========== 游戏结束 ==========
        function endGame(reason) {
            gameState.isPlaying = false;
            clearInterval(gameState.timerInterval);
            clearInterval(gameState.dropInterval);
            cancelAnimationFrame(gameState.animationFrame);
            
            finalScoreEl.textContent = gameState.score;
            resultModal.style.display = 'flex';
        }

        // ========== 重新开始 ==========
        function restartGame() {
            AudioManager.playSound('btnSound');
            startGame();
        }

        // ========== 事件监听 ==========
        startBtn.addEventListener('click', startGame);
        restartBtn.addEventListener('click', restartGame);

        document.addEventListener('keydown', (e) => {
            if (!gameState.isPlaying) return;
            if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
                gameState.moveLeft = true;
                e.preventDefault();
            } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
                gameState.moveRight = true;
                e.preventDefault();
            }
        });

        document.addEventListener('keyup', (e) => {
            if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
                gameState.moveLeft = false;
            } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
                gameState.moveRight = false;
            }
        });

        gamePage.addEventListener('touchstart', (e) => {
            if (!gameState.isPlaying) return;
            const gameWidth = gamePage.offsetWidth;
            const touchPercent = (e.touches[0].clientX / gameWidth) * 100;
            gameState.playerX = Math.max(10, Math.min(90, touchPercent));
            updatePlayerPosition();
        }, { passive: true });

        gamePage.addEventListener('touchmove', (e) => {
            if (!gameState.isPlaying) return;
            e.preventDefault();
            const gameWidth = gamePage.offsetWidth;
            const touchPercent = (e.touches[0].clientX / gameWidth) * 100;
            gameState.playerX = Math.max(10, Math.min(90, touchPercent));
            updatePlayerPosition();
        }, { passive: false });

        document.body.addEventListener('touchmove', (e) => {
            e.preventDefault();
        }, { passive: false });
    </script>
</body>
</html>