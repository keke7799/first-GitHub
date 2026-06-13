# first-GitHub
手势控制粒子模型，爱心，土星
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3D立体手势与鼠标交互粒子系统</title>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/lil-gui@0.18"></script>

    <style>
        body {
            margin: 0;
            overflow: hidden;
            background-color: #000;
            font-family: sans-serif;
            user-select: none;
        }
        #webcam-container {
            position: absolute;
            bottom: 20px;
            left: 20px;
            width: 160px;
            height: 120px;
            border-radius: 8px;
            overflow: hidden;
            border: 2px solid rgba(255,255,255,0.2);
            transform: scaleX(-1);
            z-index: 10;
            pointer-events: none; /* 防止挡住鼠标事件 */
        }
        video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        #fullscreen-btn {
            position: absolute;
            top: 20px;
            left: 20px;
            padding: 10px 18px;
            background: rgba(255, 255, 255, 0.15);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: 20px;
            cursor: pointer;
            backdrop-filter: blur(5px);
            transition: background 0.3s;
            z-index: 10;
        }
        #fullscreen-btn:hover {
            background: rgba(255, 255, 255, 0.3);
        }
        #loading {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: white;
            font-size: 18px;
            pointer-events: none;
            transition: opacity 0.5s;
            z-index: 20;
        }
        #info {
            position: absolute;
            top: 20px;
            right: 20px;
            color: rgba(255,255,255,0.6);
            font-size: 12px;
            text-align: right;
            z-index: 10;
            pointer-events: none;
        }
    </style>
</head>
<body>

    <div id="loading">正在加载环境，请稍候...</div>
    <button id="fullscreen-btn">全屏模式</button>
    <div id="info">交互提示：<br>✋ 手势：👌 捏合缩放 | ✋ 移动旋转<br>🖱️ 鼠标：左键拖拽旋转 | 滚轮缩放</div>
    
    <div id="webcam-container">
        <video id="webcam" autoplay playsinline></video>
    </div>

    <script>
        // --- 1. 全局配置与状态 ---
        const config = {
            shape: '爱心',         // 默认改回爱心，方便展示汉字功能
            heartText: '心心相印',  // 新增：心形下方默认汉字
            color: '#ff4b72',       
            ringColor: '#bfa37a',   
            particleCount: 12000,   
            size: 0.12,
            depth: 3.0,        
            spread: 0.4,            
            glow: true
        };

        let scene, camera, renderer, mainGroup, particleGeometry, particleMaterial, particleSystem, textMesh;
        let currentTargetScale = 1;
        let currentTargetRotation = { x: 0.2, y: 0.3 }; 
        let isMouseDown = false;
        let previousMousePosition = { x: 0, y: 0 };

        // --- 2. Three.js 场景初始化 ---
        function initThree() {
            scene = new THREE.Scene();
            scene.fog = new THREE.FogExp2(0x000000, 0.012); 
            
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.z = 40;

            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            document.body.appendChild(renderer.domElement);

            // 创建主编组，整合粒子和文字，方便整体手势/鼠标控制
            mainGroup = new THREE.Group();
            scene.add(mainGroup);

            createParticles();

            function animate() {
                requestAnimationFrame(animate);

                if (mainGroup) {
                    // 平滑过渡（手势和鼠标共用这套目标缓动逻辑）
                    mainGroup.scale.lerp(new THREE.Vector3(currentTargetScale, currentTargetScale, currentTargetScale), 0.08);
                    mainGroup.rotation.x = THREE.MathUtils.lerp(mainGroup.rotation.x, currentTargetRotation.x, 0.08);
                    mainGroup.rotation.y = THREE.MathUtils.lerp(mainGroup.rotation.y, currentTargetRotation.y, 0.08);
                    
                    // 慢速自转
                    mainGroup.rotation.y += 0.0012; 
                }

                renderer.render(scene, camera);
            }
            animate();
        }

        // --- 3. 3D 几何生成器 (已剔除花朵) ---
        function generateParticles(count, depth, spread) {
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);
            
            for (let i = 0; i < count; i++) {
                let x, y, z;
                let r_c, g_c, b_c;
                let isSaturnCustom = false;
                
                if (config.shape === '爱心') {
                    let x0, y0, z0;
                    let isInside = false;
                    while (!isInside) {
                        x0 = (Math.random() - 0.5) * 3.0; 
                        y0 = (Math.random() - 0.5) * 3.0; 
                        z0 = (Math.random() - 0.5) * 3.0; 
                        const xx = x0 * x0, yy = y0 * y0, zz = z0 * z0, y3 = y0 * yy;
                        const a = xx + 2.25 * zz + yy - 1;
                        const val = a * a * a - xx * y3 - 0.1125 * zz * y3;
                        if (val <= 0) {
                            if (val < -0.05 && Math.random() > 0.15) continue;
                            isInside = true;
                        }
                    }
                    const scale = 14; 
                    x = x0 * scale + (Math.random() - 0.5) * spread;
                    y = y0 * scale + (Math.random() - 0.5) * spread;
                    z = z0 * scale * (depth / 3.0) + (Math.random() - 0.5) * spread;
                    
                } else if (config.shape === '土星') {
                    isSaturnCustom = true;
                    if (i < count * 0.35) {
                        const phi = Math.acos(2 * Math.random() - 1);
                        const theta = Math.random() * Math.PI * 2;
                        const r = 6.0 * Math.cbrt(Math.random());
                        x = r * Math.sin(phi) * Math.cos(theta);
                        y = r * Math.sin(phi) * Math.sin(theta) * 0.82; 
                        z = r * Math.cos(phi);
                        
                        const baseColor = new THREE.Color(config.color);
                        r_c = baseColor.r; g_c = baseColor.g; b_c = baseColor.b;
                    } else {
                        const theta = Math.random() * Math.PI * 2;
                        let r = Math.random() < 0.55 ? 
                            THREE.MathUtils.mapLinear(Math.random(), 0, 1, 8.5, 12.0) : 
                            THREE.MathUtils.mapLinear(Math.random(), 0, 1, 13.5, 19.5);
                        
                        if (Math.random() < 0.2) r += Math.sin(theta * 12) * 0.4; 
                        let thickness = (Math.random() - 0.5) * 0.12;
                        
                        if (Math.random() < spread * 0.3) {
                            r += (Math.random() - 0.5) * (4.0 * spread);       
                            thickness += (Math.random() - 0.5) * (3.0 * spread); 
                        }
                        
                        x = r * Math.cos(theta); y = thickness; z = r * Math.sin(theta);
                        
                        const ringBase = new THREE.Color(config.ringColor);
                        const brightnessNoise = 0.7 + Math.random() * 0.4;
                        r_c = Math.min(ringBase.r * brightnessNoise, 1.0);
                        g_c = Math.min(ringBase.g * brightnessNoise, 1.0);
                        b_c = Math.min(ringBase.b * brightnessNoise, 1.0);
                    }
                    
                } else if (config.shape === '烟花') {
                    const theta = Math.random() * Math.PI * 2;
                    const phi = Math.acos((Math.random() * 2) - 1);
                    const distance = 8 + Math.random() * 12;
                    const burst = Math.random() < 0.5 ? 1 : 0.6;
                    x = distance * Math.sin(phi) * Math.cos(theta) * burst;
                    y = distance * Math.sin(phi) * Math.sin(theta) * burst;
                    z = distance * Math.cos(phi) * burst;
                }

                positions[i * 3] = x;
                positions[i * 3 + 1] = y;
                positions[i * 3 + 2] = z;
                
                if (!isSaturnCustom) {
                    const dist = Math.sqrt(x*x + y*y + z*z);
                    const intensity = 1 - Math.min(dist / 20, 0.6);
                    const baseColor = new THREE.Color(config.color);
                    colors[i * 3] = baseColor.r * intensity + 0.2;
                    colors[i * 3 + 1] = baseColor.g * intensity + 0.2;
                    colors[i * 3 + 2] = baseColor.b * intensity + 0.2;
                } else {
                    colors[i * 3] = r_c; colors[i * 3 + 1] = g_c; colors[i * 3 + 2] = b_c;
                }
            }

            return { positions, colors };
        }

        // --- 4. 动态 3D 汉字标签生成 ---
        function updateHeartText() {
            if (textMesh) {
                mainGroup.remove(textMesh);
                textMesh.geometry.dispose();
                textMesh.material.map.dispose();
                textMesh.material.dispose();
                textMesh = null;
            }

            // 只有当形状是爱心，且输入框有字时才渲染
            if (config.shape !== '爱心' || !config.heartText.trim()) return;

            // 使用超大 Canvas 保证高分屏下字体极度清晰不模糊
            const canvas = document.createElement('canvas');
            canvas.width = 1024;
            canvas.height = 256;
            const ctx = canvas.getContext('2d');
            
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.font = 'bold 84px "Microsoft YaHei", "SimHei", "Heiti SC", sans-serif';
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            
            // 霓虹流光粒子感特效
            ctx.shadowColor = config.color;
            ctx.shadowBlur = 20;
            ctx.fillStyle = '#ffffff'; 
            
            ctx.fillText(config.heartText, canvas.width / 2, canvas.height / 2);

            const texture = new THREE.CanvasTexture(canvas);
            const geometry = new THREE.PlaneGeometry(24, 6); // 比例 4:1
            const material = new THREE.MeshBasicMaterial({
                map: texture,
                transparent: true,
                side: THREE.DoubleSide,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            textMesh = new THREE.Mesh(geometry, material);
            textMesh.position.y = -19; // 精确置于 3D 爱心尖端下方
            mainGroup.add(textMesh);
        }

        function createParticles() {
            if (particleSystem) {
                mainGroup.remove(particleSystem);
                particleGeometry.dispose();
                particleMaterial.dispose();
            }

            particleGeometry = new THREE.BufferGeometry();
            const data = generateParticles(config.particleCount, config.depth, config.spread);
            
            particleGeometry.setAttribute('position', new THREE.BufferAttribute(data.positions, 3));
            particleGeometry.setAttribute('color', new THREE.BufferAttribute(data.colors, 3));

            particleMaterial = new THREE.PointsMaterial({
                size: config.size,
                transparent: true,
                opacity: 0.95,
                blending: THREE.AdditiveBlending,
                depthWrite: false,
                vertexColors: true,
                sizeAttenuation: true
            });

            particleSystem = new THREE.Points(particleGeometry, particleMaterial);
            mainGroup.add(particleSystem);

            // 同步更新汉字状态
            updateHeartText();
        }

        // --- 5. UI 控制面板 ---
        function initGUI() {
            const gui = new lil.GUI({ title: '3D粒子控制面板' });
            
            gui.add(config, 'shape', ['爱心', '土星', '烟花']).name('形状选择').onChange(createParticles);
            gui.add(config, 'heartText').name('心形下方文字').onChange(updateHeartText); // 实时更改汉字内容
            gui.addColor(config, 'color').name('星球/爱心主色').onChange(createParticles);
            gui.addColor(config, 'ringColor').name('土星环独立色').onChange(createParticles); 
            gui.add(config, 'size', 0.05, 0.4, 0.01).name('粒子大小').onChange(v => particleMaterial.size = v);
            gui.add(config, 'spread', 0.0, 3.0, 0.1).name('破碎度/扩散').onChange(createParticles); 
            gui.add(config, 'particleCount', 2000, 30000, 1000).name('粒子总数量').onChange(createParticles);
            
            gui.domElement.style.top = '60px';
            gui.domElement.style.right = '20px';
        }

        // --- 6. 鼠标与滚动交互监听 ---
        function initMouseControls() {
            window.addEventListener('mousedown', (e) => {
                // 如果点击的是控制面板，则不触发旋转
                if (e.target.closest('.lil-gui')) return;
                isMouseDown = true;
                previousMousePosition = { x: e.clientX, y: e.clientY };
            });

            window.addEventListener('mousemove', (e) => {
                if (!isMouseDown) return;
                const deltaX = e.clientX - previousMousePosition.x;
                const deltaY = e.clientY - previousMousePosition.y;

                // 鼠标灵敏度计算，并更新目标弧度值
                currentTargetRotation.y += deltaX * 0.008;
                currentTargetRotation.x += deltaY * 0.008;

                previousMousePosition = { x: e.clientX, y: e.clientY };
            });

            window.addEventListener('mouseup', () => isMouseDown = false);

            window.addEventListener('wheel', (e) => {
                if (e.target.closest('.lil-gui')) return;
                // 滚轮控制缩放大小
                currentTargetScale -= e.deltaY * 0.001;
                currentTargetScale = THREE.MathUtils.clamp(currentTargetScale, 0.2, 3.5);
            });
        }

        // --- 7. MediaPipe 手势识别 ---
        function initHands() {
            const videoElement = document.getElementById('webcam');
            const loadingElement = document.getElementById('loading');

            const hands = new Hands({
                locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
            });

            hands.setOptions({
                maxNumHands: 1,   maxNumHands: 1、
                modelComplexity: 1,   modelComplexity: 1、
                minDetectionConfidence: 0.5,
                minTrackingConfidence: 0.5
            });

            hands.onResults((results) => {
                if (loadingElement) loadingElement.style.opacity = 0;

                // 如果检测到手掌，则手势控制会实时覆盖当前目标值
                if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {如果 (results.multiHandLandmarks 且 results.multiHandLandmarks.length > 0) {
                    const landmarks = results.multiHandLandmarks[0];

                    const distance = Math.sqrt(
                        Math.pow(landmarks[4].x - landmarks[8].x, 2) +
                        Math.pow(landmarks[4].y - landmarks[8].y, 2)
                    );
                    currentTargetScale = THREE.MathUtils.mapLinear(distance, 0.05, 0.25, 0.4, 2.6);
                    currentTargetScale = THREE.MathUtils.clamp(currentTargetScale, 0.2, 3.5);

                    const palm = landmarks[9];
                    currentTargetRotation.y = (palm.x - 0.5) * -5;
                    currentTargetRotation.x = (palm.y - 0.5) * 5;
                }
            });

            const cameraUtils = new Camera(videoElement, {
                onFrame: async () => {
                    await hands.send({ image: videoElement });
                },
                width: 640,
                height: 480
            });
            cameraUtils.start();
        }

        // --- 8. 窗口控制 ---
        function initWindowControls() {
            if (document.getElementById('loading')) {
                // 即使不开启摄像头，2秒后也隐去加载提示，允许全鼠标操作
                setTimeout(() => { document.getElementById('loading').style.opacity = 0; }, 2000);
            }

            const btn = document.getElementById('fullscreen-btn');
            btn.addEventListener('click', () => {
                if (!document.fullscreenElement) {
                    document.documentElement.requestFullscreen().then(() => btn.innerText = '退出全屏');
                } else {
                    document.exitFullscreen().then(() => btn.innerText = '全屏模式');
                }
            });

            window.addEventListener('resize', () => {
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight);
            });
        }

        window.onload = () => {
            initThree();
            initGUI();
            initMouseControls();
            initHands();
            initWindowControls();
        };
    </script>
</body>
</html>
