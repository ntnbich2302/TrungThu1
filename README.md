<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chúc Mừng Trung Thu</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #000;
            overflow: hidden;
            font-family: Arial, sans-serif;
            color: #fff;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .container {
            position: relative;
            z-index: 10;
        }

        .message {
            font-size: 24px;
            text-align: center;
            margin-bottom: 50px;
            animation: glow 2s ease-in-out infinite alternate;
            text-shadow: 0 0 20px #ffd700;
            opacity: 0;
            transition: opacity 2s ease-in;
        }

        .message.show {
            opacity: 1;
        }

        @keyframes glow {
            from {
                text-shadow: 0 0 20px #ffd700, 0 0 30px #ffd700, 0 0 40px #ffd700;
            }
            to {
                text-shadow: 0 0 10px #ff0000, 0 0 20px #ff0000, 0 0 30px #ff0000;
            }
        }

        canvas {
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }

        .debug {
            position: absolute;
            top: 10px;
            left: 10px;
            color: #fff;
            z-index: 20;
            font-size: 12px;
        }
    </style>
</head>
<body>
    <div class="debug" id="debug">Loading... Chờ 8s để thấy tim đập! 💓</div>
    <div class="container">
        <div class="message" id="message1" style="display: none;">Chúc bạn iu Minh Phúc trung thu ấm áp và vui vẻ heng</div>
    </div>
    <canvas id="fireworksCanvas"></canvas>

    <script>
        const canvas = document.getElementById('fireworksCanvas');
        const ctx = canvas.getContext('2d');
        const messageEl = document.getElementById('message1');
        const debugEl = document.getElementById('debug');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        let particles = [];
        let fireworks = [];
        let textParticles = [];
        let lanterns = []; // Mảng cho lồng đèn
        let animationPhase = 0; // 0: circle, 1: transition to heart, 2: heart formed
        let phaseStartTime = 0;
        let heartbeatScale = 1; // For text heart beating
        let strongHeartbeatScale = 1; // For strong beating heart

        // Texts for circling to text heart
        const text1 = "Chúc bạn iu Minh Phúc Trung Thu vui vẻ!";
        const text2 = "Chúc bạn iu Minh Phúc trung thu ấm áp và vui vẻ heng";
        const fullText = text1 + " " + text2; // Combine for particles
        const chars = fullText.split('').filter(c => c.trim() !== '');

        // Central message text
        const centralText = "Chúc bạn iu Minh Phúc trung thu ấm áp và vui vẻ heng";

        class TextParticle {
            constructor(char, index) {
                this.char = char;
                this.targetX = 0;
                this.targetY = 0;
                this.x = 0;
                this.y = 0;
                this.vx = 0;
                this.vy = 0;
                this.size = 20;
                this.color = '#FFD700';
                this.life = 1;
                this.index = index;
                this.angle = (Math.PI * 2 * index) / chars.length;
                this.radius = Math.min(canvas.width, canvas.height) * 0.3;
                this.centerX = canvas.width / 2;
                this.centerY = canvas.height / 2;
                this.phase = 0; // 0: circle, 1: moving to heart
                this.baseTargetX = 0; // Store base target for scaling
                this.baseTargetY = 0;
            }

            initCircle() {
                this.x = this.centerX + Math.cos(this.angle) * this.radius;
                this.y = this.centerY + Math.sin(this.angle) * this.radius;
                this.angle += 0.05; // Rotate speed
            }

            setHeartTarget() {
                const heartSize = 150;
                const t = (Math.PI * 2 * this.index) / chars.length;
                let hx = 16 * Math.pow(Math.sin(t), 3);
                let hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)); // Lật y để không ngược
                this.baseTargetX = this.centerX + (hx * heartSize / 16) * 0.5;
                this.baseTargetY = this.centerY + (hy * heartSize / 13) * 0.5;
            }

            update() {
                if (animationPhase === 0) {
                    // Circle rotation
                    this.angle += 0.08;
                    this.x = this.centerX + Math.cos(this.angle) * this.radius;
                    this.y = this.centerY + Math.sin(this.angle) * this.radius;
                } else if (animationPhase === 1) {
                    // Transition to heart
                    const dx = this.baseTargetX - this.x;
                    const dy = this.baseTargetY - this.y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    if (dist > 1) {
                        this.vx = (dx / dist) * 3;
                        this.vy = (dy / dist) * 3;
                        this.x += this.vx;
                        this.y += this.vy;
                    } else {
                        this.x = this.baseTargetX;
                        this.y = this.baseTargetY;
                    }
                } else if (animationPhase === 2) {
                    // Beating heart: scale positions around center
                    const dx = this.baseTargetX - this.centerX;
                    const dy = this.baseTargetY - this.centerY;
                    this.x = this.centerX + dx * heartbeatScale;
                    this.y = this.centerY + dy * heartbeatScale;
                    this.size = 20 * heartbeatScale; // Scale size too for better effect
                }
                // Chỉ decay life ở phase < 2
                if (animationPhase < 2) {
                    this.life = Math.max(0, this.life - 0.005);
                }
                return this.life > 0;
            }

            draw() {
                ctx.save();
                ctx.globalAlpha = this.life;
                ctx.fillStyle = this.color;
                ctx.font = `${this.size}px Arial`;
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(this.char, this.x, this.y);
                ctx.restore();
            }
        }

        // Init text particles
        chars.forEach((char, i) => {
            textParticles.push(new TextParticle(char, i));
        });
        textParticles.forEach(tp => tp.initCircle());

        class BeatingHeart {
            constructor(centerX, centerY, baseSize = 200) {
                this.centerX = centerX;
                this.centerY = centerY;
                this.baseSize = baseSize;
                this.color = '#FF4500'; // Orange-red for heart
            }

            draw() {
                ctx.save();
                ctx.fillStyle = this.color;
                ctx.globalAlpha = 0.4; // Tăng alpha để rõ hơn
                ctx.strokeStyle = '#FFD700';
                ctx.lineWidth = 2;
                ctx.beginPath();
                const scale = this.baseSize * heartbeatScale / 200; // Sync with text scale
                const steps = 100;
                for (let i = 0; i < steps; i++) {
                    const t = (Math.PI * 2 * i) / steps;
                    let hx = 16 * Math.pow(Math.sin(t), 3);
                    let hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
                    const px = this.centerX + hx * scale / 16;
                    const py = this.centerY + hy * scale / 13;
                    if (i === 0) ctx.moveTo(px, py);
                    else ctx.lineTo(px, py);
                }
                ctx.closePath();
                ctx.fill();
                ctx.stroke(); // Thêm viền vàng để nổi bật
                ctx.restore();
            }
        }

        // New strong beating heart with central text
        class StrongBeatingHeart {
            constructor(centerX, centerY, baseSize = 300) {
                this.centerX = centerX;
                this.centerY = centerY;
                this.baseSize = baseSize;
                this.color = '#FF1493'; // Hot pink for strong heart
            }

            draw() {
                ctx.save();
                // Draw heart outline
                ctx.strokeStyle = '#FF69B4';
                ctx.lineWidth = 4;
                ctx.globalAlpha = 0.8; // Tăng alpha để rõ hơn ở giữa
                ctx.beginPath();
                const scale = this.baseSize * strongHeartbeatScale / 300; // Stronger scale
                const steps = 120;
                for (let i = 0; i < steps; i++) {
                    const t = (Math.PI * 2 * i) / steps;
                    let hx = 16 * Math.pow(Math.sin(t), 3);
                    let hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
                    const px = this.centerX + hx * scale / 16;
                    const py = this.centerY + hy * scale / 13;
                    if (i === 0) ctx.moveTo(px, py);
                    else ctx.lineTo(px, py);
                }
                ctx.closePath();
                ctx.stroke();

                // Draw filled heart with stronger alpha
                ctx.fillStyle = this.color;
                ctx.globalAlpha = 0.5;
                ctx.beginPath();
                for (let i = 0; i < steps; i++) {
                    const t = (Math.PI * 2 * i) / steps;
                    let hx = 16 * Math.pow(Math.sin(t), 3);
                    let hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
                    const px = this.centerX + hx * scale / 16;
                    const py = this.centerY + hy * scale / 13;
                    if (i === 0) ctx.moveTo(px, py);
                    else ctx.lineTo(px, py);
                }
                ctx.closePath();
                ctx.fill();

                // Draw central text with glow - tăng kích thước và glow
                ctx.globalAlpha = 1;
                ctx.shadowColor = '#FFD700';
                ctx.shadowBlur = 20;
                ctx.fillStyle = '#FFD700';
                ctx.font = 'bold 32px Arial'; // Tăng font size
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(centralText, this.centerX, this.centerY); // Chính giữa tim
                ctx.shadowBlur = 0; // Reset shadow
                ctx.restore();
            }
        }

        // Thêm class cho lồng đèn Trung Thu - cải thiện chân thực và đa dạng màu
        class Lantern {
            constructor(x, y) {
                this.x = x;
                this.y = y;
                this.vy = -0.8 - Math.random() * 0.4; // Bay lên mượt
                this.vx = (Math.random() - 0.5) * 0.4; // Trôi ngang
                // Đa dạng kích thước
                this.width = 70 + Math.random() * 50; // 70-120px rộng
                this.height = 90 + Math.random() * 40; // 90-130px cao
                // Đa dạng màu: đỏ, cam, vàng, hồng, xanh lá nhạt (truyền thống Trung Thu)
                const colors = [
                    '#FF4500', // Đỏ cam
                    '#FF6347', // Tomato
                    '#FFD700', // Vàng
                    '#FF69B4', // Hot pink
                    '#32CD32'  // Lime green
                ];
                this.color = colors[Math.floor(Math.random() * colors.length)];
                this.glowColor = '#FFD700'; // Glow vàng chung
                this.life = 1;
                this.decay = 0.997; // Fade rất chậm
                this.swing = Math.random() * Math.PI * 2; // Đu đưa
                this.swingSpeed = 0.015 + Math.random() * 0.01;
                this.pulse = Math.random() * Math.PI * 2; // Pulse sáng
                this.pulseSpeed = 0.04 + Math.random() * 0.02;
                this.patternType = Math.random() > 0.5 ? 'stripes' : 'stars'; // Họa tiết sọc hoặc sao
            }

            update() {
                this.x += this.vx;
                this.y += this.vy;
                this.swing += this.swingSpeed;
                this.pulse += this.pulseSpeed;
                this.life *= this.decay;
                // Reset nếu bay ra ngoài
                if (this.y < -this.height) {
                    this.y = canvas.height + this.height;
                    this.x = Math.random() * canvas.width;
                    this.life = 1;
                }
                return this.life > 0.01;
            }

            draw() {
                ctx.save();
                ctx.globalAlpha = this.life;
                ctx.shadowColor = this.glowColor;
                ctx.shadowBlur = 30; // Glow mạnh hơn cho chân thực
                // Vẽ thân đèn lồng (hình trụ bo góc, giống giấy thật)
                ctx.fillStyle = this.color;
                const radius = 15; // Bo góc lớn hơn
                ctx.beginPath();
                ctx.moveTo(this.x + radius, this.y - this.height / 2);
                ctx.lineTo(this.x + this.width - radius, this.y - this.height / 2);
                ctx.quadraticCurveTo(this.x + this.width, this.y - this.height / 2, this.x + this.width, this.y - this.height / 2 + radius);
                ctx.lineTo(this.x + this.width, this.y + this.height / 2 - radius);
                ctx.quadraticCurveTo(this.x + this.width, this.y + this.height / 2, this.x + this.width - radius, this.y + this.height / 2);
                ctx.lineTo(this.x + radius, this.y + this.height / 2);
                ctx.quadraticCurveTo(this.x, this.y + this.height / 2, this.x, this.y + this.height / 2 - radius);
                ctx.lineTo(this.x, this.y - this.height / 2 + radius);
                ctx.quadraticCurveTo(this.x, this.y - this.height / 2, this.x + radius, this.y - this.height / 2);
                ctx.closePath();
                ctx.fill();
                // Viền đèn lồng dày
                ctx.strokeStyle = '#FFF';
                ctx.lineWidth = 4;
                ctx.stroke();
                // Họa tiết đa dạng
                if (this.patternType === 'stripes') {
                    // Sọc ngang (truyền thống)
                    ctx.strokeStyle = '#FF8C00';
                    ctx.lineWidth = 2;
                    for (let i = 1; i < 5; i++) {
                        const stripeY = this.y - this.height / 2 + (this.height / 5) * i;
                        ctx.beginPath();
                        ctx.moveTo(this.x - 10, stripeY);
                        ctx.lineTo(this.x + this.width + 10, stripeY);
                        ctx.stroke();
                    }
                } else {
                    // Họa tiết sao (ngẫu nhiên)
                    ctx.fillStyle = '#FF8C00';
                    for (let i = 0; i < 6; i++) {
                        const starX = this.x + (Math.random() - 0.5) * this.width;
                        const starY = this.y + (Math.random() - 0.5) * this.height;
                        ctx.beginPath();
                        ctx.arc(starX, starY, 3, 0, Math.PI * 2);
                        ctx.fill();
                    }
                }
                // Dây đèn lồng (đu đưa mạnh hơn)
                ctx.strokeStyle = '#8B4513'; // Nâu
                ctx.lineWidth = 3;
                ctx.beginPath();
                const swingX = Math.sin(this.swing) * 10;
                ctx.moveTo(this.x + swingX, this.y - this.height / 2 - 20);
                ctx.lineTo(this.x + swingX, this.y - this.height / 2);
                ctx.stroke();
                // Ánh sáng bên trong (gradient pulse mạnh, như nến thật)
                const pulseSize = 1 + Math.sin(this.pulse) * 0.3;
                const gradient = ctx.createRadialGradient(this.x, this.y, 0, this.x, this.y, this.width / 1.5);
                gradient.addColorStop(0, this.glowColor);
                gradient.addColorStop(0.5, `rgba(255, 215, 0, ${Math.sin(this.pulse) * 0.5 + 0.5})`);
                gradient.addColorStop(1, 'rgba(255, 215, 0, 0.1)');
                ctx.fillStyle = gradient;
                ctx.beginPath();
                ctx.ellipse(this.x, this.y, this.width / 2 * pulseSize, this.height / 3 * pulseSize, 0, 0, Math.PI * 2); // Ellipse cho ánh sáng dọc
                ctx.fill();
                ctx.restore();
            }
        }

        const beatingHeart = new BeatingHeart(canvas.width / 2, canvas.height * 0.4, 200); // Đặt tim text cao hơn
        const strongBeatingHeart = new StrongBeatingHeart(canvas.width / 2, canvas.height * 0.6, 350); // Tim lớn ở giữa dưới, to hơn

        class Particle {
            constructor(x, y, vx, vy, color, life) {
                this.x = x;
                this.y = y;
                this.vx = vx;
                this.vy = vy;
                this.color = color;
                this.life = life;
                this.decay = 0.98;
                this.gravity = 0.05;
            }

            update() {
                this.x += this.vx;
                this.y += this.vy;
                this.vy += this.gravity;
                this.life *= this.decay;
                return this.life > 0.01;
            }

            draw() {
                ctx.globalAlpha = this.life;
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, 2, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        class Firework {
            constructor(x, y) {
                this.x = x;
                this.y = y;
                this.targetY = canvas.height * 0.3;
                this.speed = 5;
                this.exploded = false;
                this.color = '#FFD700';
            }

            update() {
                if (!this.exploded) {
                    this.y -= this.speed;
                    if (this.y <= this.targetY) {
                        this.explode();
                    }
                }
                return this.exploded;
            }

            explode() {
                this.exploded = true;
                const heartSize = 80;
                const numParticles = 100;
                for (let i = 0; i < numParticles; i++) {
                    const t = (Math.PI * 2 * i) / numParticles;
                    let hx = 16 * Math.pow(Math.sin(t), 3);
                    let hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)); // Lật y để đúng chiều
                    hx = this.x + (hx * heartSize / 16) * 0.6;
                    hy = this.y + (hy * heartSize / 13) * 0.6 - 20;
                    const angle = Math.atan2(hy - this.y, hx - this.x);
                    const speed = 2 + Math.random() * 3;
                    const vx = Math.cos(angle) * speed + (Math.random() - 0.5) * 2;
                    const vy = Math.sin(angle) * speed + (Math.random() - 0.5) * 2 - 1;
                    particles.push(new Particle(hx, hy, vx, vy, this.color, 1));
                }
            }

            draw() {
                if (!this.exploded) {
                    ctx.fillStyle = this.color;
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, 2, 0, Math.PI * 2);
                    ctx.fill();
                }
            }
        }

        function animate() {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.1)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            const now = Date.now();
            if (animationPhase === 0 && now - phaseStartTime > 5000) { // Run circle for 5s
                animationPhase = 1;
                phaseStartTime = now;
                textParticles.forEach(tp => tp.setHeartTarget());
                debugEl.textContent = 'Phase 1: Chữ bay vào tim...';
            } else if (animationPhase === 1 && now - phaseStartTime > 3000) { // Transition 3s
                animationPhase = 2;
                phaseStartTime = now;
                messageEl.style.display = 'none'; // Ẩn message DOM vì giờ vẽ trên canvas
                debugEl.textContent = 'Phase 2: Tim đang đập! 💓';
            }

            // Update heartbeat scales
            if (animationPhase === 2) {
                heartbeatScale = 1 + 0.2 * Math.sin(now * 0.004); // Text heart beat
                strongHeartbeatScale = 1 + 0.3 * Math.sin(now * 0.006); // Stronger, faster beat
            }

            // Draw text heart background first
            if (animationPhase === 2) {
                beatingHeart.draw();
            }

            // Không filter textParticles nữa, giữ vĩnh viễn
            textParticles.forEach(tp => {
                if (tp.update()) {
                    tp.draw();
                }
            });

            // Draw strong beating heart with central text - vẽ sau để ở trên cùng
            if (animationPhase === 2) {
                strongBeatingHeart.draw();
            }

            // Hiệu ứng lồng đèn: Tạo ngẫu nhiên từ đầu, tăng tần suất ở phase 2
            const lanternChance = animationPhase >= 0 ? 0.008 : 0.001; // Tăng tần suất để nhiều hơn
            if (Math.random() < lanternChance) {
                lanterns.push(new Lantern(Math.random() * canvas.width, canvas.height));
            }

            // Update and draw lanterns
            lanterns = lanterns.filter(lantern => {
                lantern.update();
                lantern.draw();
                return lantern.life > 0.01;
            });

            // Fireworks
            if (Math.random() < 0.03 && animationPhase >= 1) { // Start fireworks after text settles
                fireworks.push(new Firework(Math.random() * canvas.width * 0.8 + canvas.width * 0.1, canvas.height));
            }

            fireworks = fireworks.filter(fw => {
                fw.update();
                fw.draw();
                return !fw.exploded || (fw.exploded && Math.random() < 0.99);
            });

            particles = particles.filter(p => {
                if (p.update()) {
                    p.draw();
                    return true;
                }
                return false;
            });

            debugEl.textContent = `Phase: ${animationPhase} | Text scale: ${heartbeatScale.toFixed(2)} | Strong scale: ${strongHeartbeatScale.toFixed(2)} | Lanterns: ${lanterns.length}`;
            requestAnimationFrame(animate);
        }

        phaseStartTime = Date.now();
        animate();

        window.addEventListener('resize', () => {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            textParticles.forEach(tp => {
                tp.centerX = canvas.width / 2;
                tp.centerY = canvas.height / 2;
                if (animationPhase === 0) tp.initCircle();
            });
            beatingHeart.centerX = canvas.width / 2;
            beatingHeart.centerY = canvas.height * 0.4;
            strongBeatingHeart.centerX = canvas.width / 2;
            strongBeatingHeart.centerY = canvas.height * 0.6;
        });
    </script>
</body>
</html>
