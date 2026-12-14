+++
title = 'Run AI locally on your own computer'
date = '2026-12-14T00:00:00+08:00'
description = 'A Windows-first Ollama setup, a graphical alternative, local API requests, offline checks and troubleshooting.'
technical = true
weight = 3
+++

[← All guides]({{< relref "/guides" >}})

Running AI locally means your computer loads a downloaded model and generates the answer. Installing a desktop app alone does not mean that inference is local: some apps also offer cloud models, web search and remote tools. This guide starts with a small text model and keeps the service on the same computer.

These are setup instructions based on the linked documentation, not benchmark results from your machine. Model availability, application controls and hardware support can change.

## Choose a starting route

| Route | Suitable starting point | What you manage |
|---|---|---|
| Ollama | Repeatable commands and a local API | Model names, local service and settings |
| LM Studio | A graphical download and chat interface | Model selection, loading and optional server |

Start with one. They are alternatives, not dependencies of each other. The main instructions below use Windows and PowerShell.

## Choose a model your machine can load

A model’s download size is not its full runtime memory requirement. Memory is also needed for the application, working buffers and the conversation context. GPU memory can accelerate supported configurations, but fitting only some layers on the GPU may change performance considerably.

Begin with a small quantised model. Quantisation stores weights at lower precision to reduce their size, with possible quality trade-offs. A small model is useful for checking setup before deciding whether a larger one is worth the resources. Leave capacity for Windows and other applications rather than filling all available memory.

This guide uses `gemma3:1b`, a small, text-only example available in Ollama’s library. It is not a recommendation that it is the strongest current model. The Gemma family uses its own terms, so downloadable weights should not be assumed to mean unrestricted open source. [Model details and licence link](https://ollama.com/library/gemma3:1b).

## Install Ollama and download the model

Download the Windows installer from the [official Ollama site](https://ollama.com/download/windows), install it and open a fresh PowerShell window. The installer, drivers and model downloads need connectivity; later local inference can run without it.

```powershell
ollama --version
ollama pull gemma3:1b
ollama list
ollama run gemma3:1b
```

The version command checks that the executable is available. `pull` downloads the model, `list` shows installed models and `run` opens a conversation. Enter a harmless test prompt:

```text
Rewrite this sentence more clearly without adding facts:
The meeting starts at 10 and finishes at 11.
```

Check that the answer preserves the two times. The exact output will vary. Type `/bye` to leave the conversation. A successful answer confirms that this example can run; it does not measure general accuracy. [Ollama quickstart](https://docs.ollama.com/quickstart).

## Explicitly disable cloud features

For a local-only trial, disable cloud features before using private text. On Windows, this command sets a persistent environment variable for your user account:

```powershell
[Environment]::SetEnvironmentVariable('OLLAMA_NO_CLOUD', '1', 'User')
```

Quit Ollama completely from the tray and reopen it so the server inherits the setting. Close and reopen your terminal too. Avoid selecting a model tagged `:cloud`. This setting affects Ollama’s cloud features; it cannot disable a separate application’s external connections. [Local-only configuration](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features).

Keep the default loopback listener, `127.0.0.1:11434`, for this setup. Do not change it to a network-wide listener or forward the port from your router. A service on loopback is still accessible to other software on your computer; it is not a separate user-authentication system.

## Make a request through the local API

With Ollama running and the model downloaded, use PowerShell:

```powershell
$localRequest = @{
    model = 'gemma3:1b'
    messages = @(
        @{
            role = 'user'
            content = 'Explain what a backup is in two sentences.'
        }
    )
    stream = $false
    options = @{ num_ctx = 2048 }
} | ConvertTo-Json -Depth 6

$localResult = Invoke-RestMethod `
    -Uri 'http://127.0.0.1:11434/api/chat' `
    -Method Post `
    -ContentType 'application/json' `
    -Body $localRequest `
    -TimeoutSec 180

$localResult.message.content
```

`stream = false` returns a completed response rather than a sequence of streamed fragments. The final line prints the generated text. Inspect it as an answer to check, not a verified definition. The small context setting limits this trial’s context allocation; it is not an upper limit on the model’s advertised capability. [Chat API](https://docs.ollama.com/api/chat).

## Confirm the basic offline workflow

After the first successful request, disconnect Wi-Fi and Ethernet and repeat the same command with a new harmless prompt. An answer generated while disconnected demonstrates that this particular path can run offline. Reconnect afterwards for normal use and software updates.

If it fails, check whether the model finished downloading, whether the server is running and whether another app is trying to call a cloud provider. An offline test cannot certify every feature of an application: adding search, remote tools or a different model changes the path you need to check.

## Use LM Studio as a graphical alternative

Install [LM Studio](https://lmstudio.ai/), use its model discovery interface to download a small compatible model, load it and start a chat. Prefer the app’s compatibility information over assuming that any model file will work. For a first test, use the same rewrite prompt above and verify the result.

Downloading and searching for models require network access. Once the model and required runtime are present, LM Studio documents offline chat, document chat and local serving. Test your chosen workflow while disconnected before using sensitive information. A separate local server is optional for browser-free chatting inside the app. [Offline operation](https://lmstudio.ai/docs/app/offline), [system requirements](https://lmstudio.ai/docs/app/system-requirements).

## Keep private data and tool access under control

Start with dummy text. Do not upload private pictures, identification documents, financial statements or unnecessary photos of children just to try a model. A local setup reduces one route of disclosure, but chat files, synced folders, backups, plugins and other people using the computer may still expose data.

Check where your chosen chat interface saves history and attachments. Keep private working folders out of unwanted cloud sync and review any plugin’s access before enabling it. A model does not need email, browser control or terminal access to answer the trial prompts in this guide.

Treat instructions inside documents as untrusted content. Running locally does not prevent prompt injection or make generated code safe to execute. Review proposed actions before allowing software to change files or contact outside services.

## Fix common setup problems

| Problem | Check and next step |
|---|---|
| `ollama` is not recognised | Reopen PowerShell after installation; confirm Ollama installed successfully. |
| Connection refused on port 11434 | Open the installed Ollama app. If using a standalone installation, start `ollama serve`; avoid starting a second server when one already exists. |
| Address already in use | An Ollama server may already be running. Check it before trying to launch another instance. |
| Model does not load or the machine becomes unresponsive | Close other heavy applications, use a smaller model and shorten the context. Disk space alone does not establish that there is enough working memory. |
| Very slow output | Check supported GPU acceleration and drivers, shorten the prompt and compare a smaller model. Do not assume a new GPU is required before checking the workload. |
| Download or manifest error | Check the exact model tag, connectivity and free disk space against the official model page. |
| Confident but incorrect answer | Compare against known references. Better hardware does not make a model factually dependable. |

## Unload, remove and keep a useful record

```powershell
ollama ps
ollama stop gemma3:1b
```

`ps` shows loaded models. `stop` unloads the named model from memory while keeping its downloaded files. If you want to delete those files, use:

```powershell
ollama rm gemma3:1b
```

Removal means another download is needed before using that model again. Record the application version, exact model tag, model identifier from `ollama list`, context setting and the prompts used for comparisons. Tags may change, so the name alone is not a complete record. [Ollama documentation](https://docs.ollama.com/faq).

The useful next step is a small evaluation set from the task you actually want to automate. Include easy examples, ambiguous examples and cases where the model should admit it lacks information. Decide whether the answers justify the speed, memory use and review time before expanding the setup.

[← All guides]({{< relref "/guides" >}})
