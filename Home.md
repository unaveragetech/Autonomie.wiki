# Autonomie - AI-Enhanced User Interaction Engine

## Overview
Autonomie is an advanced Python-based system that combines user interaction recording, AI analysis, and automation capabilities. It's designed to observe, learn from, and enhance user activities through intelligent screen analysis and event processing.

## Core Components

### 1. Recording System
- **Event Capture**: Records keyboard and mouse interactions with precise timing
- **Context Awareness**: Tracks active windows and applications
- **Screenshot Integration**: Captures screen states during significant events
- **Playback Capabilities**: Allows review and replay of recorded sessions

### 2. AI Integration
- **Multiple AI Models**:
  - Chat Model (`llama3:latest`): Handles conversational analysis and user queries
  - Vision Model (`llava:latest`): Processes and analyzes screenshots
  - Analysis Model (`dorian2b/vera:latest`): Provides detailed event analysis
- **Intelligent Analysis**: Performs real-time analysis of user actions and screen content
- **Context-Aware Responses**: Generates insights based on current application state

### 3. User Interface
- **Modern GUI**: Built with tkinter, featuring a tabbed interface with:
  - Recording controls and status
  - Settings management
  - Recording library
- **Visual Feedback**: Includes progress indicators and status updates
- **Customizable Settings**: Configurable parameters for recording quality and AI behavior

## Current Features

### Recording Capabilities
- Real-time event capture with context preservation
- Screenshot management with configurable quality
- Organized recording storage and playback
- Export and import functionality

### AI Analysis Features
- Screen content analysis using vision AI
- Contextual chat interactions
- Pattern recognition in user behavior
- Automated response generation

### System Integration
- Cross-platform window tracking
- Configurable hotkeys
- Session persistence
- Error handling and logging

## Technical Requirements

### System Requirements
- Python 3.x
- Tesseract OCR
- Ollama AI framework

### Dependencies
- GUI: tkinter
- Input Handling: keyboard, mouse
- Image Processing: PIL, OpenCV
- OCR: pytesseract
- API Communication: requests

## Current Status
The system is currently in active development with core functionality implemented:
- ✅ Basic recording and playback
- ✅ AI model integration
- ✅ User interface
- ✅ Configuration management
- 🔄 Advanced analysis features (in progress)
- 🔄 Pattern recognition (in progress)

## Getting Started
1. Install required dependencies
2. Configure AI models through Ollama
3. Run the application using `python main.py`
4. Use F5 to start/stop recording (default hotkey)

## Future Development
- Enhanced pattern recognition
- Automated workflow generation
- Extended AI model support
- Advanced visualization tools
- Multi-session analysis capabilities

## Contributing
Contributions are welcome! Please refer to our contribution guidelines for more information on how to submit pull requests, report issues, or suggest improvements.