# Pnwpyx Documentation

A modern, easy-to-use Python wrapper for the Politics & War GraphQL API. Pnwpyx is designed to be intuitive and highly customizable, allowing you to fetch exactly the data you need with minimal effort.

## Table of Contents

- [[Installation](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#installation)](#installation)
- [[Quick Start](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#quick-start)](#quick-start)
- [[Authentication](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#authentication)](#authentication)
- [[Basic Usage](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#basic-usage)](#basic-usage)
- [[API Reference](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#api-reference)](#api-reference)
  - [[Queries](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#queries)](#queries)
  - [[Mutations](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#mutations)](#mutations)
  - [[Subscriptions](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#subscriptions)](#subscriptions)
- [[Field Customization](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#field-customization)](#field-customization)
- [[Pagination](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#pagination)](#pagination)
- [[Error Handling](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#error-handling)](#error-handling)
- [[Examples](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#examples)](#examples)
- [[Contributing](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#contributing)](#contributing)
- [[License](https://claude.ai/chat/7b9bda82-2220-4226-bb05-11ca631da945#license)](#license)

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
3. Generate both an API key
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

## API Reference

### Queries

Pnwpyx provides methods for all major GraphQL queries available in the Politics & War API.

#### Nations

```python
get_nations(
    ids: List[int] = None,
    alliance_ids: List[int] = None,
    min_score: float = None,
    max_score: float = None,
    vmode: bool = None,
    page: int = 1,
    fields: str = NATION_FIELDS,
    paginator: bool = True
)
```

**Parameters:**
- `ids`: List of specific nation IDs to fetch
- `alliance_ids`: Filter nations by alliance membership
- `min_score`: Minimum nation score
- `max_score`: Maximum nation score
- `vmode`: Filter by vacation mode status
- `page`: Page number for pagination
- `fields`: Custom field selection (see Field Customization)
- `paginator`: Whether to include pagination info

**Example:**
```python
# Get all nations in alliance 1234 with score between 1000-5000
nations = client.get_nations(
    alliance_ids=[1234],
    min_score=1000,
    max_score=5000
)

# Get specific nations by ID
specific_nations = client.get_nations(ids=[12345, 67890])
```

#### Alliances

```python
get_alliances(
    ids: List[int] = None,
    min_score: float = None,
    max_score: float = None,
    page: int = 1,
    fields: str = ALLIANCE_FIELDS,
    paginator: bool = True
)
```

**Example:**
```python
# Get top alliances by score
top_alliances = client.get_alliances(min_score=50000)

# Get specific alliance
my_alliance = client.get_alliances(ids=[1234])
```

#### Game Information

```python
get_game_info(fields: str = GAME_INFO_FIELDS)
```

**Example:**
```python
game_info = client.get_game_info()
print(f"Game date: {game_info['game_date']}")
print(f"Global radiation: {game_info['radiation']['global']}")
```

#### Other Query Methods

- `get_trades()` - Fetch trade data
- `get_wars()` - Fetch war information
- `get_bounties()` - Fetch bounty data
- `get_colors()` - Fetch color bonus information
- `get_trade_prices()` - Get current market prices
- `get_war_attacks()` - Fetch war attack data
- `get_treaties()` - Fetch treaty information
- `get_bankrecs()` - Fetch bank record data
- `get_cities()` - Fetch city data

### Mutations

Mutations allow you to perform actions that modify game state. **Note:** Mutations require a valid bot key and appropriate permissions.

#### Alliance Bank Operations

```python
# Deposit resources into alliance bank
result = client.alliance_bank_deposit(
    money=1000000,
    coal=500,
    oil=300,
    note="Weekly contribution"
)
```

#### Military Actions

```python
# Launch a military attack
attack_result = client.attack(
    nation_id=12345,
    attack_type="GROUND"  # Options: GROUND, NAVAL, AIRVS_AIRCRAFT, etc.
)
```

#### General Mutation Method

For mutations not explicitly implemented:

```python
result = client._execute_mutation(
    name="mutationName",
    params={"param1": "value1", "param2": "value2"},
    result_fields="id success message"
)
```

### Subscriptions

Pnwpyx supports real-time subscriptions using Pusher for live updates.

```python
# Initialize subscription client
subscriptions = client.subscriptions

# Generate channel string for nation updates
channel = subscriptions.get_channel_string(
    model="NATION",
    event="UPDATE",
    filters={"alliance_id": [1234]}
)
```

## Field Customization

Pnwpyx allows you to customize which fields are returned in your queries to optimize performance and reduce bandwidth usage.

### Default Field Sets

The library provides several pre-defined field sets:

```python
from pnwpyx.api.queries import (
    NATION_FIELDS,
    ALLIANCE_FIELDS, 
    WAR_FIELDS,
    TRADE_FIELDS,
    CITY_FIELDS
)
```

### Custom Fields

```python
# Define custom fields for nations
custom_nation_fields = """
    id
    nation_name
    leader_name
    score
    alliance {
        id
        name
        acronym
    }
    cities {
        id
        name
        infrastructure
    }
"""

# Use custom fields in query
nations = client.get_nations(
    ids=[12345],
    fields=custom_nation_fields
)
```

### Available Field Categories

#### Nation Fields
- Basic info: `id`, `nation_name`, `leader_name`, `continent`, `color`
- Alliance info: `alliance_id`, `alliance_position`, `alliance { ... }`
- Military: `soldiers`, `tanks`, `aircraft`, `ships`, `missiles`, `nukes`, `spies`
- Resources: `money`, `coal`, `oil`, `uranium`, `iron`, `bauxite`, `lead`, etc.
- Cities: `cities { ... }`, `num_cities`
- Policies: `domestic_policy`, `war_policy`, `economic_policy`, `social_policy`
- Projects: `bauxite_works`, `iron_works`, `arms_stockpile`, etc.

#### Alliance Fields
- Basic info: `id`, `name`, `acronym`, `score`, `color`, `rank`
- Relations: `treaties { ... }`, `nations { ... }`
- Finance: `bankrecs { ... }`, `taxrecs { ... }`

#### War Fields
- Basic info: `war_id`, `date`, `reason`, `war_type`
- Status: `ground_control`, `air_superiority`, `naval_blockade`
- Participants: `attacker_id`, `defender_id`, `attacker_alliance_id`

## Pagination

Most query methods support pagination for handling large datasets efficiently.

### Using Pagination

```python
# Get first page of nations
page1 = client.get_nations(page=1, paginator=True)

# Access pagination info
pagination_info = page1.get('paginatorInfo', {})
print(f"Current page: {pagination_info['currentPage']}")
print(f"Total pages: {pagination_info['lastPage']}")
print(f"Has more pages: {pagination_info['hasMorePages']}")

# Get actual data
nations_data = page1.get('data', [])

# Iterate through all pages
page = 1
all_nations = []
while True:
    result = client.get_nations(page=page, paginator=True)
    nations_data = result.get('data', [])
    all_nations.extend(nations_data)
    
    if not result.get('paginatorInfo', {}).get('hasMorePages', False):
        break
    page += 1
```

### Disabling Pagination

```python
# Get data without pagination info (returns only the data array)
nations = client.get_nations(paginator=False)
```

## Error Handling

Pnwpyx provides comprehensive error handling for API issues.

### Checking for Errors

```python
nations = client.get_nations(ids=[12345])

if nations is None:
    print("An error occurred during the request")
else:
    # Process successful response
    for nation in nations.get('data', []):
        print(nation['nation_name'])
```

### Using Utility Functions

```python
from pnwpyx.utils import join_errors

# Make API call
response = client.api.execute_query(query)

# Check for errors
if response.get("errors"):
    error_message = join_errors(response)
    print(f"API Error: {error_message}")
```

### Common Error Types

- **Authentication Errors**: Invalid API key or bot key
- **Rate Limiting**: Too many requests in a short period
- **Invalid Parameters**: Malformed query parameters
- **Permission Errors**: Insufficient permissions for mutations
- **Network Errors**: Connection issues or timeouts

## Examples

### Example 1: Alliance Member Analysis

```python
from pnwpyx import Pnwpyx
import os

client = Pnwpyx(
    api_key=os.getenv("PNW_API_KEY"),
    bot_key=os.getenv("PNW_BOT_KEY")
)

# Get alliance members
alliance_id = 1234
members = client.get_nations(alliance_ids=[alliance_id])

if members:
    total_score = 0
    active_members = 0
    
    for member in members.get('data', []):
        total_score += member['score']
        if member['last_active'] == '0':  # Active today
            active_members += 1
    
    print(f"Alliance Total Score: {total_score:,}")
    print(f"Active Members: {active_members}")
    print(f"Average Score: {total_score / len(members['data']):,.2f}")
```

### Example 2: Market Analysis

```python
# Get current trade prices
prices = client.get_trade_prices()
if prices:
    price_data = prices['data'][0]  # Latest prices
    print(f"Coal: ${price_data['coal']:,.2f}")
    print(f"Oil: ${price_data['oil']:,.2f}")
    print(f"Food: ${price_data['food']:,.2f}")

# Get recent trades for a specific resource
recent_trades = client.get_trades(resource="coal")
if recent_trades:
    for trade in recent_trades['data'][:10]:  # Last 10 trades
        print(f"{trade['qty']} coal at ${trade['price']:,.2f} each")
```

### Example 3: War Monitoring

```python
# Monitor active wars
active_wars = client.get_wars(min_turns=1, max_turns=100)

if active_wars:
    for war in active_wars['data']:
        attacker = war['attacker_id']
        defender = war['defender_id']
        turns_left = war['turns_left']
        
        print(f"War {war['war_id']}: Nation {attacker} vs {defender}")
        print(f"Turns remaining: {turns_left}")
        print(f"Ground control: {war['ground_control']}")
        print("---")
```

### Example 4: Custom Field Usage

```python
# Define minimal fields for performance
minimal_nation_fields = """
    id
    nation_name
    leader_name
    score
    last_active
"""

# Get large dataset with minimal data
nations = client.get_nations(
    min_score=0,
    fields=minimal_nation_fields,
    paginator=False
)

# Process quickly with less data transfer
for nation in nations:
    if nation['last_active'] == '0':  # Active today
        print(f"{nation['nation_name']} (Score: {nation['score']})")
```

### Example 5: Banking Operations

```python
# Deposit resources to alliance bank
deposit_result = client.alliance_bank_deposit(
    money=5000000,
    coal=1000,
    oil=500,
    uranium=100,
    note="Monthly contribution from automated system"
)

if deposit_result:
    print(f"Deposit successful: {deposit_result['id']}")
    print(f"Note: {deposit_result['note']}")
else:
    print("Deposit failed - check your bot key permissions")
```

## Advanced Features

### Custom API Endpoints

If you need to use custom GraphQL queries not covered by the standard methods:

```python
custom_query = """
    query CustomQuery($nation_id: Int!) {
        nation(id: $nation_id) {
            id
            nation_name
            wars {
                war_id
                date
                war_type
            }
        }
    }
"""

variables = {"nation_id": 12345}
result = client.api.execute_query(custom_query, variables)
```

### Batch Operations

```python
# Get multiple specific nations efficiently
nation_ids = [12345, 67890, 11111, 22222]
batch_size = 50  # API limit

all_nations = []
for i in range(0, len(nation_ids), batch_size):
    batch = nation_ids[i:i + batch_size]
    nations = client.get_nations(ids=batch)
    if nations:
        all_nations.extend(nations.get('data', []))
```

### Rate Limiting Considerations

```python
import time

def safe_api_call(func, *args, **kwargs):
    """Wrapper to handle rate limiting gracefully"""
    try:
        result = func(*args, **kwargs)
        if result is None:
            print("Rate limited - waiting 60 seconds...")
            time.sleep(60)
            return func(*args, **kwargs)
        return result
    except Exception as e:
        print(f"API call failed: {e}")
        return None

# Use the wrapper
nations = safe_api_call(client.get_nations, ids=[12345])
```

## Best Practices

### 1. Environment Variables
Always store your API keys in environment variables, never in code:

```python
import os
from dotenv import load_dotenv

load_dotenv()
API_KEY = os.getenv("PNW_API_KEY")
BOT_KEY = os.getenv("PNW_BOT_KEY")

if not API_KEY or not BOT_KEY:
    raise ValueError("Missing required environment variables")
```

### 2. Field Optimization
Only request the fields you actually need:

```python
# Bad - requests all fields
nations = client.get_nations(ids=[12345])

# Good - requests only needed fields
custom_fields = "id nation_name score last_active"
nations = client.get_nations(ids=[12345], fields=custom_fields)
```

### 3. Error Handling
Always check for errors before processing data:

```python
result = client.get_nations(ids=[12345])
if result is None:
    print("Request failed")
    return

data = result.get('data', [])
if not data:
    print("No nations found")
    return

# Process data...
```

### 4. Pagination for Large Datasets
Use pagination when dealing with large amounts of data:

```python
def get_all_nations_in_alliance(client, alliance_id):
    all_nations = []
    page = 1
    
    while True:
        result = client.get_nations(
            alliance_ids=[alliance_id],
            page=page,
            paginator=True
        )
        
        if not result or not result.get('data'):
            break
            
        all_nations.extend(result['data'])
        
        if not result.get('paginatorInfo', {}).get('hasMorePages', False):
            break
            
        page += 1
    
    return all_nations
```

### 5. Respect Rate Limits
Be mindful of API rate limits and implement appropriate delays:

```python
import time
from datetime import datetime, timedelta

class RateLimiter:
    def __init__(self, max_requests=60, time_window=60):
        self.max_requests = max_requests
        self.time_window = time_window
        self.requests = []
    
    def wait_if_needed(self):
        now = datetime.now()
        # Remove old requests outside the time window
        self.requests = [req_time for req_time in self.requests 
                        if now - req_time < timedelta(seconds=self.time_window)]
        
        if len(self.requests) >= self.max_requests:
            sleep_time = self.time_window - (now - self.requests[0]).total_seconds()
            if sleep_time > 0:
                print(f"Rate limit reached. Waiting {sleep_time:.1f} seconds...")
                time.sleep(sleep_time)
        
        self.requests.append(now)

# Usage
rate_limiter = RateLimiter()

for nation_id in large_nation_list:
    rate_limiter.wait_if_needed()
    nation = client.get_nations(ids=[nation_id])
    # Process nation...
```

## Troubleshooting

### Common Issues

**1. "API key and Bot key cannot be empty" Error**
- Ensure both API_KEY and BOT_KEY environment variables are set
- Check that your .env file is in the correct location
- Verify that python-dotenv is installed and load_dotenv() is called

**2. Empty or None Results**
- Check your query parameters (IDs might not exist)
- Verify your API key has the necessary permissions
- Ensure you're not hitting rate limits

**3. Mutation Failures**
- Verify your bot key is valid and has appropriate permissions
- Check that you're not trying to perform actions your nation can't do
- Ensure all required parameters are provided

**4. Timeout Errors**
- Reduce the amount of data requested per call
- Implement retry logic with exponential backoff
- Check your internet connection

### Debug Mode

Enable debug output to troubleshoot issues:

```python
import logging

# Enable debug logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

# Add debug prints to your code
result = client.get_nations(ids=[12345])
logger.debug(f"API response: {result}")
```

## Contributing

Contributions are welcome! Here's how you can help:

### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/your-username/pnwpyx.git
cd pnwpyx

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -e .
pip install pytest pytest-cov black flake8
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=pnwpyx

# Run specific test file
pytest tests/test_queries.py
```

### Code Style

This project uses Black for code formatting:

```bash
# Format code
black src/

# Check formatting
black --check src/

# Lint code
flake8 src/
```

### Submitting Changes

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and add tests
4. Ensure all tests pass and code is formatted
5. Commit with a clear message: `git commit -m "Add feature X"`
6. Push to your fork: `git push origin feature-name`
7. Submit a pull request

## License

This project is licensed under the GNU General Public License v3.0. See the [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE) file for details.

### What this means:
- You can freely use, modify, and distribute this software
- Any derivative works must also be licensed under GPL v3.0
- You must provide source code for any distributed modifications
- There is no warranty for this software

## Support

### Getting Help

- **Documentation**: This file covers most use cases
- **Issues**: Report bugs or request features on [[GitHub Issues](https://github.com/your-username/pnwpyx/issues)](https://github.com/your-username/pnwpyx/issues)
- **Discussions**: Ask questions in [[GitHub Discussions](https://github.com/your-username/pnwpyx/discussions)](https://github.com/your-username/pnwpyx/discussions)

### API Documentation

- [[Politics & War API Documentation](https://politicsandwar.com/api/)](https://politicsandwar.com/api/)
- [[GraphQL Schema Documentation](https://politicsandwar.com/api/graphql)](https://politicsandwar.com/api/graphql)

### Version History

- **0.2.0**: Added comprehensive query support, mutations, and subscriptions
- **0.1.0**: Initial release with basic nation and alliance queries

---

*This documentation is for pnwpyx version 0.2.0. For the latest updates and changes, check the project's GitHub repository.*