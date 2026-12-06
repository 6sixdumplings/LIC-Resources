
# EPH Ephesians Mobile Bible Study Application Design Specification & Master Style Sheet

The design and development of digital Bible study tools require a balance between theological clarity, multilingual typography, and fluid mobile interactivity. This master style sheet defines the architectural, visual, and functional standards for the **EPH Ephesians Mobile Study Application Series**, modeled after the structure established in _ABS01 Ephesians 1:1-2: Grace and Peace_.

By establishing unified guidelines for multilingual rendering, interactive note-taking, voice-to-text audio transcription, and data serialization, this specification enables developers and instructional designers to rapidly generate consistent, high-accessibility mobile study modules across the entire Epistle to the Ephesians and future biblical texts.

## 1. System Architecture & Design Philosophy

Mobile Bible study applications must serve users across diverse digital environments, devices, and script requirements while operating seamlessly offline in personal or group study settings. The core architecture prioritizes a **mobile-first, client-side progressive web model** that guarantees low memory overhead, instant UI responsiveness, and complete data privacy by keeping user notes and audio transcriptions stored locally on-device.

The system is built upon four foundational design pillars:

1. **Typographic Parity & Multilingual Clarity**: Parallel reading views in complex non-Latin scripts (Chinese, Thai, Korean) must maintain balanced visual weight, line height, and font sizing alongside English text.
2. **Frictionless Input Flexibility**: Users must be able to capture thoughts effortlessly via dual-input modal interfaces combining traditional soft-keyboard typing with real-time speech-to-text transcription.
3. **Structured Reflection Schema**: The curriculum layout directly enforces the fourfold biblical study methodology—Observation, Contextual Analysis, Personal Application, and Prayer Response.
4. **Data Sovereignty & Portability**: User-generated reflections are never locked into proprietary formats; notes can be exported instantaneously to standardized JSON, Markdown, or print-ready digests.

## 2. Multilingual Engine & View Mode Specification

To support multicultural ministry contexts and international study groups, the application must dynamically adapt its display layout across four distinct language modes. The content engine controls layout flow via CSS class state bindings on the main viewport container.

### Supported View Modes & Script Rules

The application layout shifts between single-column and dual-script stacked layout models depending on the active language mode toggle.

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|Mode ID|Display Name|Primary Font Stack|Target Secondary Font Stack|Line Height Ratio|Script Alignment Rule|
|`EN`|English Alone|System Sans / Inter|N/A|1.50|Standard Left-to-Right|
|`EN-CN`|English / Chinese|System Sans / Inter|Noto Sans SC / PingFang SC|1.65|Sentence-level phrase alignment|
|`EN-TH`|English / Thai|System Sans / Inter|Noto Sans Thai / Thonburi|1.75|Phrase-level vertical offset adjustment|
|`EN-KO`|English / Korean|System Sans / Inter|Noto Sans KR / Apple SD Gothic|1.60|Word-break keep-all formatting|

### Script Layout Implementation Principles

When displaying bi-lingual modes (`EN-CN`, `EN-TH`, `EN-KO`), the UI engine wraps translated phrase blocks in dedicated containers with explicit script attributes:

- **Bilingual Stacked Paragraphs**: The English verse or question text appears first in primary color emphasis (`var(--text-primary)`), immediately followed by the secondary language translation in secondary color emphasis (`var(--text-secondary)`).
- **Phrase-Level Sub-Segmenting**: Scripture breakdown sections (such as _1:1a Paul_, _1:1b an apostle..._) must pair clause-by-clause translations directly inside grid or flex sub-rows to maintain visual correspondence during parallel reading.
- **Dynamic Font Scaling**: Thai script requires a minimum font size increase of 10-12% relative to Latin text to preserve glyph legibility at small mobile scale, alongside increased line-spacing to prevent tone marker clipping.

## 3. ABS01 Ephesians Curriculum Standard Schema

Every study module generated under this style sheet follows the 15-question structural framework established in _ABS01 Ephesians 1:1-2_, categorized into six logical study sections. This schema guarantees that historical background, textual observation, structural themes, and personal reflection are systematically addressed.

### Module Content & Question Mapping Standard

The table below outlines the mandatory question mapping and verse section breakdown derived from _ABS01 Ephesians 1:1-2_:

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|Section ID|Section Title (EN)|Section Title (CN)|Focus Verses|Question Range|Primary Pedagogical Objective|
|`sec-01`|Opening Discussion|开场讨论|General / Background|Q1|Reflecting on God's historical preparation in personal life|
|`sec-02a`|The Author|作者|Eph 1:1a|Q2 – Q5|Analyzing Paul's background, training (Acts 22:3), and gospel transition|
|`sec-02b`|The Apostle|使徒|Eph 1:1b-c|Q6 – Q7|Exploring apostolic calling by the will of God (Acts 9:1-19, 1 Tim 1:12-16)|
|`sec-02c`|The Recipients|收信人|Eph 1:1d|Q8 – Q10|Defining "holy people" (saints) and "faithful in Christ" (Acts 18, 19)|
|`sec-02d`|The Greetings|问候语|Eph 1:2|Q11|Unpacking divine grace (_charis_) and peace (_eirene_) as theological foundations|
|`sec-03`|Looking Ahead|展望未来|Eph Overview|Q12|Synthesizing the 4 themes: Identity (1:22-23), Community (2:19-22), Walk (4:1-3), Stand (6:10-11)|
|`sec-04`|Personal Application|应用|Eph 1:1-2|Q13 – Q14|Applying Paul's calling and identity principles to daily Christian walk|
|`sec-05`|Prayer Response|祷告回应|Eph 1:1-2|Q15|Formulating intercessory prayers for holiness, faithfulness, grace, and peace|

## 4. Fillable Notes & Voice-to-Text Engine Specification

To maximize user engagement on mobile touchscreens, every question container includes an expandable note-taking card. The input module accepts both manual soft-keyboard typing and automated voice transcription using browser-native Web Speech APIs.

### Technical Specification for Voice-to-Text Transcription

The voice recording system utilizes the W3C Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) operating locally on supported mobile browsers (Safari iOS 14.5+, Chrome Android 25+).

1. **Microphone Authorization & Permission Handling**:
    - The UI provides an explicit microphone activation button (`<button class="btn-mic">`) adjacent to each question textarea.
    - Initial tap requests browser microphone access (`navigator.mediaDevices.getUserMedia`). If permission is denied, a non-intrusive toast notification alerts the user to enable mic access in device settings.
2. **Speech Recognition Initialization & Speech Parameters**:
    - `recognition.continuous = true`: Allows continuous voice recording while the user pauses during prayer or thought.
    - `recognition.interimResults = true`: Renders real-time italicized draft text into the active card container before appending finalized text.
    - `recognition.lang`: Automatically bound to the active primary language mode selected by the user (e.g., `en-US` for English, `zh-CN` for Chinese, `th-TH` for Thai, `ko-KR` for Korean).
3. **Audio Input Visualizer Feedback**:
    - During active recording, the microphone button transitions to an active pulse animation (`animation: pulse 1.5s infinite`).
    - An audio indicator bar visualizes mic activity state (`Recording active... Tap to stop`).
4. **Transcription Appending Logic**:
    - When a finalized speech segment (`event.results[i].isFinal == true`) is emitted by the API, it is automatically appended to the current contents of the text input field with appropriate spacing and punctuation.
    - Text editing remains active during recording, allowing users to type and speak interchangeably without destroying prior notes.
5. **Local Storage Persistence**:
    - Text updates trigger an auto-save handler using debounced (300ms) writes to `localStorage` under key namespace `eph_study_notes_v1`.

## 5. Note Export & Data Serialization Standards

To prevent data lock-in and enable personal archival, study notes must be exportable on demand. The export module packages all 15 question responses, active language selection, timestamp metadata, and scripture context into standardized file payloads.

### Supported Export Formats

|   |   |   |   |
|---|---|---|---|
|Format Type|File Extension|Serialization Specification|Target Use Case|
|**Markdown Digest**|`.md`|Structured Markdown with heading headers, verse references, questions, and user notes|Importing into Obsidian, Notion, or personal digital notebooks|
|**JSON Document**|`.json`|Full schema payload including key-value question maps, metadata, and language mode|Data backup, cross-device sync, and app state restoration|
|**Plain Text Summary**|`.txt`|Formatted unstyled text block with question headings and bulleted responses|Email sharing, SMS messaging, or quick copying|
|**Print / PDF Layout**|`.pdf` via print|CSS print stylesheet hiding navigation bars, microphone controls, and showing clean print layout|Physical distribution, small group printouts, and file archiving|

### JSON Data Schema Specification

When exporting notes via JSON, the payload must conform to the following schema contract:

```json
{
  "study_id": "ABS01_Eph1v1-2",
  "title": "Ephesians 1:1-2 Grace and Peace",
  "export_timestamp": "2026-12-04T19:15:00Z",
  "language_mode": "EN-CN",
  "notes": {
    "q01": "User response text here...",
    "q02": "User response text here...",
    "q03": "User response text here...",
    "q15": "User response text here..."
  },
  "metadata": {
    "app_version": "1.2.0",
    "voice_inputs_count": 4,
    "total_completed_questions": 15
  }
}
```

## 6. UI Design Tokens & Visual Style Sheet

The visual aesthetic of the EPH Ephesians study series emphasizes readability, serenity, and focused contemplation. The UI uses warm neutral tones, crisp contrast ratios meeting WCAG AAA standards, and touch targets optimized for mobile ergonomics.

### Core CSS Custom Properties (Design Tokens)

```css
:root {
  /* Color Palette - Light Mode */
  --bg-primary: #FDFBF7;
  --bg-surface: #FFFFFF;
  --bg-subtle: #F4EFE6;
  --border-color: #E2D7C5;
  
  --text-primary: #2C2523;
  --text-secondary: #655952;
  --text-accent: #8C2D19; /* Biblical Warm Carmine */
  --text-muted: #8E827A;

  /* Voice Recording State Colors */
  --mic-active: #D9381E;
  --mic-pulse: rgba(217, 56, 30, 0.2);
  --mic-idle: #4A6B5D;

  /* Typography Scale */
  --font-serif: "Georgia", "Times New Roman", serif;
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-size-sm: 0.875rem;   /* 14px */
  --font-size-base: 1.000rem; /* 16px */
  --font-size-lg: 1.125rem;   /* 18px */
  --font-size-xl: 1.375rem;   /* 22px */
  --font-size-2xl: 1.750rem;  /* 28px */

  /* Touch Target & Ergonomics */
  --min-touch-target: 48px;
  --border-radius-card: 12px;
  --border-radius-btn: 24px;
  --shadow-card: 0 4px 12px rgba(44, 37, 35, 0.05);
}

@media (prefers-color-scheme: dark) {
  :root {
    /* Color Palette - Dark Mode Override */
    --bg-primary: #1A1817;
    --bg-surface: #242120;
    --bg-subtle: #2F2C2A;
    --border-color: #403B38;
    
    --text-primary: #F5F2EB;
    --text-secondary: #C5BCB3;
    --text-accent: #E57361;
    --text-muted: #958B83;
  }
}
```

### Mobile Layout & Button Specifications

To maintain accessibility on touch devices, controls must adhere to ergonomic sizing standards:

|   |   |   |   |   |
|---|---|---|---|---|
|UI Component|Min Height / Touch Target|Margin / Padding|Border Radius|Focus / Active State|
|Language Mode Selector Toggle|48px height|4px gap between options|24px pill|Highlighted background `--bg-surface` with shadow|
|Question Card Textarea|120px min height|16px internal padding|8px rounded|2px solid border `--text-accent`|
|Voice Recording Mic Button|48px x 48px circle|8px right margin|50% circle|Animated pulse ring + red highlight|
|Export Data Buttons|48px height|12px horizontal padding|24px pill|Solid background `--text-accent` with white text|

## 7. Reusable Implementation Guide & Boilerplate Code

To generate future Ephesians study modules (e.g., _ABS02 Ephesians 1:3-14_), developers can copy the standardized state controller and Web Speech API wrapper implementation below.

### Web Speech API Controller Implementation

```javascript
/**
 * Master Voice-to-Text & Note Persistence Controller
 * EPH Ephesians Standard Mobile Study Format
 */
class EphStudyController {
  constructor(studyId = 'ABS01_Eph1v1-2') {
    this.studyId = studyId;
    this.recognition = null;
    this.activeMicButton = null;
    this.activeTextarea = null;
    this.isRecording = false;

    this.initSpeechRecognition();
    this.bindEvents();
    this.loadSavedNotes();
  }

  initSpeechRecognition() {
    const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
    if (!SpeechRecognition) {
      console.warn('Web Speech API not supported on this device/browser.');
      return;
    }

    this.recognition = new SpeechRecognition();
    this.recognition.continuous = true;
    this.recognition.interimResults = true;
    this.recognition.lang = this.getActiveLanguage();

    this.recognition.onresult = (event) => {
      let finalTranscript = '';
      for (let i = event.resultIndex; i < event.results.length; ++i) {
        if (event.results[i].isFinal) {
          finalTranscript += event.results[i][0].transcript + ' ';
        }
      }
      if (finalTranscript && this.activeTextarea) {
        const currentText = this.activeTextarea.value;
        this.activeTextarea.value = currentText ? `${currentText.trim()} ${finalTranscript}` : finalTranscript;
        this.saveNote(this.activeTextarea.dataset.questionId, this.activeTextarea.value);
      }
    };

    this.recognition.onerror = (event) => {
      console.error('Speech recognition error:', event.error);
      this.stopRecording();
    };

    this.recognition.onend = () => {
      if (this.isRecording) {
        this.recognition.start(); // Auto-restart if continuous mode drops
      }
    };
  }

  toggleVoiceInput(questionId, micBtn, textarea) {
    if (!this.recognition) {
      alert('Voice recording is not supported on this browser. Please use keyboard text entry.');
      return;
    }

    if (this.isRecording && this.activeMicButton === micBtn) {
      this.stopRecording();
    } else {
      if (this.isRecording) this.stopRecording();
      this.startRecording(micBtn, textarea);
    }
  }

  startRecording(micBtn, textarea) {
    this.activeMicButton = micBtn;
    this.activeTextarea = textarea;
    this.isRecording = true;
    micBtn.classList.add('recording-active');
    this.recognition.lang = this.getActiveLanguage();
    this.recognition.start();
  }

  stopRecording() {
    this.isRecording = false;
    if (this.activeMicButton) {
      this.activeMicButton.classList.remove('recording-active');
    }
    if (this.recognition) {
      this.recognition.stop();
    }
    this.activeMicButton = null;
    this.activeTextarea = null;
  }

  getActiveLanguage() {
    const mode = document.querySelector('.lang-toggle-btn.active')?.dataset.mode || 'EN';
    const langMap = { 'EN': 'en-US', 'EN-CN': 'zh-CN', 'EN-TH': 'th-TH', 'EN-KO': 'ko-KR' };
    return langMap[mode] || 'en-US';
  }

  saveNote(questionId, text) {
    const store = JSON.parse(localStorage.getItem(`eph_notes_${this.studyId}`) || '{}');
    store[questionId] = text;
    localStorage.setItem(`eph_notes_${this.studyId}`, JSON.stringify(store));
  }

  loadSavedNotes() {
    const store = JSON.parse(localStorage.getItem(`eph_notes_${this.studyId}`) || '{}');
    Object.keys(store).forEach(qId => {
      const el = document.querySelector(`textarea[data-question-id="${qId}"]`);
      if (el) el.value = store[qId];
    });
  }

  exportNotesMarkdown() {
    const store = JSON.parse(localStorage.getItem(`eph_notes_${this.studyId}`) || '{}');
    let md = `# EPH Ephesians Study Notes - ${this.studyId}\nExported: ${new Date().toLocaleString()}\n\n`;
    Object.keys(store).forEach(qId => {
      md += `### ${qId.toUpperCase()}\n${store[qId]}\n\n`;
    });
    
    const blob = new Blob([md], { type: 'text/markdown' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `${this.studyId}_notes.md`;
    a.click();
  }
}
```

## 8. Standardization & Quality Assurance Checklist

Prior to publishing any new study module built with this specification, complete the following validation checklist:

- **Multilingual Rendering Verification**: Verify that English, Chinese, Thai, and Korean scripts render without overlapping text or clipped ascenders/descenders across mobile viewport sizes (320px to 428px).
- **Voice-to-Text Speech Testing**: Test speech recognition performance in quiet and noisy environments, verifying that interim and final transcripts append cleanly without duplicating existing user text.
- **Offline Persistence Check**: Disconnect device network, enter notes across multiple questions, refresh browser, and verify that all note data persists in `localStorage`.
- **Export Data Integrity**: Export note files in Markdown, JSON, and Text formats, confirming that all 15 question responses are properly serialized with correct headers and timestamps.
- **Touch Target Accessibility**: Measure all interactive buttons, microphone icons, and language toggles to ensure a minimum 48x48px tap area.