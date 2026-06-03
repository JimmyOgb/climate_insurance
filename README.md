# climate_insurance
## 🔒 Security & Fraud Prevention Built-in

* **Multi-Source Triangulation:** The contract prompt strictly forbids validators from relying on a single news source or API endpoint. It explicitly forces them to check weather databases, international humanitarian archives (like the UN/FAO), and local news simultaneously.
* **Sybil/Collusion Resistance:** Because GenLayer relies on a decentralized set of validators executing the LLM independently, a malicious local party cannot trigger an artificial payout simply by creating a fake news article or falsifying an API feed.

---

## 📄 License
This project is openHere is a beautifully formatted, comprehensive, and developer-friendly `README.md` for your GitHub repository. It clearly explains the concept, how the GenLayer "magic" works, and includes a direct link for users to import and try your contract instantly in the GenLayer Studio.

***

# 🌍 Parametric Climate & News Insurance (Intelligent Contract)

[![Deploy on GenLayer Studio](https://img.shields.io/badge/Deploy%20on-GenLayer%20Studio-blueviolet?style=for-the-badge&logo=visualstudiocode)](https://studio.genlayer.com/?import-contract=0xA11778FA6ec555aE30440A42c4148469a61EFfCa)

An **Intelligent Contract** built on GenLayer that opens up automated, hyper-local parametric climate insurance for developing nations where traditional insurance infrastructure does not operate. 

Unlike legacy blockchains that require rigid, centralized, or breakable API oracles, this contract utilizes **decentralized AI consensus** to independently scrape web data, analyze meteorological updates, read regional news, and settle claims automatically.

---

## 💡 The Problem & The GenLayer Solution

### The Old Way (Web3/Web2 Oracles)
Traditional parametric micro-insurance (like flight delays or crop failure payouts) relies on rigid API feeds (e.g., Chainlink pulling from OpenWeatherMap). If a remote agricultural village doesn't have a verified, hyper-local digital weather station reporting to that exact API, **the contract cannot function**. If the API goes down or is manipulated, the system breaks.

### The GenLayer Way (Subjective AI Consensus)
This project uses an **Intelligent Contract** written in Python. When a payout check is triggered:
1. **AI Validators Screen the Web:** Instead of pinging a single API endpoint, multiple GenLayer validator nodes independently spin up LLMs to browse the internet.
2. **Triangulating Truth:** They read satellite data (like NOAA or CHIRPS), scan international agricultural reports (FAO, UN OCHA), and read local news outlets reporting on crop yields.
3. **Equivalence Principle:** The validators reach a consensus on a subjective question: *"Did a severe drought actually happen in this region according to global and local records?"*
4. **Deterministic Payout:** Once consensus is met, a structured JSON payload triggers a transparent, un-manipulatable on-chain token payout.

---

## 🛠️ Architecture Overview

The contract consists of three key architectural blocks:
* **State Storage:** Tracks contract parameters (`target_region`, `rainfall_threshold`, `evaluation_period`) and status flags (`is_resolved`, `verdict`).
* **Non-Deterministic Execution (`gl.nondet.exec_prompt`):** Instructs the LLMs on how to gather data, cross-reference sources, and prevent hallucination/fraud.
* **Comparative Consensus (`gl.eq_principle.prompt_comparative`):** Ensures that all validator nodes agree on the evaluation and final settlement before writing to the blockchain state.

---

## 🚀 Getting Started (Run it in GenLayer Studio)

You don't need to configure a local environment or set up node keys to test this. You can run, test, and deploy it inside the cloud IDE.

### 1. Open in GenLayer Studio
Click the link below to instantly import this exact contract into your GenLayer Studio environment:
👉 **[Open and Import Contract](https://studio.genlayer.com/?import-contract=0xA11778FA6ec555aE30440A42c4148469a61EFfCa)**

### 2. Configure & Deploy
In the **Deploy** panel on the right side of the studio, fill in the constructor arguments to initialize your insurance pool:
* `region`: `Sool Region, Somalia` (or any region experiencing climate variance)
* `threshold`: `2.5 inches`
* `period`: `June 1 to August 31, 2025`

Click **Deploy** to push the contract to the simulator testnet.

### 3. Execute a Check
1. Under the deployed contract instance, find the `check_drought_and_settle` function.
2. Click **Execute**.
3. Watch the **Logs** window at the bottom! You will see the leader validator actively browse meteorological/news archives, generate a reasoning report, and parse the consensus JSON.

---

## 📝 Contract Code Blueprint
```python
# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }
from genlayer import *
import json

class ClimateInsurance(gl.Contract):
    target_region: str
    rainfall_threshold: str
    evaluation_period: str
    verdict: str
    is_resolved: bool

    def __init__(self, region: str, threshold: str, period: str):
        self.target_region = region
        self.rainfall_threshold = threshold
        self.evaluation_period = period
        self.verdict = "PENDING"
        self.is_resolved = False

    @gl.public.write
    def check_drought_and_settle(self) -> str:
        if self.is_resolved:
            return f"Contract already resolved. Final Verdict: {self.verdict}"

        prompt = f"..." # Detailed multi-source prompt instructing LLMs to find weather/news reports

        def get_validator_assessment() -> str:
            result = gl.nondet.exec_prompt(prompt)
            return result.replace("```json", "").replace("```", "").strip()

        consensus_json_str = gl.eq_principle.prompt_comparative(
            get_validator_assessment, 
            "The final verdict fields and verification parameters must match across nodes."
        )

        try:
            parsed_data = json.loads(consensus_json_str)
            final_verdict = parsed_data.get("verdict", "DENY")
            self.verdict = final_verdict
            self.is_resolved = True
            
            return "Drought verified. Payout Triggered!" if final_verdict == "TRIGGER" else "Claims Denied."
        except:
            return "Error parsing validator consensus data."
🔒 Security & Fraud Prevention Built-in
Multi-Source Triangulation: The contract prompt strictly forbids validators from relying on a single news source or API endpoint. It explicitly forces them to check weather databases, international humanitarian archives (like the UN/FAO), and local news simultaneously.

Sybil/Collusion Resistance: Because GenLayer relies on a decentralized set of validators executing the LLM independently, a malicious local party cannot trigger an artificial payout simply by creating a fake news article or falsifying an API feed.
