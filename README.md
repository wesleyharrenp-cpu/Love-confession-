<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Coding Confessional</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@300;400;500&family=Crimson+Text:ital,wght@0,400;0,600;1,400&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background: #0a0a0f;
            color: #e0e0e0;
            font-family: 'Crimson Text', serif;
            min-height: 100vh;
            overflow-x: hidden;
            cursor: none;
        }
        
        /* Custom cursor */
        .cursor {
            width: 20px;
            height: 20px;
            border: 2px solid #ff6b6b;
            border-radius: 50%;
            position: fixed;
            pointer-events: none;
            z-index: 9999;
            transition: transform 0.1s, background 0.3s;
            mix-blend-mode: difference;
        }
        
        .cursor.typing {
            transform: scale(0.5);
            background: #ff6b6b;
        }
        
        /* Scanline effect */
        .scanlines {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(
                to bottom,
                rgba(255,255,255,0),
                rgba(255,255,255,0) 50%,
                rgba(0,0,0,0.2) 50%,
                rgba(0,0,0,0.2)
            );
            background-size: 100% 4px;
            pointer-events: none;
            z-index: 100;
            opacity: 0.3;
        }
        
        /* Vignette */
        .vignette {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, transparent 0%, rgba(0,0,0,0.8) 100%);
            pointer-events: none;
            z-index: 99;
        }
        
        /* Floating particles */
        .particles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }
        
        .particle {
            position: absolute;
            width: 2px;
            height: 2px;
            background: rgba(255, 107, 107, 0.3);
            border-radius: 50%;
            animation: float 20s infinite linear;
        }
        
        @keyframes float {
            from {
                transform: translateY(100vh) translateX(0);
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            to {
                transform: translateY(-100vh) translateX(100px);
                opacity: 0;
            }
        }
        
        /* Main container */
        .confessional {
            max-width: 800px;
            margin: 0 auto;
            padding: 100px 40px;
            position: relative;
            z-index: 10;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        /* Header */
        .header {
            text-align: center;
            margin-bottom: 60px;
            opacity: 0;
            transform: translateY(30px);
        }
        
        .header.visible {
            opacity: 1;
            transform: translateY(0);
            transition: all 1.5s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .header h1 {
            font-family: 'Fira Code', monospace;
            font-size: 1.2rem;
            color: #ff6b6b;
            letter-spacing: 0.3em;
            text-transform: uppercase;
            margin-bottom: 20px;
            font-weight: 300;
        }
        
        .header-icon {
            font-size: 3rem;
            margin-bottom: 20px;
            opacity: 0.8;
            animation: pulse 4s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 0.5; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.1); }
        }
        
        /* Confession text container */
        .confession-text {
            font-size: 1.4rem;
            line-height: 2;
            text-align: justify;
            opacity: 0;
        }
        
        .confession-text.visible {
            opacity: 1;
            transition: opacity 2s ease;
        }
        
        /* Individual lines */
        .line {
            opacity: 0;
            transform: translateX(-20px);
            filter: blur(4px);
            margin-bottom: 0.5em;
            position: relative;
            padding-left: 30px;
        }
        
        .line::before {
            content: '>';
            position: absolute;
            left: 0;
            color: #ff6b6b;
            opacity: 0;
            font-family: 'Fira Code', monospace;
            font-size: 0.8em;
            top: 0.2em;
        }
        
        .line.revealed {
            opacity: 1;
            transform: translateX(0);
            filter: blur(0);
            transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .line.revealed::before {
            opacity: 0.6;
            transition: opacity 0.5s ease 0.3s;
        }
        
        /* Syntax highlighting simulation */
        .code-ref {
            font-family: 'Fira Code', monospace;
            background: rgba(255, 107, 107, 0.1);
            padding: 2px 8px;
            border-radius: 3px;
            color: #ff8e8e;
            font-size: 0.9em;
            border-left: 2px solid #ff6b6b;
        }
        
        .highlight {
            color: #ffd93d;
            font-style: italic;
        }
        
        .emphasis {
            color: #6bcf7f;
            font-weight: 600;
        }
        
        /* Cursor blink at end of line */
        .typing-cursor {
            display: inline-block;
            width: 3px;
            height: 1.2em;
            background: #ff6b6b;
            margin-left: 5px;
            animation: blink 1s infinite;
            vertical-align: middle;
        }
        
        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0; }
        }
        
        /* Progress indicator */
        .progress-bar {
            position: fixed;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            width: 200px;
            height: 2px;
            background: rgba(255, 107, 107, 0.2);
            border-radius: 2px;
            overflow: hidden;
            opacity: 0;
            z-index: 50;
        }
        
        .progress-bar.visible {
            opacity: 1;
            transition: opacity 1s ease;
        }
        
        .progress-fill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #ff6b6b, #ffd93d);
            transition: width 0.3s ease;
        }
        
        /* Completion message */
        .completion {
            text-align: center;
            margin-top: 60px;
            opacity: 0;
            transform: translateY(20px);
            font-family: 'Fira Code', monospace;
            font-size: 0.9rem;
            color: #6bcf7f;
            letter-spacing: 0.2em;
        }
        
        .completion.visible {
            opacity: 1;
            transform: translateY(0);
            transition: all 1s ease;
        }
        
        /* Interactive hint */
        .hint {
            position: fixed;
            bottom: 80px;
            left: 50%;
            transform: translateX(-50%);
            font-family: 'Fira Code', monospace;
            font-size: 0.8rem;
            color: rgba(255, 255, 255, 0.3);
            letter-spacing: 0.1em;
            opacity: 0;
            animation: fadeHint 3s infinite;
            z-index: 50;
        }
        
        @keyframes fadeHint {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 0.6; }
        }
        
        /* Glitch effect for dramatic moments */
        .glitch {
            position: relative;
        }
        
        .glitch::before,
        .glitch::after {
            content: attr(data-text);
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
        }
        
        .glitch.active::before {
            animation: glitch-1 0.3s linear;
            color: #ff6b6b;
            z-index: -1;
        }
        
        .glitch.active::after {
            animation: glitch-2 0.3s linear;
            color: #6bcf7f;
            z-index: -2;
        }
        
        @keyframes glitch-1 {
            0%, 100% { opacity: 0; transform: translate(0); }
            20% { opacity: 0.8; transform: translate(-3px, 3px); }
            40% { opacity: 0.8; transform: translate(3px, -3px); }
            60% { opacity: 0.8; transform: translate(-3px, -3px); }
            80% { opacity: 0.8; transform: translate(3px, 3px); }
        }
        
        @keyframes glitch-2 {
            0%, 100% { opacity: 0; transform: translate(0); }
            20% { opacity: 0.8; transform: translate(3px, -3px); }
            40% { opacity: 0.8; transform: translate(-3px, 3px); }
            60% { opacity: 0.8; transform: translate(3px, 3px); }
            80% { opacity: 0.8; transform: translate(-3px, -3px); }
        }
        
        /* Responsive */
        @media (max-width: 600px) {
            .confessional {
                padding: 60px 20px;
            }
            .confession-text {
                font-size: 1.1rem;
            }
            .header h1 {
                font-size: 1rem;
            }
        }
        
        /* Pause button for accessibility */
        .controls {
            position: fixed;
            top: 30px;
            right: 30px;
            z-index: 200;
            opacity: 0;
            transition: opacity 0.5s;
        }
        
        .controls.visible {
            opacity: 1;
        }
        
        .control-btn {
            background: transparent;
            border: 1px solid rgba(255, 107, 107, 0.5);
            color: #ff6b6b;
            padding: 8px 16px;
            font-family: 'Fira Code', monospace;
            font-size: 0.8rem;
            cursor: pointer;
            border-radius: 4px;
            transition: all 0.3s;
        }
        
        .control-btn:hover {
            background: rgba(255, 107, 107, 0.1);
            border-color: #ff6b6b;
        }
    </style>
</head>
<body>
    <div class="cursor" id="cursor"></div>
    <div class="scanlines"></div>
    <div class="vignette"></div>
    <div class="particles" id="particles"></div>
    
    <div class="controls" id="controls">
        <button class="control-btn" id="pauseBtn">PAUSE</button>
    </div>
    
    <div class="confessional">
        <div class="header" id="header">
            <div class="header-icon">🕯️</div>
            <h1>/// CODING CONFESSION ///</h1>
            <p style="color: rgba(255,255,255,0.5); font-style: italic;">Case File #042: The Production Incident</p>
        </div>
        
        <div class="confession-text" id="confessionText">
            <!-- Lines will be injected here by JavaScript -->
        </div>
        
        <div class="completion" id="completion">
            [CONFESSION LOGGED // FORGIVENESS PENDING]
        </div>
    </div>
    
    <div class="progress-bar" id="progressBar">
        <div class="progress-fill" id="progressFill"></div>
    </div>
    
    <div class="hint" id="hint">click anywhere to accelerate revelation</div>

    <script>
        // Confession content - customize this for your sins
        const confessionLines = [
            "It was a Tuesday. 3:47 AM.",
            "The kind of hour where <span class='code-ref'>console.log</span> becomes your only friend.",
            "",
            "I was pushing a <span class='highlight'>"hotfix"</span> to production.",
            "Just a <span class='emphasis'>tiny</span> change, I told myself.",
            "One line. What could go wrong?",
            "",
            "I didn't write tests.",
            "I didn't check the <span class='code-ref'>--force</span> flag.",
            "I didn't tell anyone I was awake.",
            "",
            "The database listened.",
            "The database obeyed.",
            "The database <span class='glitch' data-text='SCREAMED'>SCREAMED</span> into the void.",
            "",
            "Two million records.",
            "Gone before my coffee went cold.",
            "",
            "I learned that night that <span class='code-ref'>rm -rf</span> has a spiritual cousin:",
            "It's called <span class='highlight'>overconfidence</span>.",
            "",
            "Now I have branch protection.",
            "Now I have staging environments.",
            "Now I have <span class='emphasis'>nightmares</span> about auto-increment IDs.",
            "",
            "But I still remember the silence after the deploy.",
            "The Slack channel lighting up like a Christmas tree of panic.",
            "My name in <span class='code-ref'>#incident-response</span>,",
            "Forever etched in the runbooks of shame.",
            "",
            "Forgive me, Father, for I have <span class='code-ref'>git push --force</span>'d.",
            "",
            "I knew exactly what I was doing.",
            "I just didn't know what it would cost."
        ];

        // State
        let currentLine = 0;
        let isPaused = false;
        let isAccelerated = false;
        let baseDelay = 1800; // Medium pace - 1.8 seconds between lines
        let acceleratedDelay = 400;
        let glitchTriggers = [10, 20]; // Line indices to trigger glitch
        
        // DOM elements
        const cursor = document.getElementById('cursor');
        const confessionText = document.getElementById('confessionText');
        const progressFill = document.getElementById('progressFill');
        const progressBar = document.getElementById('progressBar');
        const header = document.getElementById('header');
        const completion = document.getElementById('completion');
        const hint = document.getElementById('hint');
        const controls = document.getElementById('controls');
        const pauseBtn = document.getElementById('pauseBtn');
        const particles = document.getElementById('particles');

        // Initialize particles
        function createParticles() {
            for (let i = 0; i < 30; i++) {
                const p = document.createElement('div');
                p.className = 'particle';
                p.style.left = Math.random() * 100 + '%';
                p.style.animationDelay = Math.random() * 20 + 's';
                p.style.animationDuration = (15 + Math.random() * 10) + 's';
                particles.appendChild(p);
            }
        }

        // Custom cursor
        document.addEventListener('mousemove', (e) => {
            cursor.style.left = e.clientX - 10 + 'px';
            cursor.style.top = e.clientY - 10 + 'px';
        });

        document.addEventListener('mousedown', () => {
            cursor.classList.add('typing');
            isAccelerated = true;
        });

        document.addEventListener('mouseup', () => {
            cursor.classList.remove('typing');
            isAccelerated = false;
        });

        // Click to accelerate
        document.addEventListener('click', (e) => {
            if (e.target === pauseBtn) return;
            isAccelerated = true;
            setTimeout(() => isAccelerated = false, 1000);
        });

        // Pause control
        pauseBtn.addEventListener('click', () => {
            isPaused = !isPaused;
            pauseBtn.textContent = isPaused ? 'RESUME' : 'PAUSE';
        });

        // Create line element
        function createLine(text, index) {
            const line = document.createElement('div');
            line.className = 'line';
            line.innerHTML = text;
            
            // Add typing cursor to last visible line
            if (index === currentLine) {
                const cursorSpan = document.createElement('span');
                cursorSpan.className = 'typing-cursor';
                line.appendChild(cursorSpan);
            }
            
            // Check for glitch trigger
            if (glitchTriggers.includes(index)) {
                setTimeout(() => {
                    line.querySelector('.glitch')?.classList.add('active');
                }, 500);
            }
            
            return line;
        }

        // Reveal next line
        function revealNextLine() {
            if (isPaused) {
                setTimeout(revealNextLine, 100);
                return;
            }

            if (currentLine >= confessionLines.length) {
                finishConfession();
                return;
            }

            // Remove typing cursor from previous line
            const prevLine = confessionText.children[currentLine - 1];
            if (prevLine) {
                const tc = prevLine.querySelector('.typing-cursor');
                if (tc) tc.remove();
            }

            // Create and reveal new line
            const lineText = confessionLines[currentLine];
            const line = createLine(lineText, currentLine);
            confessionText.appendChild(line);
            
            // Trigger reflow for animation
            line.offsetHeight;
            line.classList.add('revealed');

            // Update progress
            const progress = ((currentLine + 1) / confessionLines.length) * 100;
            progressFill.style.width = progress + '%';

            currentLine++;
            
            // Calculate delay
            const delay = isAccelerated ? acceleratedDelay : baseDelay;
            
            // Vary delay slightly for natural rhythm
            const variance = Math.random() * 400 - 200;
            const finalDelay = Math.max(300, delay + variance);
            
            setTimeout(revealNextLine, finalDelay);
        }

        // Finish confession
        function finishConfession() {
            setTimeout(() => {
                completion.classList.add('visible');
                hint.style.opacity = '0';
                progressBar.style.opacity = '0.3';
                
                // Final glitch effect
                document.body.style.animation = 'glitch-1 0.3s';
                setTimeout(() => {
                    document.body.style.animation = '';
                }, 300);
            }, 1000);
        }

        // Initialize
        function init() {
            createParticles();
            
            // Show header first
            setTimeout(() => {
                header.classList.add('visible');
            }, 500);
            
            // Show controls
            setTimeout(() => {
                controls.classList.add('visible');
            }, 2000);
            
            // Start confession after header
            setTimeout(() => {
                confessionText.classList.add('visible');
                progressBar.classList.add('visible');
                hint.style.opacity = '1';
                revealNextLine();
            }, 2500);
        }

        // Start
        init();

        // Keyboard controls
        document.addEventListener('keydown', (e) => {
            if (e.code === 'Space') {
                e.preventDefault();
                isPaused = !isPaused;
                pauseBtn.textContent = isPaused ? 'RESUME' : 'PAUSE';
            }
            if (e.code === 'ArrowRight') {

            
