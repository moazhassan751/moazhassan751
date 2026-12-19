# Moaz Hassan Khan Manj

I build AI systems that work with speech, images and text. My projects range from detecting distress in Urdu audio to helping people search documents by voice. I’m studying **Artificial Intelligence at Air University, Islamabad** (Class of 2027) and completed internships at **Spiral Labs** and **Octans Digital**.

[LinkedIn](https://www.linkedin.com/in/moaz-hassan-ai/) · [Projects by domain](#projects-by-domain) · [All repositories](https://github.com/moazhassan751?tab=repositories)

## SheAlert | From Urdu recordings to an Android prototype

What should a safety app do when someone needs help but cannot reach the SOS button? For our final-year team project, I designed the initial Android app and developed the audio pipeline from dataset selection through model evaluation and integration.

- **Preparing the data.** I sourced and reviewed 10 public datasets, mapped their labels to distress, aggression and normal audio, and checked the recordings for quality issues and duplicates. I used grouped splits to evaluate the models.
- **Collecting Urdu speech.** I developed the recording screen, audio validation and upload retries for our collection tool. A participant could retry a failed upload without repeating the recording. Our team collected **1,238 clips from 72 speakers**. I kept speakers separate across training and evaluation.
- **Choosing the model.** In five-fold offline evaluation on public data, a Ridge classifier on frozen YAMNet features scored **73.31% macro-F1** versus **66.96%** for fine-tuning. That comparison helped us choose the simpler classifier for this stage.
- **Testing the app.** I helped integrate the audio and motion models in Kotlin and compared audio-only, motion-only and combined detection. The later prototype uses YAMNet and Whisper-tiny for audio. We evaluated alert behavior in simulation and demonstrated the app in an emulator. Real-world false-alarm rates remain unverified.

[Android project](https://github.com/moazhassan751/SheAlert-Women-Safety-System) · [Recording tool](https://github.com/moazhassan751/shealert-audio-collector) · [Model comparisons](https://github.com/moazhassan751/SheAlert-Women-Safety-System/blob/main/docs/CURRENT_MODEL_STATUS.md) · [Fusion study](https://github.com/moazhassan751/SheAlert-Women-Safety-System/blob/main/docs/FUSION_AND_PHONE_RESULTS.md)

## Selected work

| Project | What I built or tested |
| --- | --- |
| [ProcessLens](https://github.com/moazhassan751/processlens-ai) | Used process mining and machine learning to predict delays from event logs. Across 654 snapshots, I grouped validation folds by case. The tuned random forest achieved 0.826 holdout ROC-AUC versus 0.792 for LightGBM. |
| [Multimodal emotion recognition](https://github.com/moazhassan751/Multimodal-Emotion-Recognition) | Fine-tuned Wav2Vec2 on RAVDESS speech and reached 88.89% accuracy versus about 75% for a CNN-LSTM. For fusion, I paired speech and FER2013 images by emotion label. They were recorded independently. |
| [SpaceNet-7](https://github.com/moazhassan751/SpaceNet7-Vision-Pipeline) | Combined ResNet-18 with a Transformer to classify urban and rural satellite images across 60 scenes. |
| [News analysis](https://github.com/moazhassan751/News-Categorization-and-Sentiment-Analysis-Using-BERT) | Used BERT for news categorization and sentiment analysis in a Streamlit dashboard. |
| [Chat and image generation](https://github.com/moazhassan751/chainlit-gemini-image-chatbot) | Combined Gemini document Q&A and image generation through the Pollinations API in a single Chainlit interface. |
| [Voice and chat retrieval](https://github.com/moazhassan751/real-time-rag-voice-assistant) | Connected voice and text questions to a shared document index. Pinecone retrieves 15 passages and Cohere reranks them to select five for the answer. |
| [Academic research assistant](https://github.com/moazhassan751/academic-research-assistant) | Coordinated agents to find and summarize papers, preserving source links and caching previous searches in SQLite. |

## Projects by domain

These repositories include internship work, semester projects, experiments and course labs.

**Speech and signal processing**  
[SheAlert Android prototype](https://github.com/moazhassan751/SheAlert-Women-Safety-System) · [Urdu data collector](https://github.com/moazhassan751/shealert-audio-collector) · [Respiratory signal classification](https://github.com/moazhassan751/respiratory-abnormality-detection-physiological-signals)

**Computer vision and multimodal learning**  
[Speech and facial emotion recognition](https://github.com/moazhassan751/Multimodal-Emotion-Recognition) · [SpaceNet-7 satellite imagery](https://github.com/moazhassan751/SpaceNet7-Vision-Pipeline) · [Attendance system lab](https://github.com/moazhassan751/aipdd_lab2_231168)

**Natural language processing**  
[BERT news classification and sentiment](https://github.com/moazhassan751/News-Categorization-and-Sentiment-Analysis-Using-BERT) · [News dashboard](https://github.com/moazhassan751/news-categorization-sentiment-dashboard) · [FakeShield](https://github.com/moazhassan751/FakeShield-Fake-News-Detecto) · [Semantic FAQ search](https://github.com/moazhassan751/aipdd_lab6)

**Generative AI and retrieval**  
[Gemini chat and image generation](https://github.com/moazhassan751/chainlit-gemini-image-chatbot) · [Voice and chat RAG](https://github.com/moazhassan751/real-time-rag-voice-assistant) · [Optimized RAG](https://github.com/moazhassan751/optimized-rag-system) · [Dynamic knowledge assistant](https://github.com/moazhassan751/dynamic-rag-knowledge-assistant) · [TalentLens AI](https://github.com/moazhassan751/ai-resume-filter) · [LLM comparison report](https://github.com/moazhassan751/llm-fundamentals-comparison)

**AI agents and automation**  
[Academic research assistant](https://github.com/moazhassan751/academic-research-assistant) · [Multi-agent chat](https://github.com/moazhassan751/multi-agent-chat-system) · [Video research agent](https://github.com/moazhassan751/video-research-agent) · [News automation](https://github.com/moazhassan751/ai-news-crew) · [MCP task server](https://github.com/moazhassan751/mcp-todo-server) · [Voice agent](https://github.com/moazhassan751/real-time-voice-ai-agent) · [Hospital voice receptionist](https://github.com/moazhassan751/ai-hospital-voice-receptionist) · [Chatbot with memory](https://github.com/moazhassan751/context-memory-chatbot) · [Persona chatbot](https://github.com/moazhassan751/groq-persona-chatbot)

**Machine learning and analytics**  
[ProcessLens](https://github.com/moazhassan751/processlens-ai) · [Global unemployment analysis](https://github.com/moazhassan751/GlobalUnemploymentEDA) · [Cricket prediction](https://github.com/moazhassan751/asia-cup-2025-ind-vs-pak-ai)

**Software engineering and coursework**  
[Authentication and access control](https://github.com/moazhassan751/ai-genius-auth) · [Chatbot credit system](https://github.com/moazhassan751/supabase-chatbot-credits) · [File management](https://github.com/moazhassan751/supabase-storage-crud) · [Hospital management in C++](https://github.com/moazhassan751/HMS-Project) · [AI engineering lab](https://github.com/moazhassan751/aipdd_project_231168)
