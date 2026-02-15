# Learning-Roadmap
I've created a realistic, actionable 5-month plan that takes you from zero to job-ready.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>n8n AI Automation Learning Roadmap</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #FA709A 0%, #FEE140 100%);
            padding: 20px;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1100px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            padding: 40px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }
        
        .header {
            text-align: center;
            margin-bottom: 40px;
            padding-bottom: 25px;
            border-bottom: 4px solid #FA709A;
        }
        
        .header h1 {
            font-size: 2.8em;
            background: linear-gradient(135deg, #FA709A 0%, #FEE140 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }
        
        .header p {
            font-size: 1.2em;
            color: #666;
        }
        
        .timeline-banner {
            background: linear-gradient(135deg, #FA709A 0%, #FEE140 100%);
            color: white;
            padding: 25px;
            border-radius: 12px;
            text-align: center;
            margin-bottom: 35px;
            font-size: 1.1em;
            font-weight: 600;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .intro-section {
            background: #fff3e0;
            border-left: 5px solid #ff9800;
            padding: 25px;
            margin-bottom: 35px;
            border-radius: 8px;
        }
        
        .intro-title {
            font-size: 1.5em;
            font-weight: 700;
            color: #e65100;
            margin-bottom: 15px;
        }
        
        .intro-text {
            font-size: 1.05em;
            line-height: 1.7;
            margin-bottom: 12px;
        }
        
        .week-section {
            margin-bottom: 40px;
            border-left: 4px solid #FA709A;
            padding-left: 25px;
        }
        
        .week-header {
            background: linear-gradient(135deg, #FA709A 0%, #FEE140 100%);
            color: white;
            padding: 20px 25px;
            border-radius: 10px;
            margin-bottom: 20px;
            margin-left: -29px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }
        
        .week-title {
            font-size: 1.9em;
            font-weight: 700;
            margin-bottom: 8px;
        }
        
        .week-duration {
            font-size: 1em;
            opacity: 0.95;
        }
        
        .project-card {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 10px;
            margin-bottom: 20px;
            border: 2px solid #e9ecef;
            transition: all 0.3s ease;
        }
        
        .project-card:hover {
            border-color: #FA709A;
            box-shadow: 0 5px 20px rgba(250, 112, 154, 0.2);
        }
        
        .project-title {
            font-size: 1.5em;
            font-weight: 700;
            color: #FA709A;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .project-icon {
            font-size: 1.3em;
        }
        
        .project-description {
            font-size: 1em;
            margin-bottom: 15px;
            color: #555;
            line-height: 1.6;
        }
        
        .project-steps {
            list-style: none;
            padding-left: 0;
        }
        
        .project-steps li {
            padding: 10px 0;
            padding-left: 35px;
            position: relative;
            font-size: 0.95em;
            border-left: 2px solid #dee2e6;
            margin-left: 10px;
        }
        
        .project-steps li:before {
            content: "→";
            position: absolute;
            left: -12px;
            background: #FA709A;
            color: white;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9em;
            font-weight: bold;
        }
        
        .tech-stack {
            background: #e3f2fd;
            padding: 12px 18px;
            border-radius: 6px;
            margin-top: 15px;
            font-size: 0.9em;
        }
        
        .tech-stack strong {
            color: #1976D2;
        }
        
        .difficulty {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 0.8em;
            font-weight: 600;
            margin-top: 10px;
        }
        
        .easy {
            background: #c8e6c9;
            color: #2e7d32;
        }
        
        .medium {
            background: #fff9c4;
            color: #f57f17;
        }
        
        .advanced {
            background: #ffccbc;
            color: #d84315;
        }
        
        .pro-tip {
            background: #fff3cd;
            border-left: 4px solid #ffc107;
            padding: 20px;
            margin: 20px 0;
            border-radius: 8px;
        }
        
        .pro-tip-title {
            font-weight: 700;
            color: #ff6f00;
            margin-bottom: 10px;
            font-size: 1.1em;
        }
        
        .resources-box {
            background: #e8f5e9;
            border-left: 4px solid #4caf50;
            padding: 20px;
            margin: 20px 0;
            border-radius: 8px;
        }
        
        .resources-title {
            font-weight: 700;
            color: #2e7d32;
            margin-bottom: 12px;
            font-size: 1.2em;
        }
        
        .resource-item {
            padding: 8px 0;
            font-size: 0.95em;
        }
        
        .milestone {
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            color: white;
            padding: 25px;
            border-radius: 12px;
            margin: 25px 0;
            text-align: center;
            font-weight: 700;
            font-size: 1.3em;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .portfolio-section {
            background: #f3e5f5;
            padding: 30px;
            border-radius: 12px;
            margin-top: 35px;
        }
        
        .portfolio-title {
            font-size: 1.8em;
            font-weight: 700;
            color: #6a1b9a;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .portfolio-item {
            background: white;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 15px;
            border-left: 4px solid #9c27b0;
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 25px;
            }
            
            .header h1 {
                font-size: 2em;
            }
            
            .week-title {
                font-size: 1.5em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🚀 n8n AI Automation Mastery</h1>
            <p>Build Real AI Projects That Impress Employers</p>
        </div>
        
        <div class="timeline-banner">
            📅 Start: After Month 1 Python | ⏱️ Duration: 6-8 Weeks | 🎯 Result: 6 Portfolio Projects
        </div>

        <div class="intro-section">
            <div class="intro-title">🎯 Why This Strategy Works</div>
            <p class="intro-text">
                <strong>You're doing this RIGHT:</strong> Learning Python basics first means you'll understand n8n's logic flow immediately. When n8n's visual interface isn't enough, you can write custom Python code nodes. This combination makes you more powerful than people who only know one or the other.
            </p>
            <p class="intro-text">
                <strong>By Week 8:</strong> You'll have 6 working automation projects on your portfolio that solve real problems. Employers LOVE seeing automation skills because it proves you can save companies time and money.
            </p>
            <p class="intro-text">
                <strong>The Plan:</strong> Start simple, build progressively, end with impressive AI-powered workflows that showcase your abilities.
            </p>
        </div>

        <!-- WEEK 1-2 -->
        <div class="week-section">
            <div class="week-header">
                <div class="week-title">Week 1-2: n8n Fundamentals</div>
                <div class="week-duration">Setup, Basics, First Automations</div>
            </div>
            
            <div class="project-card">
                <div class="project-title">
                    <span class="project-icon">📧</span>
                    Project 1: Email Notification System
                </div>
                <div class="project-description">
                    Build an automated system that monitors a data source (RSS feed, website, API) and sends you email notifications when something changes or meets your criteria.
                </div>
                <ul class="project-steps">
                    <li><strong>Setup:</strong> Install n8n (cloud free tier or self-hosted)</li>
                    <li><strong>Learn:</strong> Triggers, nodes, connections, executions</li>
                    <li><strong>Build:</strong> RSS Feed → Filter → Gmail node</li>
                    <li><strong>Enhance:</strong> Add conditions, formatting, scheduling</li>
                </ul>
                <div class="tech-stack">
                    <strong>Nodes Used:</strong> RSS Feed Read, IF, Gmail, Schedule Trigger
                </div>
                <span class="difficulty easy">EASY</span>
            </div>
            
            <div class="project-card">
                <div class="project-title">
                    <span class="project-icon">📊</span>
                    Project 2: Personal Productivity Dashboard
                </div>
                <div class="project-description">
                    Collect your daily productivity data (tasks completed, time spent, goals) and automatically generate a daily summary report sent to your email or saved to a spreadsheet.
                </div>
                <ul class="project-steps">
                    <li><strong>Input:</strong> Manual webhook trigger or schedule</li>
                    <li><strong>Process:</strong> Fetch data from multiple sources (Notion, Google Tasks, etc.)</li>
                    <li><strong>Transform:</strong> Format and calculate statistics</li>
                    <li><strong>Output:</strong> Send formatted report or update Google Sheets</li>
                </ul>
                <div class="tech-stack">
                    <strong>Nodes Used:</strong> Webhook, HTTP Request, Google Sheets, Function/Code
                </div>
                <span class="difficulty easy">EASY</span>
            </div>
            
            <div class="resources-box">
                <div class="resources-title">📚 Learning Resources - Week 1-2</div>
                <div class="resource-item">• <strong>n8n Official Documentation</strong> - Start here: docs.n8n.io</div>
                <div class="resource-item">• <strong>n8n YouTube Channel</strong> - Workflow tutorials and examples</div>
                <div class="resource-item">• <strong>n8n Community Forum</strong> - forum.n8n.io (ask questions!)</div>
                <div class="resource-item">• <strong>Free n8n Cloud Account</strong> - Start with 2,500 workflow executions/month</div>
            </div>
        </div>

        <!-- WEEK 3-4 -->
        <div class="week-section">
            <div class="week-header">
                <div class="week-title">Week 3-4: AI Integration Projects</div>
                <div class="week-duration">Connect ChatGPT, Claude, OpenAI APIs</div>
            </div>
            
            <div class="project-card">
                <div class="project-title">
                    <span class="project-icon">🤖</span>
                    Project 3: AI Email Assistant
                </div>
                <div class="project-description">
                    Automatically process incoming emails, use AI to categorize them, generate smart responses, and either send replies automatically or draft them for your review.
                </div>
                <ul class="project-steps">
                    <li><strong>Trigger:</strong> Gmail trigger on new emails</li>
                    <li><strong>AI Processing:</strong> Send email content to OpenAI/ChatGPT API</li>
                    <li><strong>Prompt:</strong> "Categorize this email and suggest a response"</li>
                    <li><strong>Decision:</strong> Auto-reply to simple emails, flag complex ones</li>
                    <li><strong>Action:</strong> Send response or save draft</li>
                </ul>
                <div class="tech-stack">
                    <strong>Nodes Used:</strong> Gmail Trigger, OpenAI, IF/Switch, Gmail Send, Code
                </div>
                <span class="difficulty medium">MEDIUM</span>
            </div>
            
            <div class="project-card">
                <div class="project-title">
                    <span class="project-icon">💬</span>
                    Project 4: AI Career Assistant Chatbot
                </div>
                <div class="project-description">
                    Build your vision! A chatbot that helps with career advice, job searching, resume tips, interview prep using AI. Accessible via webhook or messaging platform.
                </div>
                <ul class="project-steps">
                    <li><strong>Setup:</strong> Webhook trigger for user input</li>
                    <li><strong>Context:</strong> Store conversation history (memory)</li>
                    <li><strong>AI Brain:</strong> ChatGPT/Claude with career-focused system prompt</li>
                    <li><strong>Enhance:</strong> Add job search APIs (LinkedIn, Indeed)</li>
                    <li><strong>Interface:</strong> Simple HTML form or Telegram/Discord bot</li>
                </ul>
                <div class="tech-stack">
                    <strong>Nodes Used:</strong> Webhook, OpenAI/Claude, HTTP Request, Code, Redis (optional memory)
                </div>
                <span class="difficulty medium">MEDIUM</span>
                
                <div class="pro-tip">
                    <div class="pro-tip-title">💡 Portfolio Power Move:</div>
                    This project IS your unique value proposition! Build it well, document it thoroughly, and show it in every job application. "I built an AI assistant that helps with career development" is a KILLER portfolio piece.
                </div>
            </div>
        </div>

        <!-- WEEK 5-6 -->
        <div class="week-section">
            <div class="week-header">
                <div class="week-title">Week 5-6: Advanced Automation</div>
                <div class="week-duration">Data Processing, Social Media, Job Applications</div>
            </div>
            
            <div class="project-card">
                <div class="project-title">
                    <span class="project-icon">🎯</span>
                    Project 5: Job Application Automation System
                </div>
                <div class="project-description">
                    Automate your job search! Scrape job boards, filter by criteria, generate customized cover letters with AI, organize in spreadsheet, and send applications (or prepare them for review).
                </div>
                <ul class="project-steps">
                    <li><strong>Scrape:</strong> Job boards API or web scraping (LinkedIn, Indeed, etc.)</li>
                    <li><strong>Filter:</strong> Match keywords, location, salary, requirements</li>
                    <li><strong>AI Generation:</strong> Use job description + your CV to generate custom cover letter</li>
                    <li><strong>Organize:</strong> Save to Google Sheets with application status tracker</li>
                    <li><strong>Apply:</strong> Auto-fill forms or prepare application package</li>
                </ul>
                <div class="tech-stack">
                    <strong>Nodes Used:</strong> HTTP Request, HTML Extract, OpenAI, Google Sheets, Code, Schedule
                </div>
                <span class="difficulty advanced">ADVANCED</span>
                
                <div class="pro-tip">
                    <div class="pro-tip-title">🔥 This Project Will GET YOU HIRED:</div>
                    When you tell an employer "I automated my job search process and it helped me find YOUR company," they immediately see: (1) You solve problems creatively, (2) You can automate tasks, (3) You're resourceful. This is a game-changer!
                </div>
            </div>
            
            <div class="project-card">
                <div class="project-title">
                    <span class="project-icon">📱</span>
                    Project 6: Social Media Content Manager
                </div>
                <div class="project-description">
                    Automate your LinkedIn/Twitter presence! Generate AI content ideas, schedule posts, monitor engagement, and respond to comments automatically to build your professional brand.
                </div>
                <ul class="project-steps">
                    <li><strong>Content Generation:</strong> AI creates posts about AI/ML topics</li>
                    <li><strong>Schedule:</strong> Queue posts for optimal times</li>
                    <li><strong>Post:</strong> Auto-publish to LinkedIn/Twitter</li>
                    <li><strong>Monitor:</strong> Track engagement (likes, comments, shares)</li>
                    <li><strong>Respond:</strong> AI generates replies to comments</li>
                </ul>
                <div class="tech-stack">
                    <strong>Nodes Used:</strong> OpenAI, LinkedIn, Twitter, Schedule, Google Sheets, Webhook
                </div>
                <span class="difficulty advanced">ADVANCED</span>
            </div>
        </div>

        <div class="milestone">
            🎉 MILESTONE: 6 Working Automation Projects Ready for Portfolio!
        </div>

        <!-- WEEK 7-8 -->
        <div class="week-section">
            <div class="week-header">
                <div class="week-title">Week 7-8: Polish & Documentation</div>
                <div class="week-duration">Make Projects Portfolio-Ready</div>
            </div>
            
            <div class="project-card">
                <div class="project-title">
                    <span class="project-icon">📝</span>
                    Make Each Project Showcase-Worthy
                </div>
                <ul class="project-steps">
                    <li><strong>Documentation:</strong> Write detailed README for each workflow</li>
                    <li><strong>Screenshots:</strong> Capture workflow diagrams, show before/after</li>
                    <li><strong>Demo Videos:</strong> Record 2-min videos showing workflows in action</li>
                    <li><strong>GitHub:</strong> Export workflows as JSON, upload with documentation</li>
                    <li><strong>Blog Post:</strong> Write about your learning journey and projects</li>
                    <li><strong>LinkedIn:</strong> Post about each project individually with visuals</li>
                </ul>
                
                <div class="pro-tip">
                    <div class="pro-tip-title">💡 Documentation = Your Marketing:</div>
                    Good documentation shows employers you can communicate technical concepts clearly. It's not just about the code working—it's about showing you can explain it. This skill is RARE and VALUABLE!
                </div>
            </div>
        </div>

        <!-- PORTFOLIO SECTION -->
        <div class="portfolio-section">
            <div class="portfolio-title">🏆 Your Final Portfolio - What Employers See</div>
            
            <div class="portfolio-item">
                <strong>Project 1: Email Notification System</strong><br>
                Shows: Workflow basics, triggers, data routing<br>
                Value: Time-saving automation fundamentals
            </div>
            
            <div class="portfolio-item">
                <strong>Project 2: Productivity Dashboard</strong><br>
                Shows: Data aggregation, multiple sources, reporting<br>
                Value: Personal productivity optimization
            </div>
            
            <div class="portfolio-item">
                <strong>Project 3: AI Email Assistant</strong><br>
                Shows: AI integration, intelligent automation, decision-making<br>
                Value: Enterprise-level communication automation
            </div>
            
            <div class="portfolio-item">
                <strong>Project 4: AI Career Assistant</strong><br>
                Shows: Chatbot development, conversational AI, your unique vision<br>
                Value: YOUR SIGNATURE PROJECT - demonstrates innovation
            </div>
            
            <div class="portfolio-item">
                <strong>Project 5: Job Application Automation</strong><br>
                Shows: Web scraping, complex workflows, practical problem-solving<br>
                Value: Proves you can automate complex business processes
            </div>
            
            <div class="portfolio-item">
                <strong>Project 6: Social Media Manager</strong><br>
                Shows: Content generation, scheduling, brand building<br>
                Value: Marketing automation + AI content creation
            </div>
        </div>

        <!-- INTEGRATION SECTION -->
        <div class="resources-box" style="margin-top: 30px;">
            <div class="resources-title">🔗 How This Integrates with Your Python Learning</div>
            <div class="resource-item"><strong>Python Month 2:</strong> While learning Pandas/NumPy, use them in n8n Code nodes for data processing</div>
            <div class="resource-item"><strong>Python Month 3:</strong> Your NLP learning enhances your n8n chatbots with custom text processing</div>
            <div class="resource-item"><strong>Python Month 4:</strong> Combine n8n workflows with Python scripts hosted on cloud platforms</div>
            <div class="resource-item"><strong>Python Month 5:</strong> Build advanced n8n workflows that trigger your Python ML models</div>
        </div>

        <div class="pro-tip" style="margin-top: 30px;">
            <div class="pro-tip-title">🎯 Your Competitive Advantage:</div>
            <strong>Most people only know ONE:</strong> Either visual automation (n8n) OR coding (Python). You'll know BOTH. This makes you incredibly valuable because you can build automations fast (n8n) AND customize them deeply (Python). Companies pay premium for this combination!
        </div>

        <div class="milestone" style="margin-top: 30px;">
            🚀 After 8 Weeks: You'll have automation skills that most people take years to develop!
        </div>
    </div>
</body>
</html>

