# Minecraft Bot MCP 

An MCP server to create and orchestrate multiple Minecraft bots via [Mineflayer](https://github.com/PrismarineJS/mineflayer).

## Installation

Requires Node.js 22 or newer.

Add the server to your MCP client's config:

```json
{
  "mcpServers": {
    "minecraft-bot": {
      "command": "npx",
      "args": ["-y", "minecraft-bot-mcp"]
    }
  }
}
```

## Usage

> Note that bots can only connect to server's that have Microsoft authentication disabled (`online-mode=false`).

### Tools

| Tool | Description |
|------|-------------|
| `connect` | Connect a bot to a Minecraft server. Pass `version: "26.1"` to select Minecraft Java 26.1, or omit `version` to auto-detect. Returns a `botId` to control the bot in subsequent calls. |
| `disconnect` | Disconnect a bot from the server. |
| `respawn` | Respawn the bot after it has died. |
| `read-chat` | Read recent chat messages seen by a bot. Accepts an optional `limit` for the number of recent messages to return. |
| `send-chat` | Send a chat message as a bot. |
| `open-container` | Open a container at given coordinates and return its contents. |
| `close-inventory` | Close the currently open container/inventory. |
| `find-nearby-blocks` | Find blocks of a given type within a radius. |
| `dig-block` | Dig (break) the block at given coordinates. The block must be within reach. |
| `place-block` | Place the currently held item as a block against a reference block face. Equip the block in the bot's hand first. |
| `find-nearby-entities` | Find entities near the bot within a radius, optionally filtered by type. Returns each entity's `id`, `name`, `type`, `username`, position, and `distance`. |
| `interact-entity` | Right-click (use) an entity by its `id`, e.g. to interact with a villager. The entity must be within reach. |
| `attack-entity` | Attack an entity by its `id`, e.g. to fight a mob. The entity must be within reach. |
| `equip-item` | Equip an item from the bot's inventory to a destination slot (`hand`, `off-hand`, `head`, `torso`, `legs`, `feet`). Supports matching by custom (anvil-renamed) display name. |
| `get-inventory` | Get the contents of the bot's inventory. Returns a list of items with `name`, `count`, `slot`, and `customName`. |
| `get-open-inventory` | Get the contents of the bot's currently open window/container. Returns the window's `title`, `type`, and a list of items with `name`, `count`, `slot`, and `customName`. |
| `click-open-inventory-slot` | Click a slot in the bot's currently open window/container. Supports left/right clicks and shift-clicking. |

> More tools coming soon!

## Development

Install packages:

```bash
npm install
```

Build MCP server in watch mode:

```bash
npm run dev
```

Build and start MCP server in inspector:

```bash
npm run inspect
```

Point MCP client to local server build:

```json
{
  "mcpServers": {
    "minecraft-bot": {
      "command": "node",
      "args": ["/path/to/minecraft-bot-mcp/dist/index.js"]
    }
  }
}
```

## Contributing

Feel free to open an issue or pull request if you you have any feature ideas or encounter bugs!
