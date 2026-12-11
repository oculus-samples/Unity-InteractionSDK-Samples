# Unity-InteractionSDK-Samples
![Interaction SDK Banner](./Media/samples_banner.JPG "Interaction SDK")

External samples for the Interaction SDK (ISDK) featuring advanced implementations and integrations beyond core package samples.

## 📦 Developer Workflows

### 🚀 Flow 1: Unity-Linked GitHub Samples
**For users who want specific samples matching their ISDK version**

1. **Install ISDK** in your Unity project via Package Manager
2. In Unity Editor:
   - Open **Window → Package Manager**
   - Select **ISDK** from packages list
   - Go to **Samples** tab
   - Click **"GitHub Samples"** link (opens this repository)
3. **On GitHub Repository**:
   - Click the **"Releases"** tab (right navigation bar)
   - Find release matching your ISDK version (e.g. `v74`)
4. **In Selected Release**:
   - Verify version compatibility in release notes
   - Under **Assets** section, download needed `.unitypackage` files
5. **Import Samples**:
   - Double-click downloaded packages
   - Confirm import in Unity Editor

⚠️ **Critical**: Samples require **ISDK version match** (v74 samples → v74 ISDK)


### 🔧 Flow 2: Full Repository Clone
**For users wanting all samples**

1. Clone this repo using either the green "**Code**" button above or this command in the terminal.
    ```sh
    git clone https://github.com/oculus-samples/Unity-InteractionSDK-Samples.git
    ```
2. **Open Project** in Unity Hub:
   - Select cloned repository folder
   - Use Unity version **Unity 6000.0 LTS or above**.
3. **Access Samples**:
   - Navigate to `Assets/ShowcaseSamples/`
   - Open sample scenes directly

## Licenses

The [OCULUS SDK LICENSE](./LICENSE.txt) applies to the majority of the project, however files from [Text Mesh Pro](https://unity.com/legal/licenses/unity-companion-license) are licensed under their respective licensing terms.

## Meta VR AI tooling

This repo is wired up for Meta VR AI tooling — `AGENTS.md`, `.vscode/extensions.json`, `.mcp.json`, `.cursor/rules/`, and a few client-specific dotfiles surface the **Meta VR extension** for VS Code/Cursor, the `metavr` MCP server, and the Meta VR skill set automatically.

Full toolchain, including Meta VR skills and per-client install instructions: [github.com/meta-quest/agentic-tools](https://github.com/meta-quest/agentic-tools).

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
