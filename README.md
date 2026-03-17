# Recruitment Drive Voice Form

A Streamlit recruitment-form assistant that asks candidates questions conversationally, confirms each answer before saving it, and generates local JSON, CSV, and PDF outputs once the form is complete.

## Project Structure

```text
app.py
recruitment_app/
  app.py
  config.py
  conversation.py
  schema.py
  state.py
  services/
    export_service.py
    openai_service.py
  ui/
    components.py
    styles.py
```

- `app.py` is now only the Streamlit entrypoint.
- `recruitment_app/app.py` composes the screen and flow.
- `recruitment_app/conversation.py` handles recruiter questioning and confirmation.
- `recruitment_app/services/openai_service.py` contains OpenAI calls.
- `recruitment_app/services/export_service.py` handles JSON/CSV/PDF generation.
- `recruitment_app/ui/` contains UI pieces and styling.

## Features

- Friendly, professional recruiter-style conversation
- Mic toggle for typed or spoken input
- OpenAI speech transcription and AI voice playback
- Confirmation step before each field is committed
- Live form preview and manual edits
- Local submission export to JSON, CSV, and PDF
- Floating recruiter robot guide

## Form Fields

- Full name
- Phone
- Email
- City
- Years of experience
- Skills
- Current company
- Current role
- Expected salary
- Notice period
- Preferred location
- Willing to relocate
- Education

## Setup

1. Create a virtual environment and install dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Add your OpenAI API key in `.streamlit/secrets.toml`:

```toml
OPENAI_API_KEY = "your_api_key_here"
```

3. Run the app:

```powershell
streamlit run app.py
```

## Notes

- The app stores generated submission files in the local `submissions/` folder.
- The voice workflow uses OpenAI transcription and OpenAI speech synthesis for a reliable Streamlit-first v1 implementation.
- The right panel can be edited manually before final submission if the recruiter or candidate wants to correct anything quickly.
