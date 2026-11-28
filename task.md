
# VoxAI — AI Voice-Over Studio

> A full-stack AI-powered text-to-speech application built using React, Java Spring Boot, Python and AI speech-generation models.

## Project Goals

- [ ] Convert text into natural-sounding speech.
- [ ] Support multiple AI voices.
- [ ] Support multiple languages, including Hindi and English.
- [ ] Allow users to control speaking speed.
- [ ] Preview and download generated audio.
- [ ] Save previously generated audio.
- [ ] Build a responsive, professional dashboard.
- [ ] Deploy the application publicly.

---

# PHASE 0 — Project Setup

- [ ] Create GitHub repository: `voxai-ai-voice-studio`
- [ ] Create GitHub Codespace.
- [ ] Verify Java installation.
- [ ] Verify Maven installation.
- [ ] Verify Node.js and npm.
- [ ] Create project folder structure.
- [ ] Create README.md.
- [ ] Create task.md.
- [ ] Configure .gitignore.
- [ ] Make initial Git commit.

### Project Structure

```text
voxai-ai-voice-studio/
│
├── frontend/
│   └── React application
│
├── backend/
│   └── Spring Boot application
│
├── ai-engine/
│   └── Python experiments
│
├── docs/
│   └── Documentation
│
├── task.md
└── README.md
```

# PHASE 1 — Frontend Development

- [ ] Initialize React application.
- [ ] Configure Tailwind CSS.
- [ ] Create application dashboard.
- [ ] Create navigation sidebar.
- [ ] Create text input/editor.
- [ ] Create voice selection dropdown.
- [ ] Create language selection dropdown.
- [ ] Create speaking speed control.
- [ ] Create voice style controls.
- [ ] Create Generate Speech button.
- [ ] Create audio player.
- [ ] Create Download Audio button.
- [ ] Make UI responsive.
- [ ] Test frontend functionality.

# PHASE 2 — Spring Boot Backend

- [ ] Create Spring Boot project.
- [ ] Configure Maven dependencies.
- [ ] Create Controller layer.
- [ ] Create Service layer.
- [ ] Create Repository layer.
- [ ] Create DTO classes.
- [ ] Configure CORS.
- [ ] Create health-check endpoint.
- [ ] Create speech-generation endpoint.
- [ ] Create voice-list endpoint.
- [ ] Add request validation.
- [ ] Test APIs using Postman.

### Planned REST APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/health | Check backend |
| POST | /api/voice/generate | Generate speech |
| GET | /api/voice/list | List voices |
| GET | /api/audio/history | Audio history |
| GET | /api/audio/{id} | Retrieve audio |
| DELETE | /api/audio/{id} | Delete audio |

# PHASE 3 — AI Integration (Google Colab)

- [ ] Create Google Colab notebook.
- [ ] Understand Text-to-Speech technology.
- [ ] Explore ElevenLabs API.
- [ ] Explore OpenAI Text-to-Speech API.
- [ ] Explore open-source TTS models.
- [ ] Generate first English audio.
- [ ] Generate first Hindi audio.
- [ ] Compare voice quality.
- [ ] Compare generation speed.
- [ ] Evaluate API pricing.
- [ ] Select AI provider.
- [ ] Document AI provider configuration.

# PHASE 4 — Connect AI with Spring Boot

- [ ] Create AI provider service interface.
- [ ] Implement selected TTS provider.
- [ ] Configure API credentials securely.
- [ ] Send text to AI provider.
- [ ] Receive generated audio.
- [ ] Handle API errors.
- [ ] Handle API timeouts.
- [ ] Return audio to frontend.
- [ ] Test complete generation workflow.

# PHASE 5 — Audio Features

- [ ] Connect Generate button to backend.
- [ ] Display generation loading state.
- [ ] Implement audio preview.
- [ ] Implement Play/Pause.
- [ ] Implement Download.
- [ ] Support appropriate audio formats.
- [ ] Handle long text.
- [ ] Display generation errors.
- [ ] Test generated audio quality.

# PHASE 6 — Database Integration

- [ ] Install/configure PostgreSQL.
- [ ] Connect Spring Boot to PostgreSQL.
- [ ] Configure Spring Data JPA.
- [ ] Create User entity.
- [ ] Create GeneratedAudio entity.
- [ ] Create database repositories.
- [ ] Save generation history.
- [ ] Retrieve previous generations.
- [ ] Implement delete history.
- [ ] Configure audio file storage.

# PHASE 7 — Authentication

- [ ] Create registration API.
- [ ] Create login API.
- [ ] Implement Spring Security.
- [ ] Configure JWT authentication.
- [ ] Build registration page.
- [ ] Build login page.
- [ ] Protect private APIs.
- [ ] Display user-specific audio history.

# PHASE 8 — Advanced Features

- [ ] Multiple voice providers.
- [ ] Long-form text generation.
- [ ] Audio streaming.
- [ ] Multiple speakers.
- [ ] Subtitle generation.
- [ ] Voice cloning with explicit consent.
- [ ] User usage dashboard.
- [ ] Credit/usage management.

# PHASE 9 — Testing & Security

- [ ] Write backend unit tests.
- [ ] Write API integration tests.
- [ ] Test frontend interactions.
- [ ] Validate user input.
- [ ] Secure API keys.
- [ ] Add rate limiting.
- [ ] Test authentication security.
- [ ] Test mobile responsiveness.
- [ ] Fix application bugs.

# PHASE 10 — Deployment

- [ ] Prepare production configuration.
- [ ] Build React frontend.
- [ ] Deploy Spring Boot backend.
- [ ] Configure production database.
- [ ] Configure audio storage.
- [ ] Configure environment variables.
- [ ] Enable HTTPS.
- [ ] Test production APIs.
- [ ] Deploy application.
- [ ] Update GitHub README.
- [ ] Add screenshots.
- [ ] Record project demonstration.

---

# MVP COMPLETION CHECKLIST

The first working version is complete when:

- [ ] User can enter text.
- [ ] User can select a voice.
- [ ] User can generate speech.
- [ ] AI produces playable audio.
- [ ] User can download audio.
- [ ] React communicates with Spring Boot.
- [ ] Spring Boot communicates with AI provider.
- [ ] API credentials are secure.

---

# DAILY PROGRESS TRACKER

| Day | Task | Status |
|---|---|---|
| Day 1 | Project setup | Not Started |
| Day 2 | React initialization | Not Started |
| Day 3 | Dashboard UI | Not Started |
| Day 4 | Spring Boot initialization | Not Started |
| Day 5 | REST API development | Not Started |
| Day 6 | AI experiments in Colab | Not Started |
| Day 7 | First AI speech generation | Not Started |

Update this table as development progresses.

---

# DEVELOPMENT RULES

1. Understand the code before moving forward.
2. Commit working code regularly.
3. Never upload API keys to GitHub.
4. Test every API independently.
5. Keep frontend, backend and AI experiments organized.
6. Build the MVP before advanced features.
7. Document important technical decisions.

**Final Objective:** Build a complete, deployable AI Voice-Over SaaS application suitable for a professional software engineering portfolio.
