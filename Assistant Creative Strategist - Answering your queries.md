# Vantage AI Agent - User Guide

Your AI-powered Ad Creative Strategist that helps you analyze ad performance, understand creative strategies, predict outcomes, and generate new ad concepts.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Ad Performance Analysis](#1-ad-performance-analysis)
3. [Creative Analysis](#2-creative-analysis)
4. [Ad Fatigue Detection](#3-ad-fatigue-detection)
5. [Performance Prediction](#4-performance-prediction)
6. [Ad Analysis & Feedback](#5-ad-analysis--feedback)
7. [Concept Generation](#6-concept-generation)
8. [Strategic Insights](#7-strategic-insights)
9. [Research Data](#8-research-data)
10. [Competitor Intelligence](#9-competitor-intelligence)
11. [Creative Diversity Analysis](#10-creative-diversity-analysis)
12. [Combined Use Cases](#11-combined-use-cases-multi-capability-queries)
13. [Tips for Better Results](#tips-for-better-results)

---

## Getting Started

Simply ask questions in natural language. The agent understands context and can handle follow-up questions. If you don't specify a time range, it defaults to the **last 30 days**.

**Basic examples:**
- "Hello, what can you help me with?"
- "What are my capabilities?"

---

## 1. Ad Performance Analysis

Analyze your ad metrics including spend, ROAS, CTR, CPC, conversions, impressions, and more.

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Total spend | "What's my total ad spend?" |
| Spend with time filter | "How much did I spend last week?" |
| ROAS analysis | "What's my average ROAS this month?" |
| Top performers | "Show me my top 5 ads by ROAS" |
| Worst performers | "Which ads have the lowest ROAS?" |
| Specific metrics | "What's my CTR and CPC for the last 30 days?" |
| Conversions | "How many purchases did I get last month?" |
| Daily trends | "Show me daily spend trend for the last 2 weeks" |
| Campaign-level | "What's the spend by campaign?" |
| Ad set analysis | "Which ad sets are performing best?" |
| Funnel metrics | "What's my landing page view to purchase rate?" |

### Example Queries

```
"What's my total spend?"
"Show me my top 10 ads by ROAS last month"
"Which campaigns have spend above $<AMOUNT>?"
"What's my cost per purchase?"
"Give me a breakdown of spend by ad set"
"What's my conversion rate from click to purchase?"
"Show me ads with ROAS above <VALUE>"
"Which ads have the most impressions but low CTR?"
```

---

## 2. Creative Analysis

Understand what creative elements you're using and how they perform. Analyze video/image attributes, formats, hooks, emotions, pacing, and more.

### Available Creative Attributes

| Category | Options |
|----------|---------|
| Media Type | Image, Video |
| Ad Type | Image, Video, Carousel, DCO, DPA |
| Awareness Level | Problem Unaware, Problem Aware, Solution Aware, Product Aware, Most Aware |
| Emotion | Excitement, Happiness, Trust, Fear, FOMO, Curiosity, Inspiration, Confidence, etc. |
| Production Quality | LoFi, HiFi, Hybrid |
| Video Actor | UGC, Influencer, Expert/Authority, Professional Talent, Non-Person, etc. |
| Video Format | Testimonials, Before/After, Product Demo, How-To, Problem/Solution, etc. |
| Pacing | Super Fast, Fast, Medium, Slow |
| Aspect Ratio | 9:16, 4:5, 1:1, 16:9 |

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Creative breakdown | "What types of creatives am I running?" |
| Format distribution | "How many video vs image ads do I have?" |
| Attribute analysis | "What emotions are used in my ads?" |
| UGC analysis | "Show me all UGC videos" |
| Awareness targeting | "What awareness levels am I targeting?" |
| Hook analysis | "What visual hooks am I using?" |

### Example Queries

```
"Show me all my video ads"
"What ad formats am I using?"
"List all UGC creatives"
"Which ads use testimonial format?"
"Show me ads targeting problem-aware audience"
"What emotions are in my best performing ads?"
"How many LoFi vs HiFi ads do I have?"
```

---

## 3. Ad Fatigue Detection

Identify ads that are losing effectiveness over time due to audience saturation or creative wear-out.

### Fatigue Score Interpretation

| Score | Status | Action |
|-------|--------|--------|
| 0-30 | Healthy | Continue running, monitor weekly |
| 31-50 | Early Warning | Prepare creative refresh, test new variations |
| 51-70 | Moderate Fatigue | Launch refreshed creatives soon |
| 71-100 | Severe Fatigue | Consider pausing or replacing |

**Note:** High-performing ads (e.g., ROAS > 3x) receive adjusted fatigue scores. An ad with excellent current performance won't be flagged as severely fatigued even if showing decline trends.

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Fatigued ads | "Which ads are showing fatigue?" |
| High-spend fatigue | "Are any of my high-spend ads fatigued?" |
| Specific metric fatigue | "Check ROAS fatigue on my ads" |
| Campaign-level fatigue | "Which campaigns have fatigued creatives?" |

### Example Queries

```
"Which ads are fatigued?"
"Show me fatigued ads with spend above $<AMOUNT>"
"Are my top performing ads showing signs of fatigue?"
"Which ads should I consider pausing?"
"What's the fatigue status of my video ads?"
```

---

## 4. Performance Prediction

Predict how well an ad will perform before you run it. Works with both media URLs and creative concepts.

### What You Can Predict

| Input Type | Description |
|------------|-------------|
| Media URL | Upload or provide a link to your ad creative |
| Creative Concept | Describe the creative attributes |

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Predict from URL | "Will this ad work? <URL>" |
| Predict format | "What would be the predicted ROAS for UGC videos?" |
| Compare formats | "Predict performance of testimonial vs product demo format" |
| Specific combination | "Predict ROAS for a video targeting <PERSONA> with before/after format" |

### Example Queries

```
"Will this ad work? <MEDIA_URL>"
"Predict performance of this creative: <MEDIA_URL>"
"What ROAS can I expect from UGC format?"
"Predict performance for a video ad targeting <PERSONA>"
"What would a testimonial video perform like?"
```

---

## 5. Ad Analysis & Feedback

Get detailed analysis of your ads including strengths, weaknesses, and actionable recommendations.

### Analysis Output

| Component | Description |
|-----------|-------------|
| Predicted ROAS | Expected performance with benchmark comparison |
| Strengths | What's working well in the creative |
| Weaknesses | Areas of concern |
| Recommendations | Prioritized action items with expected impact |
| Verdict | SCALE, TEST, PAUSE, or KILL |

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Analyze new creative | "Analyze this ad: <URL>" |
| Get feedback | "Give me feedback on this creative" |
| Improve ad | "How can I improve this ad? <URL>" |
| Why it works | "Why is my best performing ad working?" |
| Analyze existing | "Analyze my top performing ad and tell me why it works" |

### Example Queries

```
"Analyze this ad and suggest improvements: <MEDIA_URL>"
"Give me feedback on this creative: <MEDIA_URL>"
"What can I improve in this ad?"
"Why isn't my ad performing well?"
"Analyze my best performing ad and tell me why it works"
"What are the strengths and weaknesses of this concept?"
```

---

## 6. Concept Generation

Generate new ad concepts tailored to your brand, optimized for both diversity and performance.

### Concept Output Includes

- Creative brief with hook, angle, and format
- Target persona and awareness level
- Video/image specifications
- Visual and copy hook descriptions
- Predicted performance
- Rationale based on your brand's data

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Generate concepts | "Generate 3 video ad concepts" |
| Target persona | "Create ad ideas for <PERSONA>" |
| Specific format | "Make me 2 UGC concepts" |
| Platform-specific | "Generate concepts for Instagram Stories" |
| Product launch | "Create concepts for my new product launch" |

### Example Queries

```
"Generate 3 video ad concepts"
"Create 5 ad ideas for <PERSONA>"
"Make me UGC concepts with before/after format"
"Generate image ad ideas for Instagram"
"Create concepts targeting <AWARENESS_LEVEL> audience"
"Give me 4 ad concepts for <OCCASION/EVENT>"
```

---

## 7. Strategic Insights

Access pre-computed insights about what's working, what to test next, and strategic recommendations.

### Available Insight Types

| Insight Type | What It Tells You |
|--------------|-------------------|
| What's Working | Top performing elements with ROAS data |
| What to Test | Untested personas, angles, formats |
| Saturated Elements | Over-used elements that may be fatiguing |
| Benchmarks | Performance benchmarks for your brand |
| Creative Learnings | Patterns in hooks, formats, and winning combinations |
| Review Insights | Emotional themes and untapped angles from reviews |
| Reddit Insights | Pain points and desire language from discussions |

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| What to test | "What should I test next?" |
| Working elements | "What's working best for me?" |
| Untested options | "What personas have I never tested?" |
| Overused elements | "What elements are overused/saturated?" |
| Benchmarks | "What are my performance benchmarks?" |
| Recommendations | "Give me creative recommendations" |

### Example Queries

```
"What should I test next?"
"What personas have I never targeted?"
"What ad angles am I not using?"
"Which creative elements are saturated?"
"What's my ROAS benchmark?"
"What visual hooks are working best?"
"What untapped angles are in customer reviews?"
"What pain points do people discuss on Reddit?"
```

---

## 8. Research Data

Access your brand's research data including personas, ad angles, product info, reviews, and community insights.

### Research Categories

| Category | Description |
|----------|-------------|
| Ad Angles | Messaging strategies (testimonials, FOMO, benefits, etc.) |
| Personas | Target audience profiles with demographics and motivations |
| Brand Info | Mission, values, voice, positioning |
| Copy Hooks | Headline templates and copywriting patterns |
| Visual Hooks | Visual opening techniques and attention-grabbers |
| Visual Elements | Props, backgrounds, and visual components |
| Product Info | Benefits, ingredients, pricing, FAQs |
| Customer Reviews | Feedback and testimonials |
| Reddit Discussions | Community insights and discussions |

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Personas | "Who are my target personas?" |
| Ad angles | "What ad angles do I have for <CATEGORY>?" |
| Brand info | "What's my brand mission?" |
| Copy hooks | "Show me my copy hooks" |
| Visual hooks | "What visual hooks work for my brand?" |
| Product details | "What are my product benefits?" |
| Reviews | "What do customers say about my product?" |
| Reddit insights | "What are people saying on Reddit?" |

### Example Queries

```
"Who are my target customers?"
"What personas should I target?"
"Show me testimonial ad angles"
"What's my brand positioning?"
"Give me 5 copy hook examples"
"What visual hooks are available?"
"What are my product's key benefits?"
"What do reviews say about <TOPIC>?"
"What pain points do people mention on Reddit?"
```

---

## 9. Competitor Intelligence

Discover competitor brands and analyze their creative strategies.

### What You Can Discover

| Analysis Type | Description |
|---------------|-------------|
| Competitor Brands | Find brands in your niche or category |
| Creative Strategies | What formats, hooks, and angles competitors use |
| Working Creatives | Ads running longest (proxy for effectiveness) |
| Copy Hooks | Headlines and copy patterns competitors use |
| Visual Hooks | Visual techniques competitors employ |

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Find competitors | "Show me brands in the <NICHE> space" |
| Competitor list | "Who are my competitors?" |
| Creative analysis | "What creatives are <COMPETITOR> running?" |
| Working ads | "What's working for competitors?" |
| Copy analysis | "What copy hooks do competitors use?" |
| Format analysis | "What ad formats are competitors using?" |

### Example Queries

```
"Show me brands in the <NICHE> niche"
"Find beauty brand competitors"
"What creatives is <COMPETITOR_DOMAIN> running?"
"What ad formats are working for competitors?"
"Show me competitor copy hooks"
"What visual hooks do competitors use?"
"Which competitor ads have been running longest?"
"Analyze competitor creative strategies"
```

---

## 10. Creative Diversity Analysis

Evaluate how well you're testing different creative variations across dimensions.

### Diversity Dimensions

| Dimension | What It Measures |
|-----------|------------------|
| Awareness Levels | Coverage across funnel stages |
| Emotions | Variety of emotional appeals |
| Formats | Mix of video formats and styles |
| Actors | Diversity in talent types (UGC, influencer, etc.) |
| Personas | Coverage of target audience segments |
| Ad Angles | Variety in messaging approaches |

### What You Can Ask

| Use Case | Example Query |
|----------|---------------|
| Overall diversity | "What's my creative diversity score?" |
| Specific dimension | "How diverse are my emotions?" |
| Gaps | "What am I not testing?" |
| Recommendations | "Where should I add more variety?" |

### Example Queries

```
"What's my creative diversity score?"
"Am I testing enough different emotions?"
"What formats am I missing?"
"How diverse is my persona targeting?"
"Where do I need more creative variety?"
"What awareness levels am I under-testing?"
```

---

## 11. Combined Use Cases (Multi-Capability Queries)

The agent can combine multiple capabilities to answer complex questions.

### Performance + Creative Analysis

| Use Case | Example Query |
|----------|---------------|
| Best format by performance | "What ad format has the best ROAS?" |
| Emotion performance | "Which emotion performs best?" |
| UGC performance | "What's the ROAS for UGC videos?" |
| Actor comparison | "Compare performance of UGC vs Influencer ads" |

**Example Queries:**
```
"Which awareness level has the highest conversion rate?"
"What video format has the best CTR?"
"Compare ROAS of video vs image ads"
"What emotion works best for my brand?"
"Show me top 5 UGC ads by spend"
"Which production quality (LoFi/HiFi) performs better?"
```

### Performance + Fatigue Detection

| Use Case | Example Query |
|----------|---------------|
| High-spend fatigue | "Are my highest spending ads fatigued?" |
| Performer fatigue | "Check fatigue on my top 10 ads" |

**Example Queries:**
```
"Show me fatigued ads with high spend"
"Are any of my top performers showing fatigue?"
"Which high-ROAS ads need creative refresh?"
```

### Performance + Analysis + Recommendations

| Use Case | Example Query |
|----------|---------------|
| Why it works | "Analyze my best ad and tell me why it works" |
| Improvement suggestions | "What can I improve in my top performer?" |

**Example Queries:**
```
"Analyze my best performing ad and explain why it works"
"Why is my top ad successful?"
"What should I keep doing based on my best ads?"
```

### Research + Concept Generation

| Use Case | Example Query |
|----------|---------------|
| Persona-based concepts | "Generate concepts for my top persona" |
| Angle-based concepts | "Create ads using testimonial angles" |

**Example Queries:**
```
"Generate video concepts for <PERSONA>"
"Create ad ideas using my top performing ad angles"
"Make concepts based on customer review themes"
```

### Competitor + Strategic Insights

| Use Case | Example Query |
|----------|---------------|
| Competitive gaps | "What are competitors doing that I'm not?" |
| Inspiration | "What competitor strategies should I try?" |

**Example Queries:**
```
"What formats are competitors using that I haven't tried?"
"Show me competitor hooks I could adapt"
"What can I learn from competitor strategies?"
```

### Full Workflow Examples

**Example 1: Complete Performance Review**
```
1. "What's my overall ad performance this month?"
2. "Which ads are my top 5 performers?"
3. "Are any of them showing fatigue?"
4. "Analyze my best ad and tell me why it works"
5. "Generate 3 new concepts based on what's working"
```

**Example 2: Creative Strategy Refresh**
```
1. "What creative elements are saturated?"
2. "What personas have I never tested?"
3. "What are competitors doing differently?"
4. "Generate 5 concepts targeting untested personas"
```

**Example 3: Performance Deep Dive**
```
1. "What's my ROAS by ad format?"
2. "Which emotion performs best?"
3. "Show me top UGC ads"
4. "Why are UGC ads working well?"
5. "Create more UGC concepts"
```

---

## Tips for Better Results

### Be Specific with Time Ranges
- "Last 7 days" / "Last week"
- "Last 30 days" / "Last month"
- "This quarter" / "Q1 2024"
- "January to March"

### Use Numbers When Needed
- "Top 5 ads" instead of "top ads"
- "Show me 10 personas" instead of "show me personas"

### Follow-Up Questions Work Great
The agent remembers context:
```
"What's my total spend this month?"
→ "Out of that, how much was on videos?"
→ "And what about image ads?"
→ "Which video ad had the highest ROAS?"
```

### Combine Metrics and Attributes
```
"Show me UGC videos with ROAS above <VALUE>"
"Which testimonial ads have the most spend?"
"Best performing emotion for video ads"
```

### Ask for Explanations
```
"Why is this ad performing well?"
"What makes my top ads successful?"
"Explain the fatigue score"
```

---

## Quick Reference Card

| Want To... | Ask... |
|------------|--------|
| Check overall performance | "What's my ad performance summary?" |
| Find top ads | "Show me my top 5 ads by ROAS" |
| Check for fatigue | "Which ads are fatigued?" |
| Predict new creative | "Will this work? <URL>" |
| Get feedback | "Analyze this ad: <URL>" |
| Generate new ideas | "Generate 3 video concepts" |
| Find what to test | "What should I test next?" |
| Check competitors | "Show me competitor brands in <NICHE>" |
| Access research | "What are my target personas?" |
| Check diversity | "What's my creative diversity score?" |

---

*This guide covers the main capabilities. Feel free to ask questions in your own words - the agent understands natural language and context!*
