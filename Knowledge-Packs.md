A knowledge pack is a set of documents your computer can search and answer from with no internet connection, naming the source of every answer. AI-2 installs one as a collection like any other, so `ai-2 doc search` and `ai-2 doc ask` find it straight away.

Packs exist because indexing is the slow part. Turning a book into something searchable runs at a few parts per second on a 2011 laptop and takes minutes to hours; searching it afterwards takes seconds. A pack is that slow work done once, on a fast computer, and shipped as one file.

## Using them

| Command | What it does |
|---|---|
| `ai-2 knowledge list` | The packs installed on this computer, with their version and licence. |
| `ai-2 knowledge available` | The packs this AI-2 can fetch by name, and which of them you already have. |
| `ai-2 knowledge install ID` | Fetch one by name, check it and install it. |
| `ai-2 knowledge install FILE.ai2pack` | Install a pack file someone gave you, or that you made yourself. |
| `ai-2 knowledge remove ID` | Remove an installed pack. |
| `ai-2 knowledge export NAME` | Turn one of your own document collections into a pack file. |

Then ask, the ordinary way:

```
ai-2 doc search "how do I find a big file?"     the passages themselves, with their source
ai-2 doc ask "how do I find a big file?"        the AI answers from those passages
```

`ai-2 doc search` needs no chat model at all, which is why it answers in seconds on an old machine where `ask` takes minutes. Both name where the text came from, down to the page for a PDF, and a pack's own licence and attribution are printed with its results.

## Making one for yourself

This is the household case: a recent computer does the indexing, the old one does the asking.

```
ai-2 doc index --in recipes ~/Documents/recipes/*.pdf     on the fast computer
ai-2 knowledge export recipes -o recipes.ai2pack
```

Copy the file across, then on the old computer:

```
ai-2 knowledge install recipes.ai2pack
ai-2 doc search "how long do I boil an egg?"
```

The pack holds the documents' text and the search index, not your file paths. A pack can only be searched with the embedding model that built it, and AI-2 fetches that model for you if it is missing.

## The three that come with AI-2

`ai-2 knowledge available` lists them, and `ai-2 knowledge install ID` fetches one:

| Pack | What is in it | Size |
|---|---|---|
| `ai2-help` | AI-2's own documentation, so a machine with no working network can still answer "how do I get the WiFi working?" | 337 KB |
| `linux-essentials` | Twenty everyday tasks on a Linux machine, written for AI-2 (which runs runit, so `systemctl` does not exist here) | 125 KB |
| `everyday` | 196 countries with their capitals, currencies, official languages, country codes and calling codes, from Wikidata | 579 KB |

They are English, and they need the English embedding model, which AI-2 fetches the first time you install one.

## Reading them from another machine

The computer holding the packs can answer for the others. On it:

```
ai-2 gopher --host 0.0.0.0
```

On any other machine, open `gopher://that-computer:7070/` in a text browser. AI-2 ships **w3m**, which speaks Gopher; lynx does too, and clients exist for phones. Nothing of AI-2 is needed on the asking side.

The menu offers, for each pack, a search item and a list of its documents. Type a question into the search item and the answer comes back as the passages themselves, each naming the document and page it came from, with the pack's licence and attribution underneath.

Only knowledge packs are served. Your own indexed documents stay on your machine unless you add `--all`, and the command says plainly what it is exposing. The chat model is not served at all: an answer takes minutes on the machines AI-2 is built for, far longer than a Gopher client waits, and the passages are the part that is reliable there anyway.

## Where packs come from

Official packs are built from recipes anyone can read and rerun, at [ProWoos-Devs/ai2-knowledge](https://github.com/ProWoos-Devs/ai2-knowledge). Their checksums ship inside the signed `ai-2` package, so what arrives is what the project published.

That repository also carries packs made by other people. Those are listed with their licence and their source, and they are downloaded, checked against their checksum and installed once before being accepted, but nobody has verified that their contents are correct. AI-2 says so where they are listed.

If you want to contribute one, the rules and the checks are in that repository's README. Two things matter most: the content must be something you may redistribute (public domain, CC0, CC BY or CC BY-SA, with the attribution line in the pack), and it must answer questions asked in ordinary words, which in testing meant writing topics as tasks rather than copying a reference manual.

## What packs are not

They do not teach the AI anything. The model on your computer is unchanged; the pack is searched, and the passages found are handed to the model with your question. That is why an answer can name its source, and why a pack is as up to date as the day it was built, no more.

For that reason official packs avoid anything that goes stale: no prices, no populations, no security advice, no "who currently holds this office". A pack that sits on a machine for two years should still be right.
