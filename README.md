<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Computer Learning - Emergent Agent</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=SF+Mono&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: 'Inter', sans-serif; 
            background: linear-gradient(135deg, #000 0%, #1a0d2e 40%, #0f0f23 100%); 
            color: white; 
            line-height: 1.6;
            overflow-x: hidden;
        }
        .container { max-width: 1440px; margin: 0 auto; padding: 0 24px; }
        
        /* Hero Section */
        .hero { min-height: 100vh; display: flex; align-items: center; justify-content: space-between; gap: 4rem; padding: 0 24px; }
        .hero-text h1 { font-size: clamp(3.5rem, 8vw, 6rem); font-weight: 800; line-height: 1.1; background: linear-gradient(135deg, #ffffff 0%, #c0c0ff 50%, #a0a0ff 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; margin-bottom: 2rem; }
        .hero-text p { font-size: 1.25rem; opacity: 0.9; max-width: 500px; margin-bottom: 2.5rem; }
        .cta { background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 50%, #a855f7 100%); padding: 1.25rem 3rem; border: none; border-radius: 9999px; font-size: 1.125rem; font-weight: 600; cursor: pointer; box-shadow: 0 25px 50px -12px rgba(99, 102, 241, 0.5); transition: all 0.3s ease; }
        .cta:hover { transform: translateY(-4px); box-shadow: 0 35px 60px -12px rgba(99, 102, 241, 0.7); }
        
        .preview-panel { width: 520px; height: 650px; background: rgba(20, 20, 40, 0.8); backdrop-filter: blur(24px); border-radius: 24px; border: 1px solid rgba(255,255,255,0.12); padding: 32px; }
        .preview-header { display: flex; align-items: center; gap: 12px; margin-bottom: 24px; font-size: 1.1rem; font-weight: 600; color: #818cf8; }
        .preview-header::before { content: ''; width: 8px; height: 8px; background: #818cf8; border-radius: 50%; }
        .terminal { background: #0a0a0f; border-radius: 16px; padding: 24px; height: 500px; overflow: hidden; font-family: 'SF Mono', Monaco, monospace; font-size: 14px; line-height: 1.5; }
        .terminal-line { margin: 8px 0; opacity: 0; animation: fadeIn 0.6s ease-out forwards; }
        
        /* Features */
        .features-section, .gallery-section { padding: 120px 0; }
        .features-grid, .gallery-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 2rem; max-width: 1200px; margin: 0 auto; }
        .feature-card, .gallery-card { background: rgba(255,255,255,0.05); border-radius: 24px; padding: 2.5rem; backdrop-filter: blur(20px); border: 1px solid rgba(255,255,255,0.1); transition: all 0.4s ease; cursor: pointer; }
        .feature-card:hover, .gallery-card:hover { transform: translateY(-12px); box-shadow: 0 40px 80px rgba(0,0,0,0.5); }
        .feature-icon, .gallery-image { font-size: 4rem; margin-bottom: 1.5rem; display: flex; align-items: center; justify-content: center; height: 80px; }
        .section-title { text-align: center; font-size: 3.5rem; font-weight: 800; background: linear-gradient(135deg, #ffffff, #a0a0ff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 4rem; }
        
        /* Contact Section - YOUR NUMBER ADDED */
        .contact-section { 
            padding: 120px 0; 
            background: rgba(0,0,0,0.4);
            text-align: center;
        }
        .contact-card { 
            max-width: 600px; 
            margin: 0 auto; 
            background: rgba(255,255,255,0.08); 
            border-radius: 24px; 
            padding: 4rem 3rem; 
            backdrop-filter: blur(24px); 
            border: 1px solid rgba(255,255,255,0.15);
        }
        .phone-number { 
            font-size: 3rem; 
            font-weight: 800; 
            background: linear-gradient(135deg, #10b981, #34d399); 
            -webkit-background-clip: text; 
            -webkit-text-fill-color: transparent; 
            margin: 2rem 0;
            letter-spacing: 2px;
        }
        .whatsapp-btn { 
            background: #25D366; 
            color: white; 
            padding: 1rem 2.5rem; 
            border-radius: 50px; 
            font-size: 1.1rem; 
            font-weight: 600; 
            text-decoration: none; 
            display: inline-flex; 
            align-items: center; 
            gap: 0.5rem; 
            margin-top: 1.5rem;
            transition: all 0.3s;
        }
        .whatsapp-btn:hover { transform: scale(1.05); box-shadow: 0 15px 35px rgba(16, 185, 129, 0.4); }
        
        @keyframes fadeIn { to { opacity: 1; transform: translateX(0); } }
        @media (max-width: 768px) { .hero { flex-direction: column; text-align: center; } .preview-panel { width: 100%; height: 500px; } }
    </style>
</head>
<body>
    <!-- Hero -->
    <div class="container">
        <section class="hero">
            <div class="hero-text">
                <h1>Build AI Apps<br>that Actually Work</h1>
                <p>Computer Learning platform powered by Emergent Agent. Chat with AI agents that design, code, and deploy your app automatically.</p>
                <button class="cta" onclick="demo()">Start Building →</button>
            </div>
            <div class="preview-panel">
                <div class="preview-header">Live Preview</div>
                <div class="terminal" id="terminal">
                    <div class="terminal-line">$ emergent init computer-learning</div>
                    <div class="terminal-line">> Scanning requirements...</div>
                    <div class="terminal-line">> Frontend: React 19 + TailwindCSS</div>
                    <div class="terminal-line">> Backend: Node.js + Supabase</div>
                    <div class="terminal-line">> Deployment: Vercel + Edge Functions</div>
                    <div class="terminal-line">✓ Complete in 2:47</div>
                </div>
            </div>
        </section>
    </div>

    <!-- Features -->
    <section class="features-section">
        <div class="container">
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">🚀</div>
                    <h3>Full-Stack Automation</h3>
                    <p>AI agents handle frontend, backend, database, and deployment simultaneously.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">⚡</div>
                    <h3>Production Ready</h3>
                    <p>No templates. Real apps with auth, payments, and hosting included.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🧠</div>
                    <h3>Multi-Agent Teams</h3>
                    <p>Specialized agents collaborate: Frontend, Backend, QA, DevOps.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery -->
    <section class="gallery-section">
        <div class="container">
            <h2 class="section-title">Featured Projects</h2>
            <div class="gallery-grid">
                <div class="gallery-card">
                    <div class="gallery-image">📱</div>
                    <h3>E-Commerce Platform</h3>
                    <p>Full-stack shopping app with payments, cart, and admin dashboard.</p>
                </div>
                <div class="gallery-card">
                    <div class="gallery-image">💬</div>
                    <h3>AI Chat Assistant</h3>
                    <p>Custom GPT-powered chatbot with memory and file uploads.</p>
                </div>
                <div class="gallery-card">
                    <div class="gallery-image">📊</div>
                    <h3>Analytics Dashboard</h3>
                    <p>Real-time data visualization with charts and AI insights.</p>
                </div>
                <div class="gallery-card">
                    <div class="gallery-image">🎵</div>
                    <h3>Music Streaming App</h3>
                    <p>Spotify clone with playlists, search, and recommendations.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section - 9305066046 ADDED -->
    <section class="contact-section">
        <div class="container">
            <div class="contact-card">
                <h2 style="font-size: 2.5rem; margin-bottom: 1rem;">Get In Touch</h2>
                <p style="opacity: 0.9; margin-bottom: 2rem; font-size: 1.1rem;">Ready to build your AI app? Contact us now!</p>
                <div class="phone-number">9305066046</div>
                <a href="https://wa.me/919305066046" class="whatsapp-btn" target="_blank">
                    📱 WhatsApp करें
