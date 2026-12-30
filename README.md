# Castit MCP server

Run your [Castit](https://castitsignage.com) digital signage from the AI app you already use: Claude, ChatGPT, Mistral Vibe, VS Code, Grok Build (formerly Cursor), Grok or Dust. Ask "Which of my screens are offline?" or "Make a slide for tomorrow's special and show it from 11:00 to 15:00", and the app does it through Castit's hosted Model Context Protocol (MCP) server. You see every change to your screens first, and it is made only once you say yes.

- **Address:** `https://app.castit.nl/client-mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 with PKCE. You sign in with your own Castit login; there is no key to copy.
- **Hosted by Castit:** nothing to install or run. This repository holds the documentation and the listing files for MCP directories. The server itself is closed source.
- **Registry:** `nl.castit/castit` in the official MCP Registry
- **Plans:** works on every Castit plan, Free included. You need a Castit account at [app.castit.nl](https://app.castit.nl).

Full help: [castitsignage.com/resources/ai-connections](https://castitsignage.com/resources/ai-connections)

## What you can ask

Ask in your own words, for example:

- *Which of my screens are offline?*
- *What plays on the reception screen this afternoon?*
- *Make a slide for tomorrow's special, tomato soup for €6.50, and show it from 11:00 to 15:00.*
- *Take the summer menu off every playlist on 1 September.*
- *Make a playlist "Weekend promo" with these three slides, 10 seconds each.*

## What it can do

17 tools: 8 that read and 9 that make a change. Every change is previewed first, except adding an image or a video from a link to your library. When you connect, you choose what the app may do: **Read only** (the 8 read tools) or **Read and change** (all 17).

| Tool | What it does | Kind |
| --- | --- | --- |
| `whoami` | Who this connection is | read |
| `screens` | Screens and whether they are online | read |
| `screen` | What a screen plays and when | read |
| `playlists` | Playlists and where they play | read |
| `playlist` | What a playlist plays and where | read |
| `library` | Images, videos, PDFs, slides and apps, and where each is used | read |
| `slide` | A slide's picture and text | read |
| `slide_templates` | Slide templates to start from | read |
| `create_slide` | Make a slide from a template | change, previewed |
| `update_slide_text` | Change the text on a slide | change, previewed |
| `add_to_playlist` | Add a library item to playlists | change, previewed |
| `schedule_item` | Change a library item's schedule window | change, previewed |
| `remove_from_playlist` | Take a library item off playlists | change, previewed |
| `create_playlist` | Make a new playlist | change, previewed |
| `update_playlist_entry` | Change an entry of a playlist | change, previewed |
| `publish` | Publish a draft | change, previewed |
| `add_media_from_url` | Add an image or a video from a public link to your library | change, no preview: nothing plays it until it is in a playlist |

Every tool declares MCP annotations (read-only, destructive, open-world), so the app knows which ones change your account.

## You approve every change to your screens

Before a slide, a playlist or a screen changes, the AI app shows you what will change: which slide or item, on which playlists and screens, what is there now and what will be there after, and from when. Castit makes the change only after you say yes. If you say no, or say nothing, nothing changes.

The one change without this step is adding an image or a video from a link to your library. It's added at once, because nothing plays it until it's in a playlist, and putting it there is shown to you first, like any other change.

A change from an AI app follows the same rules as one you make in Castit yourself: the departments you may work in and, if your account uses Draft/Publish, whether your change goes to a draft first and whether you may publish it. The change is saved under your name, and the Activity log shows which AI app made it, for example "via Claude".

## What it never does

- It can't delete anything. Taking an item off a playlist leaves it in your library.
- It can't see or change your plan, payments or invoices.
- It can't see or change members, their access, their passwords or how they sign in.
- It doesn't take files from the chat yet. Give it a public link to the image or video, or put it in your Castit library yourself, and the AI app can then use it.
- It doesn't control your players: it can't restart a screen, switch one off or take a screenshot of it.
- It changes nothing on your screens that you haven't approved.

## Who can connect

- **Moderators, Members and Content editors** can connect. Each can do what their role allows in Castit.
- **Viewers can't connect.** Ask a Moderator of your account for another role.
- **Only Castit's own CMS, at app.castit.nl.** If your organization uses Castit under a partner's own brand and address, AI connections aren't available for it yet. Accounts a Castit partner looks after can connect.
- **A partner's staff account can't connect.**
- **A Moderator can switch AI connections off** for the whole account.

## Connect

Every app connects to the same address:

**`https://app.castit.nl/client-mcp`**

When you connect, Castit's sign-in opens. Sign in as you always do, with your two-factor code if you use one. Check the account, choose what the app may do (**Read only**, or **Read and change**), and choose **Allow**. Each person connects with their own Castit login, and you can connect more than one app.

### Claude

Castit is in Claude's connectors directory.

1. In Claude, open **Customize > Connectors**. If the sidebar shows **Plugins** instead, open **Plugins**.
2. Search for Castit and open it.
3. Choose **Connect to Claude** or **Add**, sign in to Castit, and choose **Allow**.

On Claude Team and Enterprise, an Owner adds Castit once for the organization, and then each person connects with their own Castit login. On Claude Team, a member who may not add it sees **Request**, which asks the organization's Owners. Once connected, Castit also works in the Claude desktop and mobile apps.

Did you add Castit earlier as a custom connector, with the address above? It keeps working.

### ChatGPT

ChatGPT Business, Enterprise and Edu can add Castit by its address: a workspace owner or admin adds a custom plugin with the address above. On Enterprise and Edu, an admin may first have to allow custom plugins for your role. Then each person connects with their own Castit login.

### Mistral Vibe (formerly Le Chat)

1. In Mistral Vibe, open **Connectors** from the sidebar and choose **+ Add Connector**.
2. Switch to the **Custom MCP Connector** tab. Name it castit and paste the address above as the Server URL.
3. Choose **Connect**, sign in to Castit, and choose **Allow**.

On Free and Pro you add it yourself: the account owner is the administrator. In a Team or Enterprise organization, an admin adds it.

### Visual Studio Code

1. In VS Code, open the Command Palette and run **MCP: Add Server**.
2. Choose **HTTP**, paste the address above, and name it castit.
3. When VS Code asks, sign in to Castit in your browser and choose **Allow**.

Castit's tools are then available in Copilot Chat, in agent mode.

### Grok Build (formerly Cursor)

Add Castit from **Customize**, or put it in your `mcp.json` (the snippet under *Other MCP clients* below). When Grok Build asks, sign in to Castit and choose **Allow**. This repository is also a Grok Build plugin: `.cursor-plugin/plugin.json` and `mcp.json`.

### Grok

1. Go to [grok.com/connectors](https://grok.com/connectors).
2. Choose **New Connector**, then **Custom**, and paste the address above.
3. Sign in to Castit and choose **Allow**.

On Grok Business and Enterprise, a team admin first adds the connector in the xAI console (**Grok Business > Connectors**).

### Dust

A Dust admin adds Castit once: in **Spaces > Tools**, choose **Add tools**, then **Add MCP server**, paste the address above, and keep **Automatic** authentication. Sign in to Castit when Dust asks, and choose **Allow**.

### Other MCP clients

```json
{
  "mcpServers": {
    "castit": {
      "url": "https://app.castit.nl/client-mcp"
    }
  }
}
```

The client must support MCP's OAuth sign-in. Castit's sign-in accepts the apps above and desktop clients that receive the sign-in on a loopback address (`http://localhost` or `http://127.0.0.1`, any port). If your app's sign-in is refused, tell us which app it is at [support@castit.nl](mailto:support@castit.nl).

## What goes to the AI app

Castit sends nothing by itself. The AI app asks, and Castit answers with what your role may see: the names of your screens, playlists and library items, whether screens are online, what plays when, slide texts and pictures, schedules, and your account's name, your role and your plan's name.

What the AI app reads goes to the company behind that app, which you chose, and that company's own terms and privacy policy apply to it.

Castit never sends passwords, the sign-ins of the apps you use in Castit (such as Microsoft 365 or Google), payment details or invoices, or other members' email addresses and phone numbers. Castit keeps a log of what each AI app asked for, for 12 months. How Castit handles this data is described in the [privacy policy](https://castitsignage.com/privacy-policy).

## Stop a connection

In Castit, go to **Settings > Connected apps** and choose **Disconnect** next to the app. A Moderator sees everyone's connections in the account and can disconnect any of them, or switch off **AI connections for this account** on the same page.

A connection ends by itself after 30 days without use, and 90 days after it was made in any case. It also ends when your Castit password changes and when you leave the account.

## Files in this repository

| File | For |
| --- | --- |
| `lhm.plugin.json` | the LobeHub MCP marketplace |
| `.cursor-plugin/plugin.json`, `mcp.json` | the Grok Build (formerly Cursor) plugin |
| `gemini-extension.json` | the Gemini CLI extension |
| `assets/logo.png`, `assets/logo.svg` | the Castit logo |

They hold no code, binaries or credentials. Tool calls go to `https://app.castit.nl/client-mcp` only, and act with the permissions of your own sign-in.

## Support

Questions, or something not working? Email [support@castit.nl](mailto:support@castit.nl) or use the [contact form](https://castitsignage.com/resources/contact). Tell us which AI app you use and what it said.

## Licence

The files in this repository are under the [MIT License](LICENSE). It does not cover the Castit service, its server, or the Castit name and logo. Using Castit is subject to Castit's [terms](https://castitsignage.com/terms).

Claude is a trademark of Anthropic, ChatGPT of OpenAI, Mistral Vibe of Mistral AI, and Visual Studio Code of Microsoft; Grok, Grok Build, Cursor and Dust are trademarks of their owners. Support for Castit comes from Castit, not from them.
