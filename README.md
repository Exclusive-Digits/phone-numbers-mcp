<p align="center"><img src="assets/logo.png" alt="Exclusive Digits" width="96" height="96"></p>

# Exclusive Digits MCP server

Search US local phone numbers for sale by city, area code, word, pattern or price, check any number's price and availability, get a payment link, check a transfer, or message our support, from Claude, ChatGPT or any MCP client.

- Server URL: `https://exclusivedigits.com/mcp`
- Transport: Streamable HTTP
- Authentication: none

This repository holds the server's listing files. The server itself is a hosted service run by Exclusive Digits.

## What it can and cannot do

- It can start a checkout and give you a payment link. You pay by card on [exclusivedigits.com](https://exclusivedigits.com); the assistant never handles your card. The numbers are held from when you open the link, and the link works for 15 minutes. You can also buy on the number's own page. Prices and availability are checked again when you pay.
- It can message our support for you and read our replies. Our replies go to the assistant, not to your email.
- It can check a transfer for a number you bought, given the order's email and the number. It never shows a transfer PIN or account number.
- It cannot create an account.
- It needs no sign-in. Searching asks for no personal information; a checkout, a transfer check or a message needs an email address, and a message needs your name.
- Toll-free numbers are not sold.

## Connect

**Claude:** add [Exclusive Digits from the Claude directory](https://claude.ai/directory/exclusive-digits). Or open Settings, then Connectors, choose Add custom connector, and paste the server URL.

**ChatGPT:** with developer mode on, add a connector with the server URL and no authentication.

**Claude Code:**

```bash
claude mcp add --transport http exclusive-digits https://exclusivedigits.com/mcp
```

**Cursor** (`.cursor/mcp.json`), and other clients that use the `mcpServers` format:

```json
{
  "mcpServers": {
    "exclusive-digits": {
      "url": "https://exclusivedigits.com/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "exclusive-digits": {
      "type": "http",
      "url": "https://exclusivedigits.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `find_numbers` | Searches the numbers for sale by place, area code, a word to spell, digits, pattern, industry, price or sale, and returns up to 20, ranked best first, with price, location, patterns and page link. When nothing matches, the store widens the search and says how. Up to 5 pages per search. A full ten-digit number is answered directly. |
| `get_number` | Returns the current price, availability, location, patterns and page link for one ten-digit US number. When it isn't for sale, it lists up to 3 close numbers that are. |
| `check_numbers` | Checks a list of up to 20 numbers in one call: for each, whether it is for sale, with its price, location and page link, and close numbers for the first 3 that aren't. |
| `catalog_vocabulary` | Lists the pattern and industry codes `find_numbers` accepts. |
| `how_buying_works` | Explains payment, when the card is charged, what the buyer receives, transfer time and refunds. |
| `start_checkout` | Starts a checkout for 1 to 10 numbers and returns a secure payment link. You open it and pay by card on exclusivedigits.com; the assistant never sees your card. The link works for 15 minutes. |
| `checkout_status` | Says whether a checkout was paid, with the order number once it is. |
| `order_status` | For a number you bought: whether your new phone company's transfer request has reached us, our answer, and when the number moved. It needs the order's email and the number. |
| `chat_send` | Sends a message to our support for you, in your name, and starts or continues a conversation. |
| `chat_replies` | Reads our replies in that conversation. |

The search, lookup and status tools are marked read-only (`readOnlyHint`). `start_checkout`, `chat_send` and `chat_replies` are not.

## Things to ask

- "Find me a 212 number with a repeating pattern."
- "I need a phone number for my plumbing business in Austin, Texas, under $300."
- "Are there numbers in Miami that spell PIZZA?"
- "Is 212-994-0888 still for sale, and what does it cost?"
- "How does buying a number work, and how long does the transfer take?"
- "Get me a payment link for (212) 994-0888."
- "Has my new carrier's transfer request for the number I bought reached Exclusive Digits?"

## Limits

Each search returns up to 20 numbers, with up to 5 pages. Each network address can make up to 120 searches and number checks a minute, 5,000 an hour and 20,000 a day; when a limit is reached, the tools say how long to wait. To check a list of numbers, use `check_numbers` (up to 20 per call; each number counts once). Search results from the past few minutes may be reused.

## Listed in

- [Claude directory](https://claude.ai/directory/exclusive-digits)
- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.exclusivedigits) as `com.exclusivedigits/phone-numbers` ([server.json](server.json))

## Documentation, privacy and support

- Documentation: [exclusivedigits.com/ai-assistants](https://exclusivedigits.com/ai-assistants)
- Privacy: [AI assistant connections](https://exclusivedigits.com/privacy#ai-assistants) in the Privacy Policy. Messages sent with `chat_send` are kept as support conversations, and a paid checkout becomes an order like any other.
- Questions, problems or security reports: [support@exclusivedigits.com](mailto:support@exclusivedigits.com). Order help is on our [support page](https://exclusivedigits.com/support).
