## Installation

Install pnwpyx using pip:

```bash
pip install pnwpyx
```

### Dependencies

Pnwpyx requires the following packages:
- `requests` - for HTTP requests
- `python-dotenv` - for environment variable management
- `pusher` - for real-time subscriptions

## Quick Start

```python
import os
from dotenv import load_dotenv
from pnwpyx import Pnwpyx

# Load environment variables
load_dotenv()
API_KEY = os.getenv("PNW_API_KEY")
BOT_KEY = os.getenv("PNW_BOT_KEY")

# Initialize the client
client = Pnwpyx(api_key=API_KEY, bot_key=BOT_KEY)

# Get nation data
nations = client.get_nations(ids=[12345])
if nations:
    for nation in nations.get('data', []):
        print(f"Nation: {nation['nation_name']}")
        print(f"Leader: {nation['leader_name']}")
        print(f"Score: {nation['score']}")
```

## Authentication

Pnwpyx requires two authentication keys from Politics & War:

1. **API Key**: Your standard API key for making queries
2. **Bot Key**: Your bot key for making mutations and accessing advanced features

### Getting Your Keys

1. Visit the Politics & War website
2. Go to your account settings
3. Generate both an API key and a Bot key
4. Store them securely (preferably in environment variables)

### Environment Variables

Create a `.env` file in your project root:

```env
PNW_API_KEY=your_api_key_here
PNW_BOT_KEY=your_bot_key_here
```

## Basic Usage

### Initializing the Client

```python
from pnwpyx import Pnwpyx

client = Pnwpyx(api_key="your_api_key", bot_key="your_bot_key")
```

### Making Your First Query

```python
# Get basic game information
game_info = client.get_game_info()
print(f"Current game date: {game_info['game_date']}")

# Get nation data with filtering
nations = client.get_nations(
    min_score=1000, 
    max_score=5000, 
    alliance_ids=[1234]
)
```

