<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ICT/SMC Chart Markup Analyzer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        * { font-family: 'Inter', sans-serif; }
        .mono { font-family: 'JetBrains Mono', monospace; }
        #canvasContainer { position: relative; overflow: hidden; }
        #chartCanvas { cursor: crosshair; }
        .tool-active { background: #3b82f6; color: white; }
    </style>
</head>
<body class="bg-slate-950 text-slate-200 min-h-screen">
    
    <!-- Header -->
    <header class="bg-slate-900 border-b border-slate-800 p-4">
        <div class="flex items-center justify-between max-w-7xl mx-auto">
            <div>
                <h1 class="text-xl font-bold text-white">ICT/SMC Chart Markup Analyzer</h1>
                <p class="text-sm text-slate-400">Upload screenshot → Mark patterns → Get analysis</p>
            </div>
            <div class="flex gap-3">
                <input type="file" id="imageUpload" accept="image/*" class="hidden" onchange="loadImage(event)">
                <button onclick="document.getElementById('imageUpload').click()" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-lg text-sm font-medium transition-colors">
                    📤 Upload Chart Screenshot
                </button>
                <button onclick="clearCanvas()" class="px-4 py-2 bg-slate-800 hover:bg-slate-700 rounded-lg text-sm transition-colors">
                    Clear
                </button>
                <button onclick="analyzeMarkings()" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 rounded-lg text-sm font-medium transition-colors">
                    🔍 Analyze
                </button>
            </div>
        </div>
    </header>

    <div class="flex h-[calc(100vh-80px)]">
        
        <!-- Left Toolbar -->
        <aside class="w-64 bg-slate-900 border-r border-slate-800 p-4 space-y-4 overflow-y-auto">
            
            <div class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Drawing Tools</div>
            
            <button onclick="setTool('ob')" id="tool-ob" class="w-full text-left px-4 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 transition-all flex items-center gap-3 border border-slate-700">
                <div class="w-3 h-3 bg-purple-500 rounded"></div>
                <div>
                    <div class="font-medium text-sm">Order Block</div>
                    <div class="text-xs text-slate-400">Mark supply/demand zones</div>
                </div>
            </button>
            
            <button onclick="setTool('fvg')" id="tool-fvg" class="w-full text-left px-4 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 transition-all flex items-center gap-3 border border-slate-700">
                <div class="w-3 h-3 bg-yellow-500 rounded"></div>
                <div>
                    <div class="font-medium text-sm">Fair Value Gap</div>
                    <div class="text-xs text-slate-400">Mark imbalance zones</div>
                </div>
            </button>
            
            <button onclick="setTool('liquidity')" id="tool-liquidity" class="w-full text-left px-4 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 transition-all flex items-center gap-3 border border-slate-700">
                <div class="w-3 h-3 bg-red-500 rounded"></div>
                <div>
                    <div class="font-medium text-sm">Liquidity Pool</div>
                    <div class="text-xs text-slate-400">Mark stop hunts</div>
                </div>
            </button>
            
            <button onclick="setTool('bos')" id="tool-bos" class="w-full text-left px-4 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 transition-all flex items-center gap-3 border border-slate-700">
                <div class="w-3 h-3 bg-blue-500 rounded"></div>
                <div>
                    <div class="font-medium text-sm">Break of Structure</div>
                    <div class="text-xs text-slate-400">Mark BOS/CHoCH</div>
                </div>
            </button>
            
            <button onclick="setTool('entry')" id="tool-entry" class="w-full text-left px-4 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 transition-all flex items-center gap-3 border border-slate-700">
                <div class="w-3 h-3 bg-emerald-500 rounded"></div>
                <div>
                    <div class="font-medium text-sm">Entry Point</div>
                    <div class="text-xs text-slate-400">Mark potential entry</div>
                </div>
            </button>
            
            <button onclick="setTool('sl')" id="tool-sl" class="w-full text-left px-4 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 transition-all flex items-center gap-3 border border-slate-700">
                <div class="w-3 h-3 bg-red-600 rounded"></div>
                <div>
                    <div class="font-medium text-sm">Stop Loss</div>
                    <div class="text-xs text-slate-400">Mark SL level</div>
                </div>
            </button>
            
            <button onclick="setTool('tp')" id="tool-tp" class="w-full text-left px-4 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 transition-all flex items-center gap-3 border border-slate-700">
                <div class="w-3 h-3 bg-emerald-600 rounded"></div>
                <div>
                    <div class="font-medium text-sm">Take Profit</div>
                    <div class="text-xs text-slate-400">Mark TP levels</div>
                </div>
            </button>
            
            <div class="border-t border-slate-800 pt-4 mt-4">
                <div class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Current Tool</div>
                <div id="currentToolDisplay" class="text-sm text-blue-400 font-medium">None selected</div>
            </div>
            
            <div class="border-t border-slate-800 pt-4">
                <div class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Instructions</div>
                <ol class="text-xs text-slate-400 space-y-2 list-decimal list-inside">
                    <li>Upload your chart screenshot</li>
                    <li>Select a marking tool</li>
                    <li>Click & drag on chart to mark</li>
                    <li>Click "Analyze" when done</li>
                </ol>
            </div>
        </aside>

        <!-- Main Canvas Area -->
        <main class="flex-1 bg-slate-950 relative overflow-hidden" id="canvasContainer">
            <canvas id="chartCanvas" class="absolute top-0 left-0"></canvas>
            
            <!-- Empty State -->
            <div id="emptyState" class="absolute inset-0 flex items-center justify-center">
                <div class="text-center">
                    <div class="w-24 h-24 bg-slate-800 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-12 h-12 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                    </div>
                    <p class="text-slate-400">Upload a chart screenshot to begin analysis</p>
                </div>
            </div>
        </main>

        <!-- Right Analysis Panel -->
        <aside class="w-96 bg-slate-900 border-l border-slate-800 p-4 overflow-y-auto" id="analysisPanel" style="display: none;">
            <h2 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
                <span class="w-2 h-2 bg-emerald-500 rounded-full animate-pulse"></span>
                ICT/SMC Analysis
            </h2>
            
            <div id="analysisResults" class="space-y-4">
                <!-- Results populated by JS -->
            </div>
            
            <div class="mt-6 p-4 bg-slate-800/50 rounded-lg border border-slate-700">
                <h3 class="font-bold text-sm mb-2 text-blue-400">Trade Setup Rating</h3>
                <div id="setupRating" class="text-2xl font-bold text-white">--</div>
                <div class="mt-2 h-2 bg-slate-700 rounded-full overflow-hidden">
                    <div id="ratingBar" class="h-full bg-gradient-to-r from-red-500 via-yellow-500 to-emerald-500 w-0 transition-all duration-1000"></div>
                </div>
            </div>
            
            <div class="mt-4 space-y-2">
                <button onclick="exportAnalysis()" class="w-full py-2 bg-blue-600 hover:bg-blue-700 rounded-lg text-sm font-medium transition-colors">
                    Export Analysis Report
                </button>
                <button onclick="saveTemplate()" class="w-full py-2 bg-slate-800 hover:bg-slate-700 rounded-lg text-sm transition-colors">
                    Save as Template
                </button>
            </div>
        </aside>
    </div>

    <script>
        const canvas = document.getElementById('chartCanvas');
        const ctx = canvas.getContext('2d');
        let currentTool = null;
        let isDrawing = false;
        let startX, startY;
        let markings = [];
        let backgroundImage = null;
        
        // Tool colors
        const toolColors = {
            'ob': '#a855f7',      // Purple
            'fvg': '#eab308',     // Yellow
            'liquidity': '#ef4444', // Red
            'bos': '#3b82f6',     // Blue
            'entry': '#10b981',   // Emerald
            'sl': '#dc2626',      // Red dark
            'tp': '#059669'       // Emerald dark
        };
        
        const toolNames = {
            'ob': 'Order Block',
            'fvg': 'Fair Value Gap',
            'liquidity': 'Liquidity Pool',
            'bos': 'Break of Structure',
            'entry': 'Entry Point',
            'sl': 'Stop Loss',
            'tp': 'Take Profit'
        };

        function loadImage(event) {
            const file = event.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                backgroundImage = new Image();
                backgroundImage.onload = function() {
                    // Resize canvas to fit image while maintaining aspect ratio
                    const container = document.getElementById('canvasContainer');
                    const maxWidth = container.clientWidth;
                    const maxHeight = container.clientHeight;
                    
                    let width = backgroundImage.width;
                    let height = backgroundImage.height;
                    
                    if (width > maxWidth) {
                        height = (maxWidth / width) * height;
                        width = maxWidth;
                    }
                    if (height > maxHeight) {
                        width = (maxHeight / height) * width;
                        height = maxHeight;
                    }
                    
                    canvas.width = width;
                    canvas.height = height;
                    
                    document.getElementById('emptyState').style.display = 'none';
                    document.getElementById('analysisPanel').style.display = 'block';
                    
                    redraw();
                };
                backgroundImage.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function setTool(tool) {
            currentTool = tool;
            
            // Update UI
            document.querySelectorAll('[id^="tool-"]').forEach(btn => {
                btn.classList.remove('ring-2', 'ring-blue-500', 'bg-slate-700');
            });
            document.getElementById('tool-' + tool).classList.add('ring-2', 'ring-blue-500', 'bg-slate-700');
            document.getElementById('currentToolDisplay').textContent = toolNames[tool];
        }

        // Canvas drawing events
        canvas.addEventListener('mousedown', (e) => {
            if (!currentTool || !backgroundImage) return;
            isDrawing = true;
            const rect = canvas.getBoundingClientRect();
            startX = e.clientX - rect.left;
            startY = e.clientY - rect.top;
        });

        canvas.addEventListener('mousemove', (e) => {
            if (!isDrawing) return;
            const rect = canvas.getBoundingClientRect();
            const currentX = e.clientX - rect.left;
            const currentY = e.clientY - rect.top;
            
            redraw();
            drawPreview(startX, startY, currentX, currentY);
        });

        canvas.addEventListener('mouseup', (e) => {
            if (!isDrawing) return;
            isDrawing = false;
            const rect = canvas.getBoundingClientRect();
            const endX = e.clientX - rect.left;
            const endY = e.clientY - rect.top;
            
            markings.push({
                type: currentTool,
                x1: startX,
                y1: startY,
                x2: endX,
                y2: endY
            });
            
            redraw();
        });

        function drawPreview(x1, y1, x2, y2) {
            ctx.strokeStyle = toolColors[currentTool];
            ctx.lineWidth = 2;
            ctx.setLineDash([5, 5]);
            
            if (currentTool === 'entry' || currentTool === 'sl' || currentTool === 'tp' || currentTool === 'bos') {
                // Horizontal lines for levels
                ctx.beginPath();
                ctx.moveTo(0, y2);
                ctx.lineTo(canvas.width, y2);
                ctx.stroke();
            } else {
                // Boxes for zones
                ctx.strokeRect(x1, y1, x2 - x1, y2 - y1);
                ctx.fillStyle = toolColors[currentTool] + '20';
                ctx.fillRect(x1, y1, x2 - x1, y2 - y1);
            }
            ctx.setLineDash([]);
        }

        function redraw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            if (backgroundImage) {
                ctx.drawImage(backgroundImage, 0, 0, canvas.width, canvas.height);
            }
            
            markings.forEach(mark => {
                ctx.strokeStyle = toolColors[mark.type];
                ctx.fillStyle = toolColors[mark.type] + '30';
                ctx.lineWidth = 2;
                
                if (mark.type === 'entry' || mark.type === 'sl' || mark.type === 'tp' || mark.type === 'bos') {
                    ctx.beginPath();
                    ctx.moveTo(0, mark.y2);
                    ctx.lineTo(canvas.width, mark.y2);
                    ctx.stroke();
                    
                    // Label
                    ctx.fillStyle = toolColors[mark.type];
                    ctx.font = 'bold 12px Inter';
                    ctx.fillText(toolNames[mark.type], 10, mark.y2 - 5);
                } else {
                    ctx.fillRect(mark.x1, mark.y1, mark.x2 - mark.x1, mark.y2 - mark.y1);
                    ctx.strokeRect(mark.x1, mark.y1, mark.x2 - mark.x1, mark.y2 - mark.y1);
                    
                    // Label
                    ctx.fillStyle = '#fff';
                    ctx.font = 'bold 12px Inter';
                    ctx.fillText(toolNames[mark.type], mark.x1 + 5, mark.y1 - 5);
                }
            });
        }

        function clearCanvas() {
            markings = [];
            redraw();
            document.getElementById('analysisResults').innerHTML = '';
            document.getElementById('setupRating').textContent = '--';
            document.getElementById('ratingBar').style.width = '0%';
        }

        function analyzeMarkings() {
            const results = document.getElementById('analysisResults');
            results.innerHTML = '';
            
            // Count patterns
            const counts = {};
            markings.forEach(m => {
                counts[m.type] = (counts[m.type] || 0) + 1;
            });
            
            // Analysis logic
            let score = 0;
            let maxScore = 100;
            let analysis = [];
            
            // Check for Order Blocks
            if (counts['ob']) {
                score += 20;
                analysis.push({
                    title: '✓ Order Blocks Identified',
                    desc: `${counts['ob']} supply/demand zone(s) marked. Look for price to return to these levels for potential entries.`,
                    color: 'text-purple-400'
                });
            } else {
                analysis.push({
                    title: '⚠ No Order Blocks',
                    desc: 'Consider marking order blocks for institutional level analysis.',
                    color: 'text-yellow-400'
                });
            }
            
            // Check for FVG
            if (counts['fvg']) {
                score += 15;
                analysis.push({
                    title: '✓ Fair Value Gaps Found',
                    desc: `${counts['fvg']} imbalance zone(s). Price often returns to fill these gaps before continuing.`,
                    color: 'text-yellow-400'
                });
            }
            
            // Check for Liquidity
            if (counts['liquidity']) {
                score += 20;
                analysis.push({
                    title: '✓ Liquidity Pools Marked',
                    desc: 'Stop hunt levels identified. Wait for sweep + rejection before entering.',
                    color: 'text-red-400'
                });
            } else {
                analysis.push({
                    title: '⚠ No Liquidity Analysis',
                    desc: 'Marking liquidity pools helps identify where stops are clustered.',
                    color: 'text-yellow-400'
                });
            }
            
            // Check for BOS
            if (counts['bos']) {
                score += 20;
                analysis.push({
                    title: '✓ Structure Defined',
                    desc: 'Break of structure marked. Confirms trend direction change.',
                    color: 'text-blue-400'
                });
            }
            
            // Check for Entry/SL/TP
            if (counts['entry'] && counts['sl'] && counts['tp']) {
                score += 25;
                const rRatio = calculateRiskReward();
                analysis.push({
                    title: '✓ Complete Trade Plan',
                    desc: `Risk:Reward ratio approximately ${rRatio}:1. ${rRatio >= 2 ? 'Good R:R ratio!' : 'Consider better R:R setup.'}`,
                    color: 'text-emerald-400'
                });
            } else if (counts['entry'] || counts['sl'] || counts['tp']) {
                analysis.push({
                    title: '⚠ Incomplete Trade Plan',
                    desc: 'Mark entry, stop loss, AND take profit for complete analysis.',
                    color: 'text-yellow-400'
                });
            }
            
            // Render results
            analysis.forEach(item => {
                const div = document.createElement('div');
                div.className = 'p-3 bg-slate-800/50 rounded-lg border border-slate-700';
                div.innerHTML = `
                    <div class="font-bold text-sm ${item.color} mb-1">${item.title}</div>
                    <div class="text-xs text-slate-400">${item.desc}</div>
                `;
                results.appendChild(div);
            });
            
            // Calculate final rating
            const rating = Math.min(score, 100);
            let ratingText = '';
            if (rating >= 80) ratingText = 'A+ Setup';
            else if (rating >= 60) ratingText = 'B Good Setup';
            else if (rating >= 40) ratingText = 'C Average';
            else ratingText = 'D Needs Work';
            
            document.getElementById('setupRating').textContent = ratingText;
            document.getElementById('ratingBar').style.width = rating + '%';
        }

        function calculateRiskReward() {
            const entry = markings.find(m => m.type === 'entry');
            const sl = markings.find(m => m.type === 'sl');
            const tp = markings.find(m => m.type === 'tp');
            
            if (!entry || !sl || !tp) return 0;
            
            const risk = Math.abs(entry.y2 - sl.y2);
            const reward = Math.abs(tp.y2 - entry.y2);
            
            return reward / risk > 0 ? (reward / risk).toFixed(1) : 0;
        }

        function exportAnalysis() {
            const data = {
                timestamp: new Date().toISOString(),
                markings: markings,
                analysis: document.getElementById('analysisResults').innerText
            };
            
            const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `ict-analysis-${Date.now()}.json`;
            a.click();
        }

        function saveTemplate() {
            localStorage.setItem('ictTemplate', JSON.stringify(markings));
            alert('Template saved! You can load this marking pattern later.');
        }
    </script>
</body>
</html>
