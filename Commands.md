Every command has `--help`. `AI-2` works as a synonym for `ai-2` everywhere, and running bare `ai-2` lists the commands.

## Seeing your machine

| Command | What it does |
|---|---|
| `ai-2 detect` | What AI-2 sees: CPU (and which llama.cpp build it needs), RAM, GPU, disk, init system. |
| `ai-2 tier` | The assigned [[capability tier|Capability Tiers]] and why. |
| `ai-2 profile` | Everything AI-2 knows about this machine in one view: hardware, tier, AI Score, capability stars. `--json` for scripts. |
| `ai-2 benchmark` | Run llama.cpp on a fixed workload and compute the 0-100 [[AI Score|AI Score and Benchmarks]] and capability stars. |
| `ai-2 recommend` | Which local model fits this machine, and when to go remote. |

## Tuning the system

| Command | What it does |
|---|---|
| `ai-2 init` | Dry run, print the tuning plan for this machine. |
| `sudo ai-2 init --apply` | Apply it: compressed swap in RAM (zram or zswap per tier), out-of-memory protection (earlyoom), sysctl tuning, no idle suspend, and the engine build for this CPU. |
| `sudo ai-2 init --revert` | Undo it from the manifest: restore the original of any file AI-2 overwrote, remove files it created, disable the services it enabled. Never removes packages. |
| `sudo ai-2 runtime install` | Install the llama.cpp package for this CPU class. |

## Models

| Command | What it does |
|---|---|
| `ai-2 model pull` | Download the recommended model, or a specific one with `ai-2 model pull <id>`. Downloads resume, and every file is verified by SHA-256. |
| `ai-2 model list` | Models on this computer and in the catalog, with sizes and the recommended/loaded markers. |
| `ai-2 model rm <id>` | Delete a model to free disk space (refuses a model the server is using). |
| `ai-2 model verify` | Check downloaded models against the catalog checksums. |

More on the catalog and how recommendations work: [[Models]].

## Using the AI

| Command | What it does |
|---|---|
| `ai-2 chat` | Start the local AI if needed and open the chat page in the browser. |
| `ai-2 chat --terminal` | Chat right in the terminal, no browser around it: the fastest to appear, the lightest next to the model, and it works over SSH. Used automatically when there is no graphical display. `/new` starts a fresh conversation. |
| `ai-2 serve` | llama-server on demand with the recommended model, an OpenAI-compatible API on `http://127.0.0.1:8080`, exits when idle. See [[Local API Server]]. |
| `ai-2 stop` | Stop the local AI (and the document index server) and free their memory. |
| `ai-2 wizard` | The guided setup, re-runnable any time (`--yes` for unattended). |

## Your documents

| Command | What it does |
|---|---|
| `ai-2 doc index FILE...` | Read text files, PDFs, DOCX or scans (`--lang spa` for Spanish OCR) into the documents index. The text is cut into parts of about 110 words and each part is embedded by a second, small on-demand server. Slow on an old CPU, about 9 tokens a second on the 2016 reference laptop, so a 20-page document takes roughly 20 minutes there; the command shows parts done and minutes left, and can be left running. |
| `ai-2 doc ask "question"` | The closest parts of your documents go to the AI together with the question, and the answer names its sources. When a remote AI is configured (`ai-2 remote`) and the local answer would come from a starter model or after a long wait, the question and the excerpts go there, and the command says so first, because they leave the computer. `--local` and `--remote` decide by hand, `--doc NAME` searches one document, `--top N` changes how many parts are handed over. |
| `ai-2 doc list` | What is indexed, with the embedding model the index was built with. |
| `ai-2 doc forget NAME` | Remove a document from the index; `--all` removes everything (a new index may then pick another embedder). |

The index lives in `~/.local/share/ai2/doc/index.sqlite`, plain SQLite, one embedder per index. Nothing new is installed for it: the embedding server is the llama-server AI-2 already ships, running one of the two embedding models in the [[catalog|Models]]. `pdftotext` (poppler) and `tesseract` come with the documents workflow (`ai-2 workflow install documents` prints the package line).

## Speech to text

| Command | What it does |
|---|---|
| `ai-2 transcribe FILE` | Turns a recording, a voice note or a video's audio into FILE.txt with whisper.cpp, offline. Anything that is not a 16 kHz mono WAV is converted with `ffmpeg` first. `--lang es` names the language (detected otherwise), `--model tiny`, `base` (default) or `small` picks the speech model, downloaded on first use, `-o` sets the output file. Needs the `ai2-whisper-cpp` package, one for every CPU. File transcription only, slow on an old computer: the engine works in 30-second windows, and the tiny model on the 2011 reference laptop took about 13 seconds per window. |

## Health and help

| Command | What it does |
|---|---|
| `ai-2 doctor` | Check engine, model, tuning, services and repository key. |
| `ai-2 report` | Write `~/ai2-report.txt` to attach to a bug report. |
| `ai-2 logo` | The mark, in the size the terminal allows. |
