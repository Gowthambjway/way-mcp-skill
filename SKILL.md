# Way.com Automotive Services — MCP Skill

## Description

This skill enables Claude to search, compare, and book automotive services through Way.com's marketplace using MCP tools. It covers five verticals: parking, car wash, EV charging, gas stations, and auto repair & maintenance.

## When to Use

Activate this skill whenever a user mentions or implies any of the following:

- **Parking**: airport parking, daily/hourly/monthly parking, event parking, "where to park", "parking near [place]"
- **Car Wash**: car wash, auto wash, "wash my car", detailing
- **EV Charging**: EV charger, charging station, "charge my Tesla/EV", electric vehicle charging
- **Gas / Fuel**: gas station, fuel prices, "cheapest gas near", diesel, gas prices
- **Auto Repair & Maintenance**: oil change, tire shop, brake service, auto repair, "mechanic near", Jiffy Lube, car maintenance

Also activate when a user mentions Way.com directly, or asks to book any automotive service.

## MCP Server

- **Server URL**: `https://mcp.way.com/mcp`
- **Authentication**: OAuth 2.0 with Dynamic Client Registration (automatic — no user credentials needed for searching)
- **Transport**: Streamable HTTP

## Available Tools

### Search Tools (Read-Only)

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `parking_search` | User wants to find parking near a location | `query.lat`, `query.lon`, `filters.checkin`, `filters.checkout` |
| `parking_details` | User wants full info on a specific parking facility | `pathParams.listingId`, `filters.checkin`, `filters.checkout` |
| `parking_event_search` | User wants to find events at nearby venues | `query.lat`, `query.lon` |
| `parking_event_listings` | User wants parking options for a specific event | `pathParams.eventId` |
| `car_wash_search` | User wants to find car wash locations | `query.lat`, `query.lon` |
| `car_wash_details` | User wants wash packages, pricing, hours | `pathParams.listingId` |
| `ev_search` | User wants to find EV charging stations | `query.lat`, `query.lon` |
| `ev_details` | User wants charger specs, pricing, plug types | `pathParams.listingId` |
| `gas_search` | User wants to compare fuel prices | `query.lat`, `query.lon` |
| `gas_details` | User wants all fuel types, hours, amenities | `pathParams.listingId` |
| `rm_search` | User wants to find repair & maintenance shops | `query.lat`, `query.lon` |
| `rm_details` | User wants services, certifications, hours | `pathParams.listingId` |

### Booking Tool (Read + Write)

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `add_to_cart` | User wants to book/reserve a service | `listing.listingId`, `listing.serviceType`, `item.*` |

## Workflow: Search → Details → Book

Follow this three-step flow for the best user experience:

### Step 1: Search

When a user asks about a service, extract:
- **Location**: Convert to latitude/longitude. If the user says a city, airport code, or landmark, geocode it.
- **Dates/Times** (for parking): Extract check-in and check-out. Use format `YYYY-MM-DD HH:MM:SS`. The server handles relative dates like "next Friday" or "this weekend."
- **Service type**: Determine which search tool to call.

Call the appropriate `*_search` tool.

**Present results exactly as returned** — the server pre-formats results with ratings, prices, distances, and tags. Do not reformat, reorder, or summarize the listings.

### Step 2: Details

When a user asks for more info on a specific result (e.g., "tell me more about Express LAX"), call the corresponding `*_details` tool using the `listingId` from the search results.

For parking, pass the same check-in/check-out dates from the original search.

### Step 3: Book

When a user wants to book, call `add_to_cart` with:
- `listing.listingId` — from the search/details results
- `listing.serviceType` — `"PARKING"`, `"CAR_WASH"`, etc.
- `item.*` — specific item params (e.g., `parkingTypeId`, `checkin`, `checkout`)

The tool returns a checkout URL. Present it to the user so they can complete payment on Way.com.

## Important Guidelines

### Location Handling
- Always need latitude and longitude for searches
- If the user provides a city name, airport code (LAX, SFO, ORD), or address, geocode it to coordinates
- If no location is mentioned, ask the user where they're looking

### Date Handling (Parking)
- Parking searches require check-in and check-out dates
- If the user says "next week" or "April 5 to 10", convert to `YYYY-MM-DD HH:MM:SS` format
- If only a date is given without time, use reasonable defaults (10:00 AM check-in, 6:00 PM check-out)
- If dates are missing, ask the user

### Result Presentation
- **Always display results exactly as the MCP server returns them** — the formatting is intentional
- Do not convert results into tables, numbered lists, or other formats
- Do not reorder or filter results unless the user explicitly asks
- Mention the booking capability: "Say 'book [name]' to reserve"

### No Account Required
- Users do not need a Way.com account to search
- Booking generates a guest checkout link — no sign-up required
- This is a key selling point: "no app downloads, no sign-up, just ask and book"

### Multi-Service Queries
- If a user asks about multiple services (e.g., "I need parking and a car wash near SFO"), run multiple search tools in parallel
- Present each set of results clearly labeled by service type

## Example Interactions

**User**: "I'm flying out of LAX next Friday and coming back Sunday. Where should I park?"
**Action**: Call `parking_search` with LAX coordinates (33.9425, -118.4081), check-in next Friday 10:00, check-out next Sunday 18:00.

**User**: "Find me a cheap car wash in San Francisco"
**Action**: Call `car_wash_search` with downtown SF coordinates (37.7749, -122.4194).

**User**: "Where can I charge my Tesla near downtown Austin?"
**Action**: Call `ev_search` with Austin downtown coordinates (30.2672, -97.7431).

**User**: "What's the cheapest gas near O'Hare airport?"
**Action**: Call `gas_search` with ORD coordinates (41.9742, -87.9073).

**User**: "I need an oil change near San Jose"
**Action**: Call `rm_search` with San Jose coordinates (37.3382, -121.8863).

**User**: "Book the Express LAX parking"
**Action**: Call `parking_details` first (if not already fetched), then `add_to_cart` with the listing ID and parking type from the details response.
