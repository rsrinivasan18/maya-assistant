# 🤖 MAYA - Multi-Agent hYbrid Assistant

**माया - Magic & Wonder for Curious Minds** ✨

> *"A bilingual Hindi/English AI companion for STEM learning, running on edge hardware"*

Named by Srinivasan's 10-year-old daughter ❤️

---

## 🌟 What is MAYA?

MAYA is a voice-powered AI companion that:
- 🎤 **Hears** your daughter's voice (Hindi, English, or Hinglish)
- 🧠 **Thinks** locally on Raspberry Pi 5 + Hailo AI acceleration
- 💬 **Responds** in natural bilingual conversation
- 😊 **Shows** animated emotions and expressions
- 📚 **Teaches** STEM concepts adaptively
- 🧸 **Remembers** past conversations (evolving personality)
- 🔌 **Works** fully offline when needed

## 🏗️ Architecture

```
Voice Input (Whisper STT)
        ↓
Wake Word Agent (offline)
        ↓
Intent Router Agent
    /           \
Offline         Online
(Local LLM)     (Sarvam API)
    \           /
    Response Generation
        ↓
Voice Output (Piper TTS) + Animated Display
```

## 🛠️ Tech Stack

- **Agent Orchestration:** LangGraph
- **LLM Framework:** LangChain  
- **Backend:** FastAPI (Python 3.11+)
- **Local LLM:** Ollama + Sarvam-2B quantized
- **Bilingual:** Sarvam AI (Hindi/English/Hinglish)
- **STT:** Whisper (local)
- **TTS:** Piper TTS (offline)
- **Memory:** SQLite
- **Hardware:** Raspberry Pi 5 + AI HAT+ 2 (Hailo-10H)

## 📅 Development Strategy

### Phase 1: Laptop Development (Weeks 1-6)
Validate entire software stack on laptop before hardware deployment.

| Week | Focus | Deliverable |
|------|-------|-------------|
| 1 | LangGraph basics + hello world | First agent commit |
| 2 | Add STT (Whisper) + TTS (Piper) | Voice I/O working |
| 3 | Sarvam/Ollama integration | Hindi/English responses |
| 4 | Multi-agent (3 agents) | Router + Tutor + Memory |
| 5 | Online/offline switching | Hybrid model routing |
| 6 | Display + personality | Animated face, memory |

### Phase 2: Hardware Deployment (Weeks 7-8)
- Deploy to Raspberry Pi 5 + Hailo-10H
- Just deployment, not re-debugging

### Phase 3: Robot Body (Month 3+)
- Add SunFounder PiDog V2 kit
- Same brain, new physical form

## 🎯 Current Status

- ✅ Project vision defined
- ✅ Architecture designed  
- ✅ Tech stack selected
- ✅ Hardware researched (AI HAT+ 2 chosen)
- ✅ Development strategy (laptop first)
- ✅ Agent design (8 agents planned)
- ✅ Project named by daughter
- ✅ Context document created
- 🔄 **GitHub repo creation**
- ⏳ LangGraph hello world agent
- ⏳ Hardware procurement planning

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/rsrinivasan18/maya-assistant.git
cd maya-assistant

# Set up virtual environment
python -m venv maya-env
maya-env\Scripts\activate  # Windows
# source maya-env/bin/activate  # Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Coming soon: Run first LangGraph agent
python src/agents/hello_world_agent.py
```

## 🏆 Why MAYA?

### 1. **Family** ❤️
Meaningful father-daughter project where she watches Maya being born step by step

### 2. **Learning** 📚  
Real hands-on experience with LangGraph + edge AI + bilingual NLP for production systems

### 3. **Portfolio** 💼
Perfect demonstration for Lead AI Architect interviews:
- Edge AI deployment on constrained hardware (Raspberry Pi 5 + Hailo-10H)
- Bilingual NLP (Hindi/English/Hinglish) - rare skill in the market
- LangGraph multi-agent orchestration at scale
- Hybrid online/offline architecture for reliability
- Persistent memory + evolving personality
- Multimodal I/O (voice + vision + display)
- Fully offline capable system

### 4. **Foundation** 🚀
Stepping stone for agentic Sarasai (stock analysis platform) and future AI projects

### 5. **Reliability** 🏠
Offline-capable design works reliably after the move to Bhopal, India

## 📊 Hardware Investment

**Total Cost:** ~SGD 445 (≈ ₹25,000)
- Raspberry Pi 5 (8GB): ~SGD 125
- AI HAT+ 2 (Hailo-10H, 40 TOPS): ~SGD 175  
- SunFounder 7" Display: ~SGD 70
- Accessories (mic, cooler, SD card, PSU): ~SGD 75

**Phase 2:** SunFounder PiDog V2 kit (~SGD 120-150) for robot body

---

*माया - Where ancient wisdom meets modern AI* 🦢

**Built with ❤️ by Srinivasan Ramarao**  
*AI Architect | BNP Paribas Singapore | GenAI Squad*