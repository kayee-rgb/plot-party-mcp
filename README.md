# Plot Party MCP (`https://plotparty.ai/mcp`)

Official Model Context Protocol (MCP) configuration, client setup guides, and agent workflow prompts for **[Plot Party](https://plotparty.ai/)** — an AI storytelling and video production studio for creating serialized microdramas, multi-shot storyboards, consistent characters, and localized video clips.

- **Website:** [https://plotparty.ai/](https://plotparty.ai/)
- **AI Microdrama Studio:** [https://plotparty.ai/tools/ai-microdrama-generator](https://plotparty.ai/tools/ai-microdrama-generator)
- **Official MCP Setup Guide:** [https://plotparty.ai/guide/mcp](https://plotparty.ai/guide/mcp)
- **Remote MCP Endpoint (Streamable HTTP):** `https://plotparty.ai/mcp`
- **Authentication:** OAuth 2.1 Bearer authentication (`mcp:read`, `mcp:tools` scopes) or scoped Plot Party account token

---

## Quick Setup

### Claude.ai & Claude Desktop
1. Open **Settings / Customize → Connectors → Add Custom Connector**.
2. Set **Name** to `Plot Party` and **URL** to `https://plotparty.ai/mcp`.
3. Complete the browser OAuth sign-in with your Plot Party account.

### Claude Code
```bash
claude mcp add --transport http plotparty https://plotparty.ai/mcp
```

### Cursor / Windsurf / Generic MCP Clients (`.mcp.json`)
```json
{
  "mcpServers": {
    "plotparty": {
      "url": "https://plotparty.ai/mcp"
    }
  }
}
```

### VS Code (`settings.json`)
```json
{
  "mcp": {
    "servers": {
      "plotparty": {
        "type": "http",
        "url": "https://plotparty.ai/mcp"
      }
    }
  }
}
```

---

## Available MCP Tools

| Tool | Description |
| :--- | :--- |
| `generate_image` | Generate storyboards, keyframes, character turnaround sheets, concept art, and reference-driven visuals. |
| `generate_video` | Turn prompts and reference images into cinematic video shots across leading models (Seedance 2.5 4K, Kling 4.0, Google Veo 3.1, MiniMax H3, Gemini Omni Flash). |
| `generate_audio` | Synthesize narration, dialogue, and voice tracks with model-specific voice options. |
| `get_tool_result` | Poll asynchronous generation job status and retrieve signed media download URLs upon completion. |
| `upload_image` | Upload local character, prop, or scene reference images into image and video generation workflows. |
| `create_image_upload_link` | Create a pre-signed upload URL for larger reference assets. |
| `get_credit_balance` | Check available Plot Party workspace credits prior to running paid generations. |

## Available MCP Resources

Agents can inspect live model schemas, parameter constraints, and workspace metadata before invoking generation tools:

- `plotparty://info`
- `plotparty://models`
- `plotparty://models/category/image`
- `plotparty://models/category/video`
- `plotparty://models/category/audio`
- `plotparty://models/id/{model_id}`

---

## Example Agent Prompts

- **Storyboard a vertical microdrama:**
  > *"Browse `plotparty://models/category/image`, check my credit balance, then design a 6-shot 9:16 microdrama opening on a rainy neon street and generate the first keyframe."*
- **Reference-locked video shot:**
  > *"Upload `./hero_ref.png`, pick a video model supporting start-frame reference, generate an 8-second dramatic close-up push-in, and poll `get_tool_result` until the clip URL is ready."*
- **Narration track:**
  > *"Inspect `plotparty://models/category/audio`, choose a calm documentary voice, and generate a 20-second narration for Scene 1."*

---

## License

Documentation and client configuration templates in this repository are released under the [MIT License](LICENSE). The hosted Plot Party platform and remote MCP server at `https://plotparty.ai/mcp` are operated by Third Space AI Inc.
