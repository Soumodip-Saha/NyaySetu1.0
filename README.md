# NyaySetu (न्यायसेतु / ন্যায়সেতু)
### AI-Powered Legal Service Routing & Explainable Professional Matching
*Built for Hackspire 2026 | Grounded in The Constitution of India [2026 Edition]*  
*Integrated with DOJ Nyaya Bandhu (Pro Bono) & Supreme Court Advocates-on-Record Association (SCAORA)*

---

## 📌 The Problem (The Access-to-Justice Gap)
In India, legal service discovery is fragmented and overwhelming:
1. **Confusion & Misrouting**: Citizens cannot identify whether they need a Supreme Court Advocate-on-Record (AOR), a High Court/District Advocate, an ADR Mediator, or Free Legal Aid.
2. **Cost & Delay Surge**: Traditional first consultation delays average **45 days**, accompanied by heavy out-of-pocket expenses for incorrect legal avenues.
3. **Constitutional Rights Gap**: Citizens are unaware of their constitutional protections under **Article 39A (Free Legal Aid)**, **Article 22(1) (Right to Legal Counsel)**, and **Article 300A (Right to Property)**.

---

## 💡 The NyaySetu Solution: *Understand ➔ Route ➔ Explain ➔ Trust ➔ Serve ➔ Reward*

1. **AI Legal Need Detection with Constitutional Grounding**
   - Multilingual voice/text intake in **Hindi, Bengali, Tamil, Marathi, and English**.
   - Diagnoses dispute categories, statutory Indian Acts (e.g. *Transfer of Property Act*, *Consumer Protection Act 2019*, *Industrial Disputes Act*), and cites the exact **Constitutional Articles & Amendments** from the official **Constitution of India (2026 Edition)**.
2. **Supreme Court AORs (SCAORA) & DOJ Nyaya Bandhu Integration**
   - Direct matching with verified **Supreme Court Advocates-on-Record (SCAORA)** (`scaoraindia.com`) for SLPs, Article 32 Writs, and High Court transfers.
   - Empanelled with **Department of Justice (DOJ) Nyaya Bandhu Pro Bono Panel** (`probono-doj.in`) for zero-fee, high-quality legal representation under Article 39A.
3. **Explainable Multi-Factor Matching Engine**
   - Ranks verified providers across **6 weighted dimensions**: Domain Expertise (30%), Location/Jurisdiction (20%), Language Compatibility (15%), Affordability/Budget (15%), Turnaround SLA (10%), and NyayTrust (10%).
   - Generates transparent, human-readable **"Why this professional?"** justifications.
4. **Interactive Constitution & Amendment Acts Explorer (1st to 106th Amendment Acts)**
   - Searchable digital digest covering landmark amendments including the **106th Amendment Act (Nari Shakti Vandan Adhiniyam - 33% Women's Reservation)**, 103rd EWS, 101st GST, 86th RTE, 73rd/74th Panchayats, 44th Civil Liberties, and 42nd Free Legal Aid.
5. **NyayTrust & NyayCredits Incentive Gamification**
   - Live Bar Council & SCAORA AOR licensure verification simulation.
   - Rewards providers with **NyayCredits (🪙)** for pro bono cases, timely consultations, and 5-star citizen reviews.
6. **Government & DISHA 2.0 Intelligence Dashboard**
   - Real-time heatmaps of legal demand vs regional supply deficits across Indian states.

---

## 🛠️ Technology Stack

- **Backend**: Python 3.14 + FastAPI + Uvicorn + Pydantic (High-performance async REST API)
- **Frontend**: Modern SPA (HTML5 + Tailwind CSS + Lucide Icons + Chart.js + Web Speech API)
- **Legal & Constitutional Knowledge Engine**: The Constitution of India (2026 Edition), Legislative Department Amendment Acts, Supreme Court & High Court Rules
- **Verified Directories**: SCAORA Supreme Court Directory, DOJ Nyaya Bandhu Pro Bono Panel, NALSA/DLSA Legal Aid Clinics

---

## 🚀 How to Run the Application

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run launcher
python run.py

# Or run uvicorn directly:
uvicorn backend.app:app --host 127.0.0.1 --port 8000 --reload
```

Open your browser at:
👉 **`http://127.0.0.1:8000`**

Interactive API Docs:
👉 **`http://127.0.0.1:8000/docs`**

---

## 🎯 5-Minute Judge Demonstration Script

1. **Step 1: Judge 1-Click Preset**: Click on *"🏞️ Land Encroachment (Bengali)"* in the top blue banner.
   - Observe AI diagnosing the issue in Bengali, mapping statutory acts (*Transfer of Property Act Sec 54*, *Order 39 CPC*), and citing **Article 300A (Right to Property, 44th Amendment)** and **Article 39A (Free Legal Aid)**.
2. **Step 2: Explore Constitution of India (2026)**:
   - Click the *"Constitution (2026)"* tab in the header.
   - Search for *"106th Amendment"* or *"Article 39A"* to view the democratic impact and statutory summaries.
3. **Step 3: SCAORA & Nyaya Bandhu Directory**:
   - Click *"SCAORA & Nyaya Bandhu"* tab to filter verified Supreme Court Advocates-on-Record and DOJ Pro Bono counsel.
4. **Step 4: Explainable Match & Tele-Law Booking**:
   - Return to AI Match, expand *"Why NyaySetu Recommends This Professional?"*, and click *"Book Consultation"* to reward **+150 🪙 NyayCredits**.
5. **Step 5: DISHA 2.0 Government Hub**:
   - View national dispute distributions and the regional demand vs supply deficit heatmap.
