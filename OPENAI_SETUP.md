npm run# OpenAI API Setup for AI Erik

## Problem
The AI Erik chat is currently using pre-generated responses instead of calling the OpenAI API because the API key is not configured.

## Solution
You need to set up your OpenAI API key to enable real AI responses.

## Step-by-Step Setup

### 1. Get an OpenAI API Key

1. **Go to OpenAI**: Visit [https://platform.openai.com/](https://platform.openai.com/)
2. **Sign up/Login**: Create an account or log in
3. **Navigate to API Keys**: Go to your account settings → API Keys
4. **Create New Key**: Click "Create new secret key"
5. **Copy the Key**: Save the API key (it starts with `sk-`)

### 2. Create Environment File

Create a `.env` file in your `project` directory with the following content:

```env
# Supabase Configuration
VITE_SUPABASE_URL=https://ywfnhoarhaamacwnilii.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inl3Zm5ob2FyaGFhbWFjd25pbGlpIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTM3NDk0NjUsImV4cCI6MjA2OTMyNTQ2NX0.z1brOS4QqdXfz8-U34iB--4fkATPXrGFHkqlbPhdTcY

# OpenAI Configuration
VITE_OPENAI_API_KEY=sk-your-actual-api-key-here
```

**Replace `sk-your-actual-api-key-here` with your actual OpenAI API key.**

### 3. Restart the Development Server

After creating the `.env` file:

1. **Stop the server**: Press `Ctrl+C` in your terminal
2. **Restart**: Run `npm run dev` again
3. **Check console**: Open browser dev tools and check the console for API key status

### 4. Verify Setup

1. **Open the app** in your browser
2. **Open Developer Tools** (F12)
3. **Go to Console tab**
4. **Send a message** in the AI Erik chat
5. **Look for these console messages**:
   - `OpenAI API Key check: { hasKey: true, keyValue: "sk-1234567...", isDefault: false }`
   - `OpenAI client available - calling API`

## Troubleshooting

### If you see "OpenAI API key not configured":
- Check that your `.env` file is in the correct location (`project/.env`)
- Verify the API key is correct and starts with `sk-`
- Restart the development server after creating the file

### If you see API errors:
- Check your OpenAI account for billing/credits
- Verify the API key has the correct permissions
- Check the console for specific error messages

### If the server won't restart:
- Make sure the `.env` file syntax is correct (no spaces around `=`)
- Check that the file is saved with the correct name (`.env`, not `.env.txt`)

## Cost Considerations

- **OpenAI API costs**: Approximately $0.002 per 1K tokens
- **Typical chat response**: ~200-400 tokens
- **Estimated cost per conversation**: $0.001-0.002
- **Monthly cost for active users**: $5-20 depending on usage

## Security Notes

- **Never commit your API key** to version control
- **The `.env` file is already in `.gitignore`** to prevent accidental commits
- **API keys are client-side** in Vite apps (this is normal for frontend apps)
- **Consider rate limiting** for production use

## Testing the AI

Once configured, test the AI by:

1. **Send a simple message**: "I'm struggling with my relationship"
2. **Check for unique responses**: Each response should be different
3. **Test conversation flow**: The AI should remember previous messages
4. **Verify tone**: Responses should match Erik's coaching style

## Fallback System

The app has a robust fallback system:
1. **OpenAI API** (primary)
2. **Pattern-based responses** (if API fails)
3. **Generic fallback responses** (if patterns don't match)

This ensures the chat always works, even if the API is down.

## Next Steps

After setting up the API key:
1. Test the chat functionality
2. Monitor API usage in your OpenAI dashboard
3. Consider setting up usage alerts
4. Test with different types of messages to ensure quality responses 