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

- ✅ Project vision and architecture designed
- ✅ Tech stack selected
- ✅ Hardware researched (AI HAT+ 2 chosen)
- 🔄 **GitHub repo created** 
- ⏳ LangGraph hello world agent
- ⏳ Hardware procurement planning

## 🚀 Quick Start

*Coming soon - first LangGraph agent...*

## 🏆 Why MAYA?

**For the family:** Meaningful father-daughter project where she watches Maya being born

**For learning:** Real hands-on experience with LangGraph + edge AI + bilingual NLP

**For career:** Perfect portfolio piece demonstrating:
- Edge AI deployment on constrained hardware
- Bilingual NLP (Hindi/English) 
- LangGraph multi-agent orchestration
- Hybrid online/offline architecture
- Multimodal I/O (voice + vision + display)

---

*माया - Where ancient wisdom meets modern AI* 🦢

**Built with ❤️ by Srinivasan Ramarao**  
*AI Architect | BNP Paribas Singapore | GenAI Squad*