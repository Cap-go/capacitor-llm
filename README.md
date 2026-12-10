# Capacitor LLM Plugin: On-Device Language Models

Run large language models on the device from your Capacitor app: Apple Intelligence on iOS, Gemini Nano or LiteRT-LM on Android, and Gemma web models in the browser. Private and free per request.

`@capgo/capacitor-llm` is a Capacitor plugin for iOS, Android and Web, usable in Ionic and plain Capacitor apps.

<a href="https://capgo.app/?ref=plugin_llm"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-llm" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_llm">➡️ Get started for free</a></h2>
  <p>14-day free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_llm) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-llm` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-llm to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_llm) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_llm)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-llm/main/assets/github-social-preview.png" alt="@capgo/capacitor-llm for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Chat sessions**: `createChat()` and `sendMessage()`, with streamed `textFromAi`, `aiFinished` and `generationError` events.
- **Model choice**: `setModel()` picks Apple Intelligence, Gemini Nano or a custom `.litertlm` model.
- **Model download**: `downloadModel()` fetches a model to the device with `downloadProgress` events.
- **Readiness**: `getReadiness()` and the `readinessChange` event tell you when the model can answer.
- **Platforms**: iOS, Android and Web. Web uses Gemma models through `@mediapipe/tasks-genai`. It loads the runtime from a CDN and needs the model file, so it works offline only once both are available locally.

On-device LLM support for Capacitor.

Current platform strategy:

- iOS: Apple Intelligence by default, plus LiteRT-LM `.litertlm` custom models in SwiftPM integrations when the path ends in `.litertlm` or `modelType: 'litertlm'` is passed
- Android: Gemini Nano system model on supported devices where it is already available, LiteRT-LM for `.litertlm` bundles, and a compatibility fallback for legacy MediaPipe `.task` models
- Web: Gemma 4 web models through `@mediapipe/tasks-genai`

## Documentation

Read the full [Capacitor LLM plugin documentation](https://capgo.app/docs/plugins/llm/) on the Capgo docs, or start with the [Capacitor LLM getting started guide](https://capgo.app/docs/plugins/llm/getting-started/).

<a id="compatibility"></a>

## Capacitor version compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.*.* | v9.*.* | ✅ |
| v8.*.* | v8.*.* | On demand |
| v7.*.*         | v7.*.*                  | On demand  |
| v6.*.*         | v6.*.*                  | ❌         |
| v5.*.*         | v5.*.*                  | ❌         |

> **Note:** The plugin major version follows the Capacitor major version. Use the version that matches your Capacitor installation.

<a id="installation"></a>

## Install the Capacitor LLM plugin

```bash
npm install @capgo/capacitor-llm
npx cap sync
```

If you use the web implementation, also install the MediaPipe peer dependency:

```bash
npm install @mediapipe/tasks-genai
```

## Model Setup

### iOS

Recommended path:

- Use Apple Intelligence with `path: 'Apple Intelligence'`
- Requires iOS 26.0+

Custom iOS LiteRT-LM path:

- Available only when the plugin is integrated into the iOS app through Swift Package Manager
- Uses the official LiteRT-LM Swift API and prebuilt iOS xcframework for `.litertlm` models
- Selected only when the path ends in `.litertlm` or `modelType: 'litertlm'` is passed
- CocoaPods builds keep Apple Intelligence and the legacy MediaPipe `.task` compatibility path
- Other custom iOS model types keep the legacy MediaPipe compatibility path for backward compatibility

Example:

```ts
import { CapgoLLM } from '@capgo/capacitor-llm';

await CapgoLLM.setModel({ path: 'Apple Intelligence' });
const chat = await CapgoLLM.createChat();
```

### Android

Recommended path:

- Use Gemini Nano with `path: 'Gemini Nano'` when the Android device already has it available through AICore
- Use LiteRT-LM `.litertlm` bundles
- Gemma 4 E2B and E4B are good default examples
- Models are available from the public [`litert-community`](https://huggingface.co/litert-community) Hugging Face repos

Gemini Nano system model example:

```ts
await CapgoLLM.setModel({ path: 'Gemini Nano' });
const chat = await CapgoLLM.createChat();
```

#### Optional: ML Kit GenAI Agent API (Gemini Nano agentic workflows)

Google's ML Kit GenAI Agent API (`com.google.mlkit:genai-agent:1.0.0-alpha1`) adds `AgentRunner` managed multi-turn sessions on top of Gemini Nano (including Gemini Nano v4 on supported devices). It is **opt-in** so apps that do not use it do not pull the dependency.

Docs:

- [Agentic workflows overview](https://developers.google.com/ml-kit/genai/agent/android/)
- [Get started](https://developers.google.com/ml-kit/genai/agent/android/get-started/)
- [ML Kit GenAI overview](https://developers.google.com/ml-kit/genai/)
- [Release notes](https://developers.google.com/ml-kit/release-notes/)

**Enable the native dependency** (pick one):

1. `capacitor.config.ts` (runs `capacitor:sync:before` hook):

```ts
plugins: {
  CapgoLLM: {
    android: {
      genaiAgent: {
        include: true,
        dependencyType: 'implementation',
      },
    },
  },
},
```

2. App `android/gradle.properties` or `variables.gradle`:

```properties
capacitorLLM.genaiAgent.include=true
```

**Use the agent backend** (default remains direct `genai-prompt` access):

```ts
await CapgoLLM.setModel({
  path: 'Gemini Nano',
  androidGeminiBackend: 'agent',
});
```

**Requirements:** Android API 26+, Android 14 (API 34)+ with AICore for agent previews, Kotlin 2.3+ when enabled: the app must declare `classpath 'org.jetbrains.kotlin:kotlin-gradle-plugin:2.3.0'` in its top-level `buildscript` block, because AGP 9.4.1 otherwise brings Kotlin 2.2.10 and the agent sources cannot read the Kotlin 2.4 metadata of genai-agent. See Google's device support list for Gemini Nano model versions.

**Fallback:** If `genai-agent` is not included, `androidGeminiBackend: 'agent'` fails model load with a clear error. Use `androidGeminiBackend: 'prompt'` (default) or omit the field for the existing Prompt API path.

**compileOnly:** Set `dependencyType: 'compileOnly'` in config when your app adds `implementation 'com.google.mlkit:genai-agent:1.0.0-alpha1'` itself.

Quickstart with a downloaded Gemma 4 model:

```ts
import { CapgoLLM } from '@capgo/capacitor-llm';

const result = await CapgoLLM.downloadModel({
  url: 'https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm/resolve/main/gemma-4-E2B-it.litertlm?download=true',
  filename: 'gemma-4-E2B-it.litertlm',
});

await CapgoLLM.setModel({
  path: result.path,
  modelType: 'litertlm',
  maxTokens: 4096,
  topk: 40,
  temperature: 0.8,
});

const chat = await CapgoLLM.createChat();
```

Bundled asset example:

```ts
await CapgoLLM.setModel({
  path: '/android_asset/gemma-4-E2B-it.litertlm',
  modelType: 'litertlm',
  maxTokens: 4096,
});
```

Legacy compatibility:

- Existing Android `.task` models still load through the compatibility path
- New integrations should prefer `.litertlm`

### Web

The web implementation uses `@mediapipe/tasks-genai` with web-ready model artifacts.

Gemma 4 web models are published next to the mobile LiteRT-LM bundles and use `*-web.task`.

Example:

```ts
await CapgoLLM.setModel({
  path: 'https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm/resolve/main/gemma-4-E2B-it-web.task?download=true',
  modelType: 'task',
  maxTokens: 4096,
});
```

## Usage

```ts
import { CapgoLLM } from '@capgo/capacitor-llm';

const { readiness } = await CapgoLLM.getReadiness();
console.log('LLM readiness:', readiness);

const { id } = await CapgoLLM.createChat();

await CapgoLLM.addListener('textFromAi', (event) => {
  console.log('chunk', event.text);
});

await CapgoLLM.addListener('aiFinished', ({ chatId }) => {
  console.log('finished', chatId);
});

await CapgoLLM.sendMessage({
  chatId: id,
  message: 'Explain why local inference is useful on mobile.',
});
```
## Notes

- Android now prefers LiteRT-LM and Gemma 4 style `.litertlm` bundles.
- iOS LiteRT-LM custom-model support now uses the official LiteRT-LM Swift API and prebuilt iOS binaries, is available only in SwiftPM integrations of this plugin, and is selected only for explicit `.litertlm` models.
- CocoaPods builds on iOS should use Apple Intelligence or the legacy MediaPipe `.task` compatibility path.
- Web uses Gemma 4 `*-web.task` artifacts through `@mediapipe/tasks-genai`.
- Apple Intelligence remains the preferred default on iOS where available.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-llm` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-llm@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Capacitor LLM plugin API

<docgen-index>

* [`createChat()`](#createchat)
* [`sendMessage(...)`](#sendmessage)
* [`getReadiness()`](#getreadiness)
* [`setModel(...)`](#setmodel)
* [`downloadModel(...)`](#downloadmodel)
* [`addListener('textFromAi', ...)`](#addlistenertextfromai-)
* [`addListener('aiFinished', ...)`](#addlisteneraifinished-)
* [`addListener('generationError', ...)`](#addlistenergenerationerror-)
* [`addListener('downloadProgress', ...)`](#addlistenerdownloadprogress-)
* [`addListener('readinessChange', ...)`](#addlistenerreadinesschange-)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

LLM Plugin interface for interacting with on-device language models

### createChat()

```typescript
createChat() => Promise<{ id: string; instructions?: string; }>
```

Creates a new chat session

**Returns:** <code>Promise&lt;{ id: string; instructions?: string; }&gt;</code>

--------------------


### sendMessage(...)

```typescript
sendMessage(options: { chatId: string; message: string; }) => Promise<void>
```

Sends a message to the AI in a specific chat session

| Param         | Type                                              | Description                       |
| ------------- | ------------------------------------------------- | --------------------------------- |
| **`options`** | <code>{ chatId: string; message: string; }</code> | - The chat id and message to send |

--------------------


### getReadiness()

```typescript
getReadiness() => Promise<{ readiness: string; }>
```

Gets the readiness status of the LLM

**Returns:** <code>Promise&lt;{ readiness: string; }&gt;</code>

--------------------


### setModel(...)

```typescript
setModel(options: ModelOptions) => Promise<void>
```

Sets the model configuration
- iOS: Use "Apple Intelligence" as path for the system model. Custom LiteRT-LM `.litertlm` models are supported on iOS only when this plugin is integrated through Swift Package Manager, and are selected only when `modelType: 'litertlm'` is passed or the path ends in `.litertlm`.
- Android: Use "Gemini Nano" for the AICore system model on supported devices where it is already available. Set `androidGeminiBackend: 'agent'` to use the ML Kit GenAI Agent API (`com.google.mlkit:genai-agent`) for managed multi-turn Gemini Nano sessions (opt-in native dependency). Prefer LiteRT-LM `.litertlm` bundles for custom models; legacy MediaPipe `.task` models are still supported
- Web: Provide a web-ready model asset for `@mediapipe/tasks-genai` such as Gemma 4 `*-web.task`

| Param         | Type                                                  | Description               |
| ------------- | ----------------------------------------------------- | ------------------------- |
| **`options`** | <code><a href="#modeloptions">ModelOptions</a></code> | - The model configuration |

--------------------


### downloadModel(...)

```typescript
downloadModel(options: DownloadModelOptions) => Promise<DownloadModelResult>
```

Downloads a model from a URL and saves it to the appropriate location
- iOS: Downloads to the app's documents directory
- Android: Downloads to the app's files directory

| Param         | Type                                                                  | Description                  |
| ------------- | --------------------------------------------------------------------- | ---------------------------- |
| **`options`** | <code><a href="#downloadmodeloptions">DownloadModelOptions</a></code> | - The download configuration |

**Returns:** <code>Promise&lt;<a href="#downloadmodelresult">DownloadModelResult</a>&gt;</code>

--------------------


### addListener('textFromAi', ...)

```typescript
addListener(eventName: 'textFromAi', listenerFunc: (event: TextFromAiEvent) => void) => Promise<{ remove: () => Promise<void>; }>
```

Adds a listener for text received from AI

| Param              | Type                                                                            | Description                         |
| ------------------ | ------------------------------------------------------------------------------- | ----------------------------------- |
| **`eventName`**    | <code>'textFromAi'</code>                                                       | - Event name 'textFromAi'           |
| **`listenerFunc`** | <code>(event: <a href="#textfromaievent">TextFromAiEvent</a>) =&gt; void</code> | - Callback function for text events |

**Returns:** <code>Promise&lt;{ remove: () =&gt; Promise&lt;void&gt;; }&gt;</code>

--------------------


### addListener('aiFinished', ...)

```typescript
addListener(eventName: 'aiFinished', listenerFunc: (event: AiFinishedEvent) => void) => Promise<{ remove: () => Promise<void>; }>
```

Adds a listener for AI completion events

| Param              | Type                                                                            | Description                           |
| ------------------ | ------------------------------------------------------------------------------- | ------------------------------------- |
| **`eventName`**    | <code>'aiFinished'</code>                                                       | - Event name 'aiFinished'             |
| **`listenerFunc`** | <code>(event: <a href="#aifinishedevent">AiFinishedEvent</a>) =&gt; void</code> | - Callback function for finish events |

**Returns:** <code>Promise&lt;{ remove: () =&gt; Promise&lt;void&gt;; }&gt;</code>

--------------------


### addListener('generationError', ...)

```typescript
addListener(eventName: 'generationError', listenerFunc: (event: GenerationErrorEvent) => void) => Promise<{ remove: () => Promise<void>; }>
```

Adds a listener for generation failures that happen after streaming starts

| Param              | Type                                                                                      | Description                               |
| ------------------ | ----------------------------------------------------------------------------------------- | ----------------------------------------- |
| **`eventName`**    | <code>'generationError'</code>                                                            | - Event name 'generationError'            |
| **`listenerFunc`** | <code>(event: <a href="#generationerrorevent">GenerationErrorEvent</a>) =&gt; void</code> | - Callback function for generation errors |

**Returns:** <code>Promise&lt;{ remove: () =&gt; Promise&lt;void&gt;; }&gt;</code>

--------------------


### addListener('downloadProgress', ...)

```typescript
addListener(eventName: 'downloadProgress', listenerFunc: (event: DownloadProgressEvent) => void) => Promise<{ remove: () => Promise<void>; }>
```

Adds a listener for model download progress events

| Param              | Type                                                                                        | Description                             |
| ------------------ | ------------------------------------------------------------------------------------------- | --------------------------------------- |
| **`eventName`**    | <code>'downloadProgress'</code>                                                             | - Event name 'downloadProgress'         |
| **`listenerFunc`** | <code>(event: <a href="#downloadprogressevent">DownloadProgressEvent</a>) =&gt; void</code> | - Callback function for progress events |

**Returns:** <code>Promise&lt;{ remove: () =&gt; Promise&lt;void&gt;; }&gt;</code>

--------------------


### addListener('readinessChange', ...)

```typescript
addListener(eventName: 'readinessChange', listenerFunc: (event: ReadinessChangeEvent) => void) => Promise<{ remove: () => Promise<void>; }>
```

Adds a listener for readiness status changes

| Param              | Type                                                                                      | Description                              |
| ------------------ | ----------------------------------------------------------------------------------------- | ---------------------------------------- |
| **`eventName`**    | <code>'readinessChange'</code>                                                            | - Event name 'readinessChange'           |
| **`listenerFunc`** | <code>(event: <a href="#readinesschangeevent">ReadinessChangeEvent</a>) =&gt; void</code> | - Callback function for readiness events |

**Returns:** <code>Promise&lt;{ remove: () =&gt; Promise&lt;void&gt;; }&gt;</code>

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 1.0.0

--------------------


### Interfaces


#### ModelOptions

Model configuration options
Only `path` is required. All other properties are optional overrides.

| Prop                       | Type                             | Description                                                                                                                                                                                                                                                                                                                             | Since |
| -------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`path`**                 | <code>string</code>              | Model path, "Apple Intelligence" for the Apple system model on iOS, or "Gemini Nano" for the Android AICore system model when already available on the device. On iOS, custom `.litertlm` models require the plugin to be integrated through Swift Package Manager. Gemma 4 examples use `.litertlm` on mobile and `*-web.task` on web. |       |
| **`modelType`**            | <code>string</code>              | Optional. Model file type/extension (for example `task`, `bin`, `litertlm`, `gemini-nano`, or `gemini-nano-agent`). If not provided, it is extracted from the path. On iOS, LiteRT-LM is selected only when this resolves to `litertlm`; all other custom types keep the legacy MediaPipe compatibility path.                           |       |
| **`maxTokens`**            | <code>number</code>              | Maximum number of tokens the model handles                                                                                                                                                                                                                                                                                              |       |
| **`topk`**                 | <code>number</code>              | Number of tokens the model considers at each step                                                                                                                                                                                                                                                                                       |       |
| **`temperature`**          | <code>number</code>              | Amount of randomness in generation (0.0-1.0)                                                                                                                                                                                                                                                                                            |       |
| **`randomSeed`**           | <code>number</code>              | Optional. Random seed for generation.                                                                                                                                                                                                                                                                                                   |       |
| **`backend`**              | <code>'gpu' \| 'cpu'</code>      | Optional. LiteRT-LM engine backend for iOS (SwiftPM) and Android. Use `cpu` for stable long generations. When omitted, iOS prefers CPU then falls back to GPU; Android uses CPU.                                                                                                                                                        | 8.2.0 |
| **`androidGeminiBackend`** | <code>'prompt' \| 'agent'</code> | Optional. Android-only Gemini Nano integration. Defaults to `prompt` (ML Kit `genai-prompt` direct model access). Use `agent` for ML Kit GenAI Agent API (`com.google.mlkit:genai-agent`) with `AgentRunner` managed sessions. Requires opting in to the native dependency in Gradle (see README). Ignored on iOS and web.              | 8.2.0 |


#### DownloadModelResult

Result of model download

| Prop                | Type                | Description                                             |
| ------------------- | ------------------- | ------------------------------------------------------- |
| **`path`**          | <code>string</code> | Path where the model was saved                          |
| **`companionPath`** | <code>string</code> | Path where the companion file was saved (if applicable) |


#### DownloadModelOptions

Options for downloading a model
Only `url` is required. `companionUrl` and `filename` are optional.

| Prop               | Type                | Description                                                |
| ------------------ | ------------------- | ---------------------------------------------------------- |
| **`url`**          | <code>string</code> | URL of the model file to download                          |
| **`companionUrl`** | <code>string</code> | Optional: URL of a companion file for legacy model formats |
| **`filename`**     | <code>string</code> | Optional: Custom filename (defaults to filename from URL)  |


#### TextFromAiEvent

Event data for text received from AI

| Prop          | Type                 | Description                                                                |
| ------------- | -------------------- | -------------------------------------------------------------------------- |
| **`text`**    | <code>string</code>  | The text content from AI - this is an incremental chunk, not the full text |
| **`chatId`**  | <code>string</code>  | The chat session ID                                                        |
| **`isChunk`** | <code>boolean</code> | Whether this is a complete chunk (true) or partial streaming data (false)  |


#### AiFinishedEvent

Event data for AI completion

| Prop         | Type                | Description                       |
| ------------ | ------------------- | --------------------------------- |
| **`chatId`** | <code>string</code> | The chat session ID that finished |


#### GenerationErrorEvent

Event data for generation failures
`chatId` is optional and may be omitted when the failure is not tied to a specific chat.

| Prop         | Type                | Description                                                |
| ------------ | ------------------- | ---------------------------------------------------------- |
| **`chatId`** | <code>string</code> | Optional. The chat session ID that failed, when available. |
| **`error`**  | <code>string</code> | Error message describing the failure                       |


#### DownloadProgressEvent

Event data for download progress

| Prop                  | Type                | Description                              |
| --------------------- | ------------------- | ---------------------------------------- |
| **`progress`**        | <code>number</code> | Percentage of download completed (0-100) |
| **`totalBytes`**      | <code>number</code> | Total bytes to download                  |
| **`downloadedBytes`** | <code>number</code> | Bytes downloaded so far                  |


#### ReadinessChangeEvent

Event data for readiness status changes

| Prop            | Type                | Description          |
| --------------- | ------------------- | -------------------- |
| **`readiness`** | <code>string</code> | The readiness status |

</docgen-api>

## Example App

The repo includes an `example-app/` that demonstrates:

- Apple Intelligence on iOS
- Gemma 4 LiteRT-LM model downloads on Android

See [example-app/README.md](./example-app/README.md) for local setup instructions.
