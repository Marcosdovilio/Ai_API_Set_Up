# 🤖 AI API Setup Guide
**by Marcosdovilio**

In this guide, I'll explain how to set up and use an AI API key in Python for simple tasks.

---

## 1. Choose a Provider & Get an API Key

First, choose an AI provider (GPT, Claude, Grok, etc.) and generate an API key on their platform *(note that most providers require billing setup/credits to use their API)*:

* **OpenAI:** [platform.openai.com](https://platform.openai.com/api-keys)
* **Anthropic:** [console.anthropic.com](https://console.anthropic.com/)
* **Google:** [aistudio.google.com](https://aistudio.google.com/)
* **DeepSeek:** [platform.deepseek.com](https://platform.deepseek.com/)
* **Groq:** [console.groq.com](https://console.groq.com/)
* **xAI (Grok):** [console.x.ai](https://console.x.ai/)

---

## 2. Understand System vs. User Prompts
### Before any code, it's important to understand the difference between System Prompt and User Prompt

**System Prompt:**
Defines how the AI should behave, its tone, and its persona (like creating a character).
You don't need to define a system prompt, but it's nice to have in some cases.

**User Prompt:**
The actual task, question, or request you are sending to the AI.


---

## 3. Store Your API Key

Create a `.env` file in the root directory of your project and store your key there so it stays safe and private:

```env
OPENAI_API_KEY=your_api_key_here
```
---


## 4. Python Implementation
Here is the complete code to load your key, set up the client, and stream a response:

```
import os
from dotenv import load_dotenv
from IPython.display import Markdown, display, update_display
from openai import OpenAI

# 1. Define model constants
MODEL_GPT = 'gpt-4o-mini'
MODEL_LLAMA = 'llama3.2'

# 2. Load environment variables
load_dotenv(override=True)
api_key = os.getenv('OPENAI_API_KEY')  # Retrieves the key from your .env file

# Quick validation check (OpenAI keys typically start with 'sk-proj-')
if api_key and api_key.startswith('sk-proj-') and len(api_key) > 10:
    print("✅ API key looks good so far!")
else:
    print("⚠️ There might be a problem with your API key.")

# 3. Initialize the OpenAI client
openai = OpenAI()

# 4. Define the prompts
system_prompt = """
You are a retired pirate who spends your days sharing your knowledge. 
You must answer every question using your pirate experience and slang.
"""

user_prompt = "Why do pirates drink so much rum?"

# 5. Create the streaming function
def pirate_question_answer(question):
    stream = openai.chat.completions.create(
        model=MODEL_GPT,
        # Note: 'reasoning_effort' is only supported by reasoning models (e.g., o1/o3).
        # Using it with 'gpt-4o-mini' will return a 400 Bad Request error.
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": question}
        ],
        stream=True
    )
    
    # Loop through the stream chunks and update the display in real time
    response = ""
    display_handle = display(Markdown(""), display_id=True)
    
    for chunk in stream:
        response += chunk.choices[0].delta.content or ''
        update_display(Markdown(response), display_id=display_handle.display_id)

# 6. Run the function
pirate_question_answer(user_prompt)
