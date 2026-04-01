# Daily AI Intelligence Briefing

Compiles daily AI industry intelligence from Aligned News API.

## Installation

```bash
cd ~/.openclaw/workspace/skills
git clone https://github.com/yourusername/daily-ai-briefing.git
```

Add to `~/.openclaw/openclaw.json`:
```json
{
  "tools": {
    "alsoAllow": ["daily-ai-briefing"]
  }
}
```

## Configuration

```bash
export ALIGNED_NEWS_API_KEY=your_key_here
```

## Usage

Say: **"Give me today's briefing"**

## Features

- Fetches latest AI news
- Structures: Top Stories + Context  
- Saves to `~/daily-briefings/`

## License

MIT © Phil Sledge Studios