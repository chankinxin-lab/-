# -<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3D 交互粒子系统 - 手势控制</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background-color: #050505;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }
        /* 隐藏 canvas 滚动条 */
        canvas {
            display: block;
        }
        /* 隐藏 MediaPipe 实际需要的隐藏 video 标签 */
        #webcam {
            transform: scaleX(-1);
            display: none;
        }
        /* 现代磨砂玻璃效果 */
        .glassmorphism {
            background: rgba(15, 23, 42, 0.65);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px rgba(255, 255, 255, 0.1) solid;
        }
    </style>
</head>
<body>

    <div id="canvas-container" class="w-full h-screen absolute inset-0 z-0"></div>

    <video id="webcam" autoplay playsinline></video>

    <div class="absolute top-6 left-6 right-6 z-10 flex justify-between items-center pointer-events-none">
        <div class="glassmorphism px-4 py-2 rounded-full text-white text-sm flex items-center space-x-3 pointer-events-auto">
            <div id="status-indicator" class="w-3 h-3 rounded-full bg-red-500 animate-pulse"></div>
            <span id="status-text" class="font-medium tracking-wide">正在初始化摄像头与AI模型...</span>
        </div>
        
        <button id="fullscreen-btn" class="glassmorphism p-3 rounded-full text-white hover:bg-white/20 transition-all duration-300 pointer-events-auto focus:outline-none">
            <i class="fas fa-expand text-lg"></i>
        </button>
    </div>

    <div class="absolute top-24 right-6 z-10 w-80 glassmorphism rounded-2xl p-6 text-white transition-all duration-500 shadow-2xl max-height-[calc(100vh-8rem)] overflow-y-auto">
        <h2 class="text-xl font-bold mb-4 tracking-wider bg-gradient-to-r from-blue-400 to-purple-400 bg-clip-text text-transparent flex items-center">
            <i class="fas fa-sliders-h mr-2 text-sm text-blue-400"></i> 控制面板
        </h2>
        
        <hr class="border-white/10 mb-5">

        <div class="mb-6">
            <label class="block text-xs font-semibold text-gray-400 uppercase tracking-wider mb-2">选择粒子形状</label>
            <div class="grid grid-cols-2 gap-2" id="shape-selector">
                <button data-shape="heart" class="shape-btn px-3 py-2 bg-white/10 hover:bg-blue-600/30 rounded-xl text-sm font-medium border border-white/5 hover:border-blue-500/50 transition-all duration-200 flex items-center justify-center space-x-2">
                    <i class="fas fa-heart text-red-400 text-xs"></i> <span>爱心</span>
                </button>
                <button data-shape="sphere" class="shape-btn px-3 py-2 bg-blue-600/50 text-white rounded-xl text-sm font-medium border border-blue-500 transition-all duration-200 flex items-center justify-center space-x-2">
                    <i class="fas fa-circle text-blue-400 text-xs"></i> <span>圆球</span>
                </button>
                <button data-shape="flower" class="shape-btn px-3 py-2 bg-white/10 hover:bg-blue-600/30 rounded-xl text-sm font-medium border border-white/5 hover:border-blue-500/50 transition-all duration-200 flex items-center justify-center space-x-2">
                    <i class="fas fa-spa text-green-400 text-xs"></i> <span>花朵</span>
                </button>
                <button data-shape="saturn" class="shape-btn px-3 py-2 bg-white/10 hover:bg-blue-600/30 rounded-xl text-sm font-medium border border-white/5 hover:border-blue-500/50 transition-all duration-200 flex items-center justify-center space-x-2">
                    <i class="fas fa-ring text-yellow-400 text-xs"></i> <span>土星</span>
                </button>
                <button data-shape="buddha" class="shape-btn px-3 py-2 bg-white/10 hover:bg-blue-600/30 rounded-xl text-sm font-medium border border-white/5 hover:border-blue-500/50 transition-all duration-200 flex items-center justify-center space-x-2">
                    <i class="fas fa-om text-purple-400 text-xs"></i> <span>佛像</span>
                </button>
                <button data-shape="firework" class="shape-btn px-3 py-2 bg-white/10 hover:bg-blue-600/30 rounded-xl text-sm font-medium border border-white/5 hover:border-blue-500/50 transition-all duration-200 flex items-center justify-center space-x-2">
                    <i class="fas fa-fireworks text-orange-400 text-xs"></i> <span>烟花</span>
                </button>
            </div>
        </div>

        <div class="mb-6">
            <label class="block text-xs font-semibold text-gray-400 uppercase tracking-wider mb-2">粒子基础色彩</label>
            <div class="flex items-center space-x-3 bg-white/5 p-3 rounded-xl border border-white/5">
                <input type="color" id="particle-color" value="#00d2ff" class="w-10 h-10 bg-transparent border-0 cursor-pointer rounded-md">
                <div class="flex-1">
                    <span id="color-hex" class="text-sm font-mono text-gray-300">#00d2ff</span>
                </div>
            </div>
        </div>

        <div>
            <label class="block text-xs font-semibold text-gray-400 uppercase tracking-wider mb-2">实时手势反馈</label>
            <div class="bg-white/5 p-4 rounded-xl border border-white/5 space-y-3">
                <div class="flex justify-between items-center text-sm">
                    <span class="text-gray-400">当前手势状态:</span>
                    <span id="gesture-state" class="font-bold text-green-400">未检测到手掌</span>
                </div>
                <div class="flex justify-between items-center text-sm">
                    <span class="text-gray-400">动画过渡进度:</span>
                    <span id="transition-progress" class="font-mono text-blue-400">0%</span>
                </div>
                <div class="text-[11px] text-gray-400 mt-2 bg-black/20 p-2 rounded leading-relaxed">
                    <i class="fas fa-info-circle mr-1 text-blue-400"></i> 
                    <strong>操作说明:</strong> 伸出单手面对摄像头。<strong>五指张开</strong>或离开视野，粒子聚拢为选定模型；<strong>握紧拳头</strong>，粒子会在2秒内轰然爆开发散。
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

    <script>
        // --- 1. 全局配置与状态初始化 ---
        const PARTICLE_COUNT = 35000; // 兼顾华丽视觉与实时性能的粒子数量
        let currentShape = 'sphere';
        let particleColor = new THREE.Color('#00d2ff');
        
        // 核心交互动画状态
        let targetMorphProgress = 0; // 0 = 聚拢模型状态, 1 = 彻底散开状态
        let currentMorphProgress = 0; // 缓动插值
        const morphSpeed = 0.025;     // 大约2秒左右完成过渡 (在每秒60帧的 requestAnimationFrame 里约需40帧)

        // 三维场景变量
        let scene, camera, renderer, controls;
        let particleGeometry, particleMaterial, particleSystem;
        
        // 用于存储粒子不同状态的位置数组
        let positionsTarget = new Float32Array(PARTICLE_COUNT * 3);  // 目标的几何形状位置
        let positionsExploded = new Float32Array(PARTICLE_COUNT * 3); // 爆炸散开的位置
        let positionsCurrent = new Float32Array(PARTICLE_COUNT * 3);  // 实时渲染的位置
        let particleVelocities = new Float32Array(PARTICLE_COUNT * 3); // 粒子爆炸扰动速度

        // 各种形状的数据缓存
        const shapePositionsCache = {};

        // --- 2. 3D 场景与粒子系统建立 ---
        function initThree() {
            const container = document.getElementById('canvas-container');
            
            // 场景
            scene = new THREE.Scene();
            scene.fog = new THREE.FogExp2(0x050505, 0.015);

            // 相机
            camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.z = 150;

            // 渲染器
            renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.setClearColor(scene.fog.color);
            container.appendChild(renderer.domElement);

            // 鼠标控制器
            controls = new THREE.OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.05;
            controls.rotateSpeed = 0.6;
            controls.autoRotate = true; // 让粒子模型轻微自转提升炫酷度
            controls.autoRotateSpeed = 0.5;

            // 生成形状的基础坐标点
            generateAllShapes();

            // 构建粒子材质与网格
            particleGeometry = new THREE.BufferGeometry();
            
            // 复制初始圆球形状到当前实时渲染数组
            for (let i = 0; i < PARTICLE_COUNT * 3; i++) {
                positionsCurrent[i] = shapePositionsCache['sphere'][i];
                positionsTarget[i] = shapePositionsCache['sphere'][i];
            }
            
            particleGeometry.setAttribute('position', new THREE.BufferAttribute(positionsCurrent, 3));

            // 创建华丽的发光粒子纹理 (使用 Canvas 动态绘制一个柔和的高斯模糊圆点)
            const pTexture = createParticleTexture();

            particleMaterial = new THREE.PointsMaterial({
                color: particleColor,
                size: 1.2,
                transparent: true,
                blending: THREE.AdditiveBlending, // 叠加融合让重叠处更亮更炫酷
                depthWrite: false,
                map: pTexture,
                sizeAttenuation: true
            });

            particleSystem = new THREE.Points(particleGeometry, particleMaterial);
            scene.add(particleSystem);

            // 监听窗口缩放
            window.addEventListener('resize', onWindowResize);
        }

        // 创建自定义的粒子发光纹理
        function createParticleTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 32;
            canvas.height = 32;
            const ctx = canvas.getContext('2d');
            const gradient = ctx.createRadialGradient(16, 16, 0, 16, 16, 16);
            gradient.addColorStop(0, 'rgba(255,255,255,1)');
            gradient.addColorStop(0.2, 'rgba(255,255,255,0.8)');
            gradient.addColorStop(0.6, 'rgba(255,255,255,0.1)');
            gradient.addColorStop(1, 'rgba(255,255,255,0)');
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, 32, 32);
            return new THREE.CanvasTexture(canvas);
        }

        // --- 3. 各种核心 3D 模型算法生成 ---
        function generateAllShapes() {
            shapePositionsCache['sphere'] = generateSphere(PARTICLE_COUNT, 45);
            shapePositionsCache['heart'] = generateHeart(PARTICLE_COUNT, 3.2);
            shapePositionsCache['flower'] = generateFlower(PARTICLE_COUNT, 40);
            shapePositionsCache['saturn'] = generateSaturn(PARTICLE_COUNT, 35);
            shapePositionsCache['buddha'] = generateBuddha(PARTICLE_COUNT, 40);
            shapePositionsCache['firework'] = generateFirework(PARTICLE_COUNT, 50);

            // 生成发散碎裂后的四周悬浮坐标（包含飞出屏幕的纵深效果）
            generateExplodedPositions();
        }

        // 1. 圆球形状
        function generateSphere(count, radius) {
            const arr = new Float32Array(count * 3);
            for (let i = 0; i < count; i++) {
                const u = Math.random();
                const v = Math.random();
                const theta = u * 2.0 * Math.PI;
                const phi = Math.acos(2.0 * v - 1.0);
                
                arr[i * 3] = radius * Math.sin(phi) * Math.cos(theta);
                arr[i * 3 + 1] = radius * Math.sin(phi) * Math.sin(theta);
                arr[i * 3 + 2] = radius * Math.cos(phi);
            }
            return arr;
        }

        // 2. 3D 爱心
        function generateHeart(count, scale) {
            const arr = new Float32Array(count * 3);
            for (let i = 0; i < count; i++) {
                const t = Math.PI * (2 * Math.random() - 1);
                const p = Math.PI * (Math.random() - 0.5);
                
                // 经典三维心形参数方程改写
                const x = 16 * Math.pow(Math.sin(t), 3);
                const y = 13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t);
                const z = p * 10; // 给厚度
                
                // 加随机扰动填满内部
                const r = Math.random();
                arr[i * 3] = x * scale * r;
                arr[i * 3 + 1] = (y * scale - 10) * r; // 往下移一点对齐中心
                arr[i * 3 + 2] = z * scale * (Math.random() - 0.5);
            }
            return arr;
        }

        // 3. 数学曲线花朵
        function generateFlower(count, radius) {
            const arr = new Float32Array(count * 3);
            for (let i = 0; i < count; i++) {
                const theta = Math.random() * Math.PI * 2;
                const phi = (Math.random() - 0.5) * Math.PI * 0.3;
                const petals = 5; // 五瓣花
                const r = radius * (0.6 + 0.4 * Math.sin(theta * petals)) * (1 - Math.abs(phi));
                
                arr[i * 3] = r * Math.cos(theta) * Math.cos(phi);
                arr[i * 3 + 1] = r * Math.sin(theta) * Math.cos(phi);
                arr[i * 3 + 2] = radius * Math.sin(phi) * 0.5 + (Math.random() - 0.5) * 5;
            }
            return arr;
        }

        // 4. 土星（带星环）
        function generateSaturn(count, radius) {
            const arr = new Float32Array(count * 3);
            const sphereCount = Math.floor(count * 0.4); // 40% 构成主体球
            
            for (let i = 0; i < count; i++) {
                if (i < sphereCount) {
                    // 土星本体
                    const u = Math.random(); const v = Math.random();
                    const theta = u * 2.0 * Math.PI; const phi = Math.acos(2.0 * v - 1.0);
                    arr[i * 3] = radius * 0.6 * Math.sin(phi) * Math.cos(theta);
                    arr[i * 3 + 1] = radius * 0.55 * Math.sin(phi) * Math.sin(theta); // 略微扁平
                    arr[i * 3 + 2] = radius * 0.6 * Math.cos(phi);
                } else {
                    // 土星环
                    const ringRadius = radius * (0.85 + Math.random() * 0.7);
                    const theta = Math.random() * Math.PI * 2;
                    // 倾斜平面处理
                    const rx = ringRadius * Math.cos(theta);
                    const ry = (Math.random() - 0.5) * 1.5; // 环的厚度
                    const rz = ringRadius * Math.sin(theta);
                    
                    // 绕X轴微调星环倾角
                    const angle = 0.35; 
                    arr[i * 3] = rx;
                    arr[i * 3 + 1] = ry * Math.cos(angle) - rz * Math.sin(angle);
                    arr[i * 3 + 2] = ry * Math.sin(angle) + rz * Math.cos(angle);
                }
            }
            return arr;
        }

        // 5. 抽象佛像坐姿轮廓
        function generateBuddha(count, size) {
            const arr = new Float32Array(count * 3);
            for (let i = 0; i < count; i++) {
                const rand = Math.random();
                let x = 0, y = 0, z = 0;
                
                if (rand < 0.4) { 
                    // 底部莲花座 (大椭圆盘)
                    const theta = Math.random() * Math.PI * 2;
                    const r = size * 0.8 * Math.random();
                    x = r * Math.cos(theta);
                    y = -size * 0.5 + (Math.random() - 0.5) * size * 0.15;
                    z = r * Math.sin(theta);
                } else if (rand < 0.8) { 
                    // 身体身躯 (三角形金字塔体态)
                    const h = Math.random(); // 0 到 1
                    const widthAtH = size * 0.7 * (1 - h * 0.6);
                    const theta = Math.random() * Math.PI * 2;
                    const r = widthAtH * Math.random();
                    x = r * Math.cos(theta);
                    y = -size * 0.4 + h * size * 0.6;
                    z = r * Math.sin(theta) * 0.8;
                } else { 
                    // 头部与背光
                    const u = Math.random(); const v = Math.random();
                    const theta = u * 2.0 * Math.PI; const phi = Math.acos(2.0 * v - 1.0);
                    x = size * 0.18 * Math.sin(phi) * Math.cos(theta);
                    y = size * 0.35 + size * 0.18 * Math.sin(phi) * Math.sin(theta);
                    z = size * 0.18 * Math.cos(phi);
                    
                    // 50%概率作为圆环佛光背影
                    if(Math.random() > 0.5) {
                        const ringR = size * 0.35 * Math.random();
                        const ringT = Math.random() * Math.PI * 2;
                        x = ringR * Math.cos(ringT);
                        y = size * 0.3 + ringR * Math.sin(ringT);
                        z = -size * 0.1 + (Math.random() - 0.5) * 2;
                    }
                }
                arr[i * 3] = x; arr[i * 3 + 1] = y; arr[i * 3 + 2] = z;
            }
            return arr;
        }

        // 6. 瞬间定格的放射烟花
        function generateFirework(count, size) {
            const arr = new Float32Array(count * 3);
            const numStrands = 45; // 烟花线条数
            const particlesPerStrand = Math.floor(count / numStrands);
            
            for (let i = 0; i < count; i++) {
                const strandIdx = Math.floor(i / particlesPerStrand);
                // 给每一缕烟花丝线固定一个随机球射出方向
                const u = (strandIdx + 0.5) / numStrands;
                const theta = u * 2.0 * Math.PI * 1.618; // 斐波那契螺旋分布
                const phi = Math.acos(2.0 * (strandIdx / numStrands) - 1.0);
                
                const dirX = Math.sin(phi) * Math.cos(theta);
                const dirY = Math.sin(phi) * Math.sin(theta);
                const dirZ = Math.cos(phi);
                
                // 线条内部粒子的不均匀分布（两头密或加重尾迹）
                const progress = (i % particlesPerStrand) / particlesPerStrand;
                const r = size * (0.2 + 0.8 * Math.pow(progress, 1.5)); 
                
                // 增加重力下坠抛物线和少许扩散扰动
                arr[i * 3] = dirX * r + (Math.random() - 0.5) * 2;
                arr[i * 3 + 1] = dirY * r - (Math.pow(r/size, 2) * 6) + (Math.random() - 0.5) * 2;
                arr[i * 3 + 2] = dirZ * r + (Math.random() - 0.5) * 2;
            }
            return arr;
        }

        // 核心破碎逻辑：构建向四周爆开并飞出视窗的粒子目标位置
        function generateExplodedPositions() {
            for (let i = 0; i < PARTICLE_COUNT; i++) {
                // 1. 生成每个粒子向外冲击的随机矢量
                const theta = Math.random() * Math.PI * 2;
                const phi = Math.acos(Math.random() * 2 - 1);
                
                const dx = Math.sin(phi) * Math.cos(theta);
                const dy = Math.sin(phi) * Math.sin(theta);
                const dz = Math.cos(phi);
                
                // 爆开发散的距离：使其悬浮在屏幕四周边缘（超出常规模型可视区 z轴范围加大造成飞出屏幕感）
                const distance = 140 + Math.random() * 160; 
                
                positionsExploded[i * 3] = dx * distance;
                positionsExploded[i * 3 + 1] = dy * distance;
                // 部分粒子分配极大或极小的Z轴实现直冲玩家屏幕扑面而来的临场感
                positionsExploded[i * 3 + 2] = dz * distance * (Math.random() > 0.7 ? 1.8 : 0.8);
                
                // 顺便保存一个微小的实时噪点波动速度，让悬浮四周时不会绝对静止
                particleVelocities[i * 3] = (Math.random() - 0.5) * 0.15;
                particleVelocities[i * 3 + 1] = (Math.random() - 0.5) * 0.15;
                particleVelocities[i * 3 + 2] = (Math.random() - 0.5) * 0.15;
            }
        }

        // 切换模型目标点
        function switchShape(shapeName) {
            if (!shapePositionsCache[shapeName]) return;
            currentShape = shapeName;
            const targetArr = shapePositionsCache[shapeName];
            for (let i = 0; i < PARTICLE_COUNT * 3; i++) {
                positionsTarget[i] = targetArr[i];
            }
        }

        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        // --- 4. 核心渲染与缓动过渡动画循环 ---
        function animate() {
            requestAnimationFrame(animate);
            
            // 逼近目标过渡状态值 (0到1之间的平滑插值实现约2秒的华丽演变)
            if (Math.abs(currentMorphProgress - targetMorphProgress) > 0.001) {
                currentMorphProgress += (targetMorphProgress - currentMorphProgress) * morphSpeed;
                document.getElementById('transition-progress').innerText = `${Math.round(currentMorphProgress * 100)}%`;
            } else {
                currentMorphProgress = targetMorphProgress;
                document.getElementById('transition-progress').innerText = `${Math.round(currentMorphProgress * 100)}%`;
            }

            const positions = particleGeometry.attributes.position.array;
            
            // 实时更新每一个粒子的坐标
            for (let i = 0; i < PARTICLE_COUNT; i++) {
                const i3 = i * 3;
                
                // 模型聚拢点
                const tx = positionsTarget[i3];
                const ty = positionsTarget[i3 + 1];
                const tz = positionsTarget[i3 + 2];
                
                // 爆炸分散点
                const ex = positionsExploded[i3];
                const ey = positionsExploded[i3 + 1];
                const ez = positionsExploded[i3 + 2];
                
                // 线性插值混合
                let finalX = tx + (ex - tx) * currentMorphProgress;
                let finalY = ty + (ey - ty) * currentMorphProgress;
                let finalZ = tz + (ez - tz) * currentMorphProgress;
                
                // 如果处于完全散开状态，加上微弱的太空中无规则漂浮动画
                if (currentMorphProgress > 0.1) {
                    finalX += Math.sin(Date.now() * 0.001 + i) * particleVelocities[i3] * currentMorphProgress * 10;
                    finalY += Math.cos(Date.now() * 0.001 + i) * particleVelocities[i3 + 1] * currentMorphProgress * 10;
                }

                positions[i3] = finalX;
                positions[i3 + 1] = finalY;
                positions[i3 + 2] = finalZ;
            }
            
            // 通知 Three.js 更新顶点缓存
            particleGeometry.attributes.position.needsUpdate = true;
            
            // 更新控制器
            controls.update();
            renderer.render(scene, camera);
        }

        // --- 5. MediaPipe AI 摄像头手势实时检测控制 ---
        function initWebcamAndAI() {
            const videoElement = document.getElementById('webcam');
            const statusIndicator = document.getElementById('status-indicator');
            const statusText = document.getElementById('status-text');
            const gestureStateText = document.getElementById('gesture-state');

            // 初始化 MediaPipe Hands
            const hands = new Hands({
                locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
            });

            hands.setOptions({
                maxNumHands: 1,            // 只检测一只手，节约性能
                modelComplexity: 1,        // 1 属于平衡档，高帧率响应
                minDetectionConfidence: 0.6,
                minTrackingConfidence: 0.6
            });

            hands.onResults(onHandResults);

            // 唤醒摄像头
            navigator.mediaDevices.getUserMedia({ 
                video: { width: 640, height: 480, frameRate: { ideal: 30 } } 
            })
            .then(function(stream) {
                videoElement.srcObject = stream;
                
                // 使用 MediaPipe 提供的高级 Camera 工具循环抓取帧，确保无缝检测
                const cameraUtils = new Camera(videoElement, {
                    onFrame: async () => {
                        await hands.send({ image: videoElement });
                    },
                    width: 640,
                    height: 480
                });
                
                cameraUtils.start();
                
                // 更新 UI 提示状态成功
                statusIndicator.className = "w-3 h-3 rounded-full bg-green-500 animate-pulse";
                statusText.innerText = "视觉追踪系统已就绪";
            })
            .catch(function(err) {
                console.error("Camera access blocked: ", err);
                statusIndicator.className = "w-3 h-3 rounded-full bg-amber-500";
                statusText.innerText = "未获得摄像头权限或硬件被占用 (降级为Demo模式)";
                gestureStateText.innerText = "模拟无手掌状态(聚拢)";
                gestureStateText.className = "font-bold text-yellow-500";
            });
        }

        // 核心手势逻辑识别回调
        function onHandResults(results) {
            const gestureStateText = document.getElementById('gesture-state');
            
            // 状态 1：没检测到手，粒子聚拢回到所选 3D 模型
            if (!results.multiHandLandmarks || results.multiHandLandmarks.length === 0) {
                targetMorphProgress = 0; // 聚拢
                gestureStateText.innerText = "无手掌（已聚拢）";
                gestureStateText.className = "font-bold text-gray-400";
                return;
            }

            const landmarks = results.multiHandLandmarks[0];

            // 判断握拳（Fist）还是张开（Open Hand）算法
            // 原理：计算手指尖端(Tip)到手掌核心基底(MCP)在Y轴方向的相对距离。如果多根手指都弯曲，证明处于握拳。
            const fingerTipsIdx = [8, 12, 16, 20];  // 食指、中指、无名指、小指尖
            const fingerMcpsIdx = [5, 9, 13, 17];   // 手指对应的指根关节
            
            let foldedFingersCount = 0;
            const wristY = landmarks[0].y; // 手腕Y基准

            for(let i=0; i<4; i++) {
                const tipY = landmarks[fingerTipsIdx[i]].y;
                const mcpY = landmarks[fingerMcpsIdx[i]].y;
                
                // 在 MediaPipe 屏幕坐标系中，顶部 Y 是 0，底部 Y 是 1
                // 如果指尖的 Y 值大于指根的 Y 值，说明指尖垂到了指根下方（手指处于严重弯曲蜷缩状态）
                if (tipY > mcpY) {
                    foldedFingersCount++;
                }
            }

            // 大拇指单独测下横向距离
            const thumbTipX = landmarks[4].x;
            const thumbMcpX = landmarks[2].x;
            if(Math.abs(thumbTipX - thumbMcpX) < 0.06) {
                foldedFingersCount++;
            }

            // 判断决策
            if (foldedFingersCount >= 3) {
                // 状态 2：握拳 -> 轰然发散碎裂
                targetMorphProgress = 1; 
                gestureStateText.innerText = "检测到：握拳 (发散破碎中 💥)";
                gestureStateText.className = "font-bold text-red-400";
            } else {
                // 状态 3：张开手掌 -> 优雅凝聚重组模型
                targetMorphProgress = 0; 
                gestureStateText.innerText = "检测到：张开手掌 (重组聚拢中 ✨)";
                gestureStateText.className = "font-bold text-green-400";
            }
        }

        // --- 6. UI 面板交互联动事件监听 ---
        function initUIEvents() {
            // 形状选择器点击切换
            const shapeButtons = document.querySelectorAll('.shape-btn');
            shapeButtons.forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const targetBtn = e.currentTarget;
                    const shape = targetBtn.getAttribute('data-shape');
                    
                    // 改样式
                    shapeButtons.forEach(b => {
                        b.className = "shape-btn px-3 py-2 bg-white/10 hover:bg-blue-600/30 rounded-xl text-sm font-medium border border-white/5 hover:border-blue-500/50 transition-all duration-200 flex items-center justify-center space-x-2";
                    });
                    targetBtn.className = "shape-btn px-3 py-2 bg-blue-600/50 text-white rounded-xl text-sm font-medium border border-blue-500 transition-all duration-200 flex items-center justify-center space-x-2";
                    
                    // 执行切换
                    switchShape(shape);
                });
            });

            // 颜色选择器
            const colorPicker = document.getElementById('particle-color');
            const colorHexText = document.getElementById('color-hex');
            colorPicker.addEventListener('input', (e) => {
                const hex = e.target.value;
                colorHexText.innerText = hex;
                particleColor.set(hex);
                particleMaterial.color = particleColor;
            });

            // 全屏控制
            const fullscreenBtn = document.getElementById('fullscreen-btn');
            fullscreenBtn.addEventListener('click', () => {
                if (!document.fullscreenElement) {
                    document.documentElement.requestFullscreen().then(() => {
                        fullscreenBtn.innerHTML = '<i class="fas fa-compress text-lg"></i>';
                    });
                } else {
                    document.exitFullscreen().then(() => {
                        fullscreenBtn.innerHTML = '<i class="fas fa-expand text-lg"></i>';
                    });
                }
            });
        }

        // --- 7. 程序总入口 ---
        window.addEventListener('DOMContentLoaded', () => {
            initThree();
            initUIEvents();
            initWebcamAndAI();
            animate();
        });
    </script>
</body>
</html>
