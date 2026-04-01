# Medical Expert System (Medexp)

## Overview

**Medical Expert System** is an intelligent medical diagnosis chatbot that uses expert system rules to assist users in identifying potential diseases based on reported symptoms. The system analyzes symptom combinations and matches them against a knowledge base of 19 common medical conditions to provide probable diagnoses along with descriptions and treatment recommendations.

This is an educational and informational tool designed to help users understand potential health conditions. **Note: This system is NOT a substitute for professional medical advice. Always consult with qualified healthcare professionals for accurate diagnosis and treatment.**

## Tech Stack

### Backend
- **Python 3.x**
- **Flask** - Web framework for building REST API endpoints
- **Experta** - Python library for building expert systems using forward chaining inference

### Frontend
- **HTML5** - Markup structure
- **CSS3** - Styling with modern gradients and animations
- **JavaScript (jQuery)** - Client-side interactions and chatbot UI logic
- **jQuery mCustomScrollbar** - Custom scrollbar plugin for chat messages

### Data Storage
- **Plain Text Files** - Disease information stored in organized text files

## Project Structure

```
medexpsys/
├── README.md                          # This file
├── medexp.py                          # Main Flask app with expert system engine
├── diseases.txt                       # List of all 19 supported diseases
├── Disease descriptions/              # Folder containing disease descriptions
│   ├── Alzheimers.txt
│   ├── Arthritis.txt
│   ├── Asthma.txt
│   ├── ... (19 diseases total)
│   └── Tuberculosis.txt
├── Disease symptoms/                   # Folder containing symptoms for each disease
│   ├── Alzheimers.txt
│   ├── Arthritis.txt
│   ├── ... (binary yes/no format)
│   └── Tuberculosis.txt
├── Disease treatments/                 # Folder containing treatment info for each disease
│   ├── Alzheimers.txt
│   ├── Arthritis.txt
│   ├── ... (treatment recommendations)
│   └── Tuberculosis.txt
└── Templates/                         # Web interface files
    ├── diagnose.html                  # Main chatbot interface
    ├── script.js                      # Frontend JavaScript logic
    └── static/                        # Static assets folder (CSS, images, etc.)
```

### Key Files

- **medexp.py**: Flask application with Experta expert system engine
  - Loads disease data from text files
  - Contains inference rules for symptom-to-disease mapping
  - Provides API endpoints for diagnosis
  - 13 primary symptoms evaluated across 19 diseases

- **diseases.txt**: Simple list of disease names (one per line)

- **Disease descriptions/**: Medical information about each disease

- **Disease symptoms/**: Binary symptom data (yes/no) for each disease

- **Disease treatments/**: Recommended treatments and medications

- **diagnose.html**: Interactive chatbot interface with modern UI

- **script.js**: Client-side logic for message handling and API calls

## Supported Diseases

The system can diagnose the following 19 diseases:

1. Jaundice
2. Alzheimer's
3. Arthritis
4. Tuberculosis
5. Asthma
6. Sinusitis
7. Epilepsy
8. Heart Disease
9. Diabetes
10. Glaucoma
11. Hyperthyroidism
12. Heat Stroke
13. Hypothermia
14. Pneumonia
15. Meningitis
16. Influenza
17. Dehydration
18. Strep Throat
19. Migraine

## Evaluated Symptoms

The expert system evaluates the following 13 symptoms:

1. Headache
2. Back pain
3. Chest pain
4. Cough
5. Fainting
6. Fatigue
7. Sunken eyes
8. Low body temperature
9. Restlessness
10. Sore throat
11. Fever
12. Nausea
13. Blurred vision

## Installation & Setup

### Prerequisites
- Python 3.6 or higher
- pip (Python package manager)

### Local Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd medexpsys
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   # On Windows
   python -m venv venv
   venv\Scripts\activate

   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install flask experta
   ```

4. **Run the application**
   ```bash
   python medexp.py
   ```

5. **Access the application**
   - Open your web browser and navigate to `http://localhost:5000`
   - The chatbot interface will load, ready for diagnosis queries

## How to Use

### Step-by-Step Guide

1. **Start the Application**: Run `python medexp.py` and open the interface in your browser

2. **Answer Symptom Questions**: The chatbot will present you with 13 yes/no questions about various symptoms

3. **Provide Your Responses**: Click or type your responses for each symptom

4. **Receive Diagnosis**: After answering all questions, the system will:
   - Match your symptom profile against the knowledge base
   - Return the most probable disease
   - Provide a medical description of the condition
   - Suggest common treatments and medications

5. **Review Information**: Read through the provided information about the diagnosed condition

6. **Seek Professional Help**: Use this information as a starting point for consultation with a healthcare professional

### Key Features

✅ **Intelligent Symptom Matching** - Expert system uses forward chaining inference to match symptom combinations

✅ **Comprehensive Medical Data** - Includes descriptions and treatment information for 19 diseases

✅ **User-Friendly Chatbot Interface** - Conversational yes/no format makes diagnosis accessible

✅ **Multiple Information Levels** - Get disease descriptions and treatment recommendations

✅ **Fast Response Time** - Real-time diagnosis based on user inputs

## How the Expert System Works

The application uses the **Experta** framework to implement an expert system that:

1. **Initializes Facts** - Creates fact objects for the 13 symptoms
2. **Applies Rules** - Uses forward chaining to match symptom combinations against disease patterns
3. **Inference Engine** - Automatically fires rules when symptom facts are asserted
4. **Returns Results** - Identifies the disease whose symptom profile matches best
5. **Retrieves Data** - Pulls description and treatment data from text files

## Environment Variables

Currently, this application does not require environment variables. All configuration is handled through:
- File paths (relative to project root)
- Flask's default settings (debug mode can be enabled in `medexp.py`)
- Port (defaults to localhost:5000)

### Optional Configuration (in medexp.py)

```python
app.debug = True  # Enable debug mode for development
app.run(host='0.0.0.0', port=5000)  # Change host/port as needed
```

## Available Scripts

Currently, no npm or build scripts are used. The application runs directly with Python:

```bash
# Start the Flask development server
python medexp.py

# Run with Flask CLI (alternative)
flask run
```

## File Format Requirements

### diseases.txt
- One disease name per line
- Plain text format
- Must match folder names in Disease descriptions/, Disease symptoms/, and Disease treatments/

### Disease Description Files
- Plain text (.txt) files
- Contains medical information about the disease
- Can include diagnostic criteria and background information

### Disease Symptom Files
- Plain text (.txt) files
- 13 lines, one per symptom
- Each line contains either "yes" or "no"
- Order must match symptom_data array in medexp.py

### Disease Treatment Files
- Plain text (.txt) files
- Contains recommended medications and treatment procedures
- Free-form text format

## License

This project is provided as-is for educational purposes. Modify and use according to your needs.

## Disclaimer

**IMPORTANT**: This Medical Expert System is an educational tool and should **NOT** be used for self-diagnosis or as a substitute for professional medical advice. Always consult with qualified healthcare professionals, doctors, or medical specialists for:

- Accurate medical diagnosis
- Treatment recommendations
- Medical emergencies
- Any health concerns or symptoms

The authors and maintainers of this system are not responsible for any medical decisions made based on its output.

## Contributing

To extend the disease database:

1. Add the disease name to `diseases.txt`
2. Create corresponding files in:
   - `Disease descriptions/DiseaseName.txt`
   - `Disease symptoms/DiseaseName.txt` (13 yes/no entries)
   - `Disease treatments/DiseaseName.txt`
3. Add new inference rules in `medexp.py` for symptom-to-disease mapping
4. Test the new disease in the chatbot interface

## Author Notes

This system demonstrates:
- Expert system design using forward chaining
- Rule-based inference engines
- Integration of Python backend with web frontend
- Medical knowledge representation
- Flask REST API development

---

**Need help?** Check your symptoms through the chatbot interface or consult with a healthcare professional for accuracy and personalized medical advice.
