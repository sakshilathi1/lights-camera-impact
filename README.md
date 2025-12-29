# 🎬 Lights! Camera! Impact!

An interactive **scrollytelling data visualization project** exploring cultural trends in cinema with a special focus on **horror films**. Built with **D3.js**, this project combines multiple datasets to reveal how violence, gender roles, audience sentiments, censorship, and genre popularity have evolved across decades of film history.

## 🚀 Features

- 📈 **12 interactive D3.js visualizations** in a horror-themed design  
- 🔪 **Kill counts & jump scares** analyzed across movies and genres  
- 👩‍🎤 **Gender representation** via Bechdel Test & dialogue distribution  
- 💰 **Box office vs IMDb ratings** for popularity insights  
- 🌍 **Censorship trends** across countries  
- 🎭 **Timeline of iconic films** shaping cultural impact  
- 💀 **Innovative visuals** like bleeding kill count charts, radial skull glyphs, and circular cinematic timelines  

## 🖥️ How to Run

This project requires a local server to load the D3.js visualizations properly.

### Option 1: Python (Recommended)

```bash
# Clone the repository
git clone https://github.com/sakshilathi1/lights-camera-impact.git
cd lights-camera-impact

# Start local server
python3 -m http.server 8000
```

Then open **http://localhost:8000** in your browser.

### Option 2: VS Code Live Server

1. Open the project folder in VS Code
2. Install the "Live Server" extension
3. Right-click `index.html` → "Open with Live Server"

### Option 3: Node.js

```bash
npx serve .
```

> ⚠️ **Note**: Opening `index.html` directly in a browser won't work due to CORS restrictions on local files.

## 📊 Datasets

- **DeadMeat Kill Count** – scraped from DeadMeat YouTube channel  
- **Movies Dataset (Kaggle)** – 45,000+ films with genres, release dates, ratings, etc.  
- **On-Screen Kill Counts (Figshare)** – deaths across multiple genres  
- **Jump Scare Dataset** – from *Where's The Jump*  
- **Bechdel Test Dataset (Kaggle)** – gender representation in films  
- **Cornell Movie-Dialogue Corpus** – gendered dialogue analysis  
- **Censorship Dataset** – manually compiled from archives and boards  
- **Sentiment Heatmap** – generated with VADER sentiment analysis  
- **Timeline Events Dataset** – curated iconic horror films & milestones  

## 🛠️ Tech Stack

- **Frontend**: HTML, CSS, JavaScript  
- **Data Visualization**: D3.js  
- **Data Processing**: Python (Pandas, VADER Sentiment)  
- **Design**: Black–red horror theme with interactive scrollytelling  

## 📂 Project Structure

```
lights-camera-impact/
├── data/                # Processed datasets
├── index.html           # Main scrollytelling webpage
├── killer.gif           # Animation assets
├── skull_*.png          # Sentiment visualization icons
├── theater-*.png        # Theater theme assets
├── Poster.pdf           # Project poster
└── README.md            # Documentation
```

## 🌟 Key Insights

| Finding | Details |
|---------|---------|
| 🎭 **Genre Trends** | Action & Horror rose post-1980s, Drama declined |
| 🔪 **Violence** | Kill counts peaked in the 80s–90s, resurged post-2000s |
| 👩‍🦰 **Representation** | Many films still fail the Bechdel Test; horror slightly outperforms action |
| 🎤 **Dialogues** | Male vs female line counts reveal historical imbalances |
| 💰 **Revenue vs Ratings** | Higher IMDb ratings align with better box office performance |
| 🌍 **Censorship** | Different nations impose distinct bans/restrictions reflecting sociopolitical views |

## 📊 Visualizations

- Line charts, scatter plots, stacked bars, donut charts
- Custom bleeding kill count chart
- Radial skull glyph sentiment map
- Circular cinematic timeline

## 👥 Team Members

- Sakshi Lathi
- Ishaq Shaik
- Sai Sri Ram Kumar Macha
- Jacob Lusenhop
- Krish Dhaval Naik
- Trilochan Yannawar

---

*Built for ASU coursework - Data Visualization*
