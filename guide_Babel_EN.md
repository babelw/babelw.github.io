---
title: "Babel: a conceptual wiki with Claude"
subtitle: "Document wiki and semantic index: principles, construction, installation"
lang: en
---

# How to read this document

| Part | Contents | For whom |
|---|---|---|
| 1. Understanding | the principles, how it works, the limits | you |
| 2. Your folders and your documents | what you prepare, what Claude builds around it | you |
| 3. Installation, step by step | seven steps, with the messages to send | you |
| 4. Day to day | the usual formulas, and examples | you |
| 5. Optional: collaborative work | writing with Claude, if you wish | you |
| 6. Specification | the construction in detail, the instructions and the programs | **Claude** (you may read it; there is nothing in it for you to do) |

Throughout, two labels say who acts: **YOU** and **CLAUDE**.

**Babel** is the name of the folder and of everything in it: your documents, the wiki, the index. It sits in your root folder, next to your projects, and does not touch them.

**In one sentence:** you drop your documents, just as they are, into two folders, you talk to Claude, and it does the rest.

Nothing here is set in stone. The folders, the names and the lists of values are a starting point that has proved itself elsewhere, on a collection of several hundred entries. Babel should take the shape of your work, not the other way round.

# 1. Understanding

## The problem

Over the years, books, articles, archives and drafts pile up. We remember an idea but not where we read it; we work through an argument we have already made; two readings ten years apart answer each other and we fail to notice. Artificial intelligence alone changes none of this: it speaks from memory, and forgets from one conversation to the next.

Babel gives access to your documents through their meaning, in two ways. The **wiki** sets out in writing the ideas they contain and the relations between those ideas: this is a work of interpretation, which Claude does by reading and which you control. The **semantic index** finds the passages whose meaning is close to your question: this is an automatic calculation, with no judgement involved. The first tells you how three authors conceive of attention and where they disagree; the second finds the page where one of them discusses it without using the word.

Your documents, the wiki and the index stay on your computer; what Claude reads in order to work, however, is sent to Anthropic, the company that develops it (see part 2).

## The Wiki: semantic access to the knowledge held in books and archives

We usually enter a book by its title, and an archive by its shelf mark. With the wiki, you start from an idea and arrive at the books, letters and images that deal with it, and at what each of them says about it.

A wiki is a set of pages linked to one another, like Wikipedia. Babel's wiki is made of short entries, which Claude writes and keeps up to date under your control: it is an **LLM wiki**, a wiki written by a large language model.

### Sources and concepts

The wiki rests on two kinds of entry.

- **A source entry is about a single document**: a book, an article, a letter, an image. It reports faithfully what the document says, separating the author's own claims from those reported from others.
- **A concept entry is about an idea, across all the documents.** It arises from comparing them: it defines the idea, brings together and contrasts the ways of thinking about it, and notes the open questions. Every new reading may change it.

To these are added the **theses**, which are claims that can be disputed. "The ecology of attention" is a concept; "our attention depends more on the place we are in than on our will" is a thesis. Each thesis has its own entry, with the documents that support it, qualify it or contradict it.

The links run both ways, from the document to the ideas and back. Each one carries a sentence stating what the document says about the idea, with the passage and its page number. The entry "ecology of attention" can thus bring together a treatise, a poem and one of your own notes, none of which cites the others; you see where they diverge, and you can go back to the original to check.

### What it is for

The central function of the wiki is to conceptualise: to draw named and defined ideas out of the documents, and to establish how they relate. You consult it in the course of research or creative work: where does this idea come from, who disputes it, which other idea is it close to?

Each new document is compared with the concepts already formed, which it confirms, qualifies, contradicts or forces us to recast. When one of your questions brings a link to light, that link is written into the entries. Every idea keeps its origin: an author, you, or your dialogue with Claude.

The documents are never modified. You can browse the wiki without Claude, using a free editor such as Obsidian, which displays the links and draws their network.

### The language of the entries

Entries are written in English by default, whatever the language of your documents; quotations stay in the language of the text, and Claude speaks to you in your own language. You can ask for entries in another language, but their quality may suffer: Sonnet, the Claude model that reads the documents and writes the entries, translates less well than it reads, and the entries may become less accurate and less clear. You can always choose Opus, a more powerful model, as the reader, at about twice the reading cost.

### Presentations, images, sound and film

An archive is not made of texts alone. The index and the entries, however, are built from words: a document of any other kind therefore enters Babel with a text that represents it.

- **A presentation** is exported to PDF. Babel reads the text of the slides; ask Claude to describe the diagrams and the images.
- **An image**, or a series of images, is given a description written by Claude: what can be seen, the inscriptions, the context and, separately, the interpretations. You correct it and add what the image does not say: who made it, when, and where it comes from.
- **A sound recording or a film** enters through its transcript, with time markers.

You can ask Claude to produce these descriptions and transcripts itself before the documents enter Babel; for a sound recording or a film, it will tell you whether a tool has to be installed first. You can also ask it, once and for all, to do so as a matter of course (part 2 gives the message to send). A future version of Babel may automate this work.

These documents then join the others: a photograph, a recorded lecture and a page of philosophy can end up in the same concept entry.

## RAG: finding by meaning

**RAG** stands for *Retrieval-Augmented Generation*: before answering, Claude looks for passages in your documents and relies on them. To do so it uses the semantic index, which contains **the full text of your documents**, and not only the wiki entries. The index is built and used as follows:

1. every document, from beginning to end, and every entry is cut into extracts of about a paragraph, short enough to be read in full;
2. a small model, running on your computer, translates each extract into a list of numbers representing its meaning;
3. your question is translated in the same way, and the closest extracts are kept.

You can thus find a passage on "the capture of the gaze" by asking "how advertising diverts attention", without a single word in common. The model is multilingual: a question in English can bring back a text in French or Italian. But the index measures only resemblance: whether two similar passages confirm or contradict each other, only the entries can say.

**The index also helps to make the entries.** When Claude reads a new document, it searches the entries and the full text of your other documents for whatever comes close to its main ideas, including the opposite position. In this way it finds kinships and disagreements between texts that do not cite each other and do not use the same words. It then opens the entries concerned, judges whether the connection holds, and writes the link only if it does.

## How the two work together

The wiki and the index feed each other: the index suggests connections, Claude judges them and writes them into the wiki, and the new entries in turn join the index, alongside the full texts.

| | The wiki | The semantic index |
|---|---|---|
| Contains | entries, written and linked | the full text of all your documents, and the entries, in extracts |
| Answers | "What do we know about it? What do we think of it?" | "Where is this discussed?" |
| Strength | structure, links, judgement | breadth, unexpected connections |
| Weakness | contains only what has been put into it (but Claude can extend it) | judges nothing, may miss a passage |

To answer you, Claude goes from the most elaborated material to the rawest:

1. the **catalogue** of entries and their **links**;
2. semantic search **in the entries**;
3. the same search **in the texts**, so as to quote exactly;
4. the **web**, when Babel is not enough.

What it finds in steps 3 and 4 then enriches the entries.

Babel contains only what has been put into it, but at your request Claude can extend it through its own bibliographic searches on the web, on a subject or for an article cited in one of your books. It looks for freely accessible versions (the author's website, HAL, arXiv, Gallica, Internet Archive, and so on), does not get around any paywall or protection, and downloads nothing without your agreement. The text it finds then enters Babel like any other document; whatever cannot be found is noted in a list, `a_trouver.md` (to be found).

## How a document enters Babel

Each document is processed **on its own**, from beginning to end, before the next one. When you add several, Claude puts them in a **queue** that runs in the background: it hands control back to you at once, you carry on working or close the conversation, and the queue moves forward by itself, one document after another. You can ask at any time how far it has got; at the end, Claude gives you a report.

For each document:

1. **Prepare.** A program extracts the text, chooses the name of the entry and opens the ingestion. A document that Babel cannot read (a PowerPoint file, a scan) does not enter the queue: Claude tells you about it and helps you convert it.
2. **Read, then compare.** A fresh agent (a Claude session that does nothing but this document) reads the whole text and notes its ideas in the document's own terms **before** looking at the wiki. It then reads the map of all the concepts and theses already formed, searches by meaning and by words, and opens the entries that bear on the document. After that it writes: the entry for the document, the new theses and concepts, and the links in both directions. If the file is not the document it was said to be, the agent sets it aside and says so.
3. **Close.** A program checks that the work has actually been done (the text read in full before the notes, the map read afterwards, the searches run, every link written along with its return link, no formal errors), then closes the ingestion.
4. **Review, then correct.** A second model, which did not write the entry and has no tools, compares it with the text: faithfulness to the argument, accuracy of each quotation and its page number, theses, concepts, clarity. A third agent corrects the errors found, after checking them against the text; if the sentence attached to a link changes, the entry at the other end is updated. Doubtful points are not corrected: they are reported to you.

There is a reason for working this way. A document read on its own is read in full, and compared with **everything** the wiki already contains; a new document benefits from the entries of those before it. Review by another model catches what the author of an entry no longer sees.

## At the start, then over time

You add your whole collection from the outset. **CLAUDE** indexes it, then makes the entries for five documents, which you read over, and then for all the others, through the queue. After that, each new document gets its entry when it arrives, at your request. A large initial collection takes time (a few minutes per document) and uses up a significant share of your subscription; Claude estimates the cost from the first five before starting on the rest. If a usage limit is reached, the queue resumes where it left off.

## The limits, plainly stated

- Claude can make mistakes, including in an entry, even a reviewed one. Any quotation intended for publication must be checked in the original document.
- The checking program proves that the work has been done, not that it has been done well: the judgement remains yours.
- Semantic search sometimes misses what is there. "I found nothing" does not mean "it does not exist". For a name or an exact phrase, ask for a word search as well.
- What Claude says from its general knowledge must be distinguished from what comes from Babel. Insist on that distinction.

# 2. Your folders and your documents

## The complete folder tree

`Babel` is a folder placed in your root folder. Everything that concerns it is kept there. The right-hand column says who creates what. The folder names are in French, because the programs rely on them; their meaning is given here.

```
your root folder/
├── CLAUDE.md                yours, to which two lines are added
├── your projects/           unchanged
└── Babel/                                                           YOU
    ├── sources/             the originals, never modified           YOU
    │   ├── moi/             me: what is yours                       YOU
    │   │   ├── publications/                                        suggestion
    │   │   ├── traductions/ translations                            suggestion
    │   │   ├── notes/       research notes, notebooks               suggestion
    │   │   ├── cours/       teaching                                suggestion
    │   │   ├── projets/     artistic projects                       suggestion
    │   │   └── archives/    letters, interviews, documents          suggestion
    │   └── autres/          others: what is by other people         YOU
    │       ├── textes/      books, articles, interviews             suggestion
    │       ├── images/      image archives                          suggestion
    │       └── audiovisuel/ sound, films, transcripts               suggestion
    ├── textes/              text versions of the documents          CLAUDE
    ├── wiki/                                                        CLAUDE
    │   ├── index.md         the catalogue
    │   ├── carte.md         the map: concepts and theses, one line each
    │   ├── citations.md     who refers to whom
    │   ├── log.md           log of additions
    │   ├── sources/         one entry per document
    │   ├── concepts/        ideas and theses
    │   └── entities/        reserved (people, works, places)
    ├── journal/             reports, queue, reviews                 CLAUDE
    ├── outils/              tools: the programs                     CLAUDE
    ├── index_semantique/    the index (do not touch)                CLAUDE
    ├── CLAUDE.md            Babel's rules                           CLAUDE
    ├── seul.md              instructions for reading a document     CLAUDE
    ├── corriger.md          instructions for correcting             CLAUDE
    ├── reecrire.md          instructions for rewriting              CLAUDE
    ├── ecartes.md           files without an entry, and why         CLAUDE
    └── a_trouver.md         to be found: the missing documents      CLAUDE
```

## YOU: what you prepare

Do nothing for now: these actions are set out in order in part 3.

1. In your root folder, create `Babel`, then inside it `sources`, then `moi` (me: what is yours) and `autres` (others: what is by other people).
2. **Copy** (do not move) your documents into `moi` and `autres`: your whole collection.
3. The subfolders shown above are suggestions. If your documents are already organised differently, copy your folders as they are.
4. **Rename nothing, convert nothing in advance.** Put everything in just as it is: Claude will tell you what it cannot read, and what to do about it (table below).

| Your documents | What happens |
|---|---|
| PDF, recent Word (`.docx`), plain text, EPUB, web pages, RTF, OpenDocument (`.odt`) | read directly |
| PowerPoint, Keynote, Pages, Excel, Numbers, old Word (`.doc`) | Claude tells you about them and asks you for a PDF; it can guide you, or do it itself if your computer allows. In a presentation, only the text of the slides is read: ask Claude to describe the diagrams and the images |
| Scanned PDF (photographs of pages, with no text) | Claude tells you about it and suggests text recognition |
| Images | Claude writes a description, which you correct |
| Sound recordings, films | a transcript is needed: ask Claude to produce it, or supply your own |
| Damaged, empty or password-protected file | Claude tells you about it and asks you for a readable version |

A PDF that you make yourself goes **next to the original, under the same name** (`cours.pptx`, `cours.pdf`). The original stays there, and Claude will not mention it again. Readable documents do not wait for the others.

**The only decision that falls to you: "mine" or "other people's".** It governs everything else, and Claude cannot always guess it.

- **`sources/moi`**: everything that is yours. First, what you have written, translated or designed: this is your thinking and your style, and Claude uses it to know what you have already said and to learn how you write. Then, what you hold without being its author: letters received, interviews, archives. Claude notes who made them, so as not to attribute them to you.
- **`sources/autres`**: the published works of others. Claude cites them, summarises them and discusses them, without confusing them with your own positions.
- A **translation** by you is both your text and someone else's. Put it in `moi/traductions`; the original goes in `autres`, and Claude links the two.
- Not sure? Put it in `autres` and say so.

## CLAUDE: what it does with your documents

- it converts them to text, without touching the originals;
- it **reports** those it cannot read, asks you for a PDF and offers its help;
- it builds the index and keeps it up to date;
- it writes, **names**, classifies and links the entries (entry names follow the pattern `year-author-short-title`; your files keep their own names);
- it maintains the catalogue, the map and the log, and checks consistency;
- it spots the documents you add later, and processes them through the queue.

## Presentations, images, sound, film

The index reads only text. Babel therefore tells you about presentations that need exporting to PDF, images without a description and recordings without a transcript, and leaves them aside in the meantime. **Ask Claude to take care of it**: it places the result next to the original, in a companion file with the same name followed by `.md`:

```
sources/autres/images/atlas-planche12.jpg
sources/autres/images/atlas-planche12.jpg.md
```

- **A presentation.** The PDF gives Babel only the text of the slides. Ask Claude for a companion file, a single one for the whole presentation, which gives in order the text of each slide and a description of its diagrams and images. The presentation will have a single entry, like a book or an article.
- **An image**, or a coherent series: the author, the date, the provenance, the rights, then a description (what can be seen, the inscriptions, the context) and, separately, the interpretations.
- **A sound recording or a film**: the transcript, with time markers. Claude will tell you whether a tool has to be installed first.

**YOU** correct these texts and add what the document does not say: who, where, when.

**To have Claude do this as a matter of course**, without your having to ask each time, give it the rule once and for all:

```
babel: from now on, when I add a presentation, an image, a sound recording
or a film, write the description or the transcript yourself, then put the
document in the queue, without asking me. Note this rule in
Babel/CLAUDE.md.
```

## Rights and confidentiality

- **CLAUDE** notes the rights situation on each entry ("public domain", "all rights reserved", "shared privately", and so on).
- **Everything you put in `sources/` is indexed.** The index is private and stays on your computer.
- The documents stay on your computer, and the index is calculated there. However, **what Claude reads in order to answer you or to make an entry is sent to Anthropic**. **YOU**: for sensitive documents (other people's unpublished work, correspondence, personal data), decide before adding them, and check the privacy settings of your account.

## Babel's rules: `CLAUDE.md`

This is the most important file. **You never have to open it or write in it.** There are two:

- **`Babel/CLAUDE.md`** contains Babel's rules. **CLAUDE** writes it after asking you some questions (step 5 of part 3); its template is in 6.2. Beside it are three sets of instructions for the queue's agents: reading a document (`seul.md`), correcting after review (`corriger.md`) and rewriting an entry (`reecrire.md`).
- **The `CLAUDE.md` in your root folder** remains yours. Claude suggests adding two lines to it, so that it knows where to find Babel's rules when you call on it.

The rules grow with use: when **YOU** correct Claude or express a preference, ask it to make a rule of it, and Claude will write it in.

Claude does not merely promise to follow the ingestion rules: a small program, installed with Babel, records what it has actually opened and searched, and as long as a step is missing, it refuses to close the entry. It proves that the work has been done, not that it has been done well: that is the role of the review, and then yours.

# 3. Installation, step by step

Follow the seven steps in order. Move on to the next only when the previous one is finished.

**You need:** the Claude app, with a subscription that includes Claude Code, a Mac with 5 GB free, and an internet connection. (On Windows or Linux the procedure is the same and Claude will adapt the commands, but it has not been tested.)

| Step | Where | What you do | At the end, you have |
|---|---|---|---|
| 1 | Finder | create the folders | `Babel/sources/moi` and `autres`, empty |
| 2 | Finder | copy your documents | your whole collection in `Babel/sources/` |
| 3 | Finder | copy this guide | the guide in `Babel` |
| 4 | Claude | send message 1 | the tools installed |
| 5 | Claude | send message 2 | Babel's rules |
| 6 | Claude | send message 3 | the whole collection ready to be queried |
| 7 | Claude | send message 4, then message 5 | the entries |

## Step 1: create the folders (Finder)

In your root folder (the one Claude already works in), create a folder named exactly `Babel`, inside it a folder `sources`, and inside that two folders: `moi` (me) and `autres` (others).

If you do not yet have a root folder in Claude, create one, for example in Documents, then create `Babel` inside it.

If you wish, add subfolders to organise things. This is optional: you can also create none, or keep your own folders and copy them as they are in step 2.

```
Babel/sources
├── moi                  (me)
│   ├── publications
│   ├── traductions      (translations)
│   ├── notes
│   ├── cours            (teaching)
│   └── projets          (projects)
└── autres               (others)
    ├── textes           (texts)
    ├── images
    └── audiovisuel      (sound and film)
```

## Step 2: copy your documents (Finder)

Copy all your documents (hold down the Option key while dragging them) into `Babel/sources/moi` and `Babel/sources/autres`, as explained in part 2. Only what is copied there enters Babel.

## Step 3: copy this guide (Finder)

Copy the file `guide_Babel_EN.md` into `Babel`, next to the `sources` folder, and **leave it there**: Claude goes back to it when in doubt.

```
Babel
├── guide_Babel_EN.md
└── sources
    ├── moi        (your documents)
    └── autres     (other people's documents)
```

## Step 4: install the tools

In the **Code** tab, send message 1. Claude installs the tools, creates the other folders, the programs and the instructions, then checks them. When it has finished, carry on in the same conversation. Read each request before accepting it. If the Mac asks for your password, only you type it.

**Message 1**

```
Read the whole of the file Babel/guide_Babel_EN.md, then build Babel as
described in its part 6. Do everything yourself. Before each installation
or download, tell me in one sentence what it is and wait for my agreement.
Do not move, modify or rename anything outside Babel. Show me the lines
you suggest adding to my CLAUDE.md and wait for my agreement. Finish by
checking that everything works.
```

## Step 5: get acquainted

Send message 2 and answer the questions. Claude writes Babel's rules.

**Message 2**

```
babel: ask me, one at a time, the questions you need in order to write
Babel's rules: who I am, my languages, my projects, my fields of
research, the way I work. Then write Babel/CLAUDE.md and show it to me.
```

## Step 6: make the collection searchable

Send message 3. The first time may take a long while: leave the computer on.

**Message 3**

```
babel: take an inventory of Babel/sources/. Tell me what is there, what
causes problems (formats you cannot read, scans, duplicates), and how you
can help me convert those documents. Then convert the rest to text and
build the index. Do not make any entries yet.
```

## Step 7: make the entries

Send message 4. Claude puts five documents in the queue and hands control back to you; the queue works in the background, a few minutes per document. When it has finished, Claude tells you. Read these five entries closely, because their quality sets that of the ones to come, and say what is wrong: Claude turns your remarks into rules.

**Message 4**

```
babel: add five varied documents, including some of mine if there are any.
When their entries are done, show them to me so that I can correct the
style, and tell me how much the rest of the collection would cost.
```

Then, when you are happy with the five entries, send message 5: the queue makes all the others, without asking you anything. You can close the conversation; ask `babel: where are we` whenever you like.

**Message 5**

```
babel: update
```

The installation is complete.

# 4. Day to day

**A new document** is copied straight into `Babel/sources/moi` or `Babel/sources/autres`, and then you say `babel: update`. Claude spots what is new and puts it in the queue: text extraction, entry, links, review, correction, index. It does not watch the folder by itself: it looks when you ask it to.

Back up your root folder (Time Machine is enough): over time, the wiki becomes the most valuable thing you have. Avoid a continuously synchronised folder (iCloud, Dropbox), which can damage the index. Optional: install Obsidian and open `Babel` as a "vault", to leaf through the wiki and see its links.

## The formulas

They all begin with `babel:`. This is the word that tells Claude to use Babel; without it, Claude works as usual.

| You say | What happens |
|---|---|
| `babel: hello` | Claude rereads Babel's rules and says where the work stands |
| `babel: update` | the new documents in `sources/` are put in the queue; Claude hands control back to you |
| `babel: add …` | this document, or this folder, is put in the queue |
| `babel: read with Opus` | Opus replaces Sonnet as the reader of the documents that follow (about twice the cost); `babel: read with Sonnet` to switch back |
| `babel: where are we` | what the queue has done, what it is doing, what is left |
| `babel: stop the queue` | the queue stops after the current document |
| `babel: rewrite the entries for …` | the entries for this document are redone, for example after a new version |
| `babel: …` | an answer drawn from Babel, with the entries used |
| `babel: goodbye` | a report, an update, the matters outstanding |

When a queue ends, Claude tells you in a few lines what has been done, what has been set aside and why, which documents it cannot read and you need to convert, and what you have to decide: the doubts raised by the reviews, an idea of uncertain origin, a file that was not the right one.

## Examples of requests

You speak normally, after the word `babel:`. Claude chooses its tools according to the nature of the question: the entries and their links for what has been understood; RAG, the search by meaning in the texts, to find, for example, a theme in passages when you know neither the exact words nor the document, or to relate texts that do not cite each other; often both. Claude also uses it when writing the entries, to find connections.

**Finding**

- "babel: Where have I already written about slowness of gesture, even without using the word?"
- "babel: Which texts, in any language, speak of an attention without an object?"
- "babel: I read a page about a gardener who does not intervene. Find it."

**Writing a book or an article**

- "babel: Review what Babel contains on the ecology of attention, separating my theses from those of others."
- "babel: Here is my paragraph. Who, among my sources, would say the opposite?"
- "babel: What have I published on this, and how does my current text depart from it?"
- "babel: Check every quotation in this chapter against the originals."

**Translating**

- "babel: How have I translated this term in my previous translations? Give the passages side by side."
- "babel: Open a concept entry for this untranslatable word, with the choices of the other translators present in Babel and my own."
- "babel: Does this author use this image elsewhere?"

**Creating and exploring concepts**

- "babel: Which ideas in Babel are close without being linked? Suggest three connections, and say what separates them."
- "babel: What I call 'availability' here: is it a concept already named elsewhere?"
- "babel: Put this intuition to the test: arguments for, objections, what I should read."

**Imagining artistic projects**

- "babel: In the image archives, find gestures of gathering and picking. Connect them with the texts on attention."
- "babel: Which artists in my entries have worked with the audience as their material? What has none of them tried?"
- "babel: Build an atlas: twelve documents, images and texts, in the order that brings a problem to light."

**Teaching**

- "babel: Prepare a two-hour session on this concept: a document to look at, a short text to read, an exercise."
- "babel: Which entries form a path for someone discovering this field? Suggest a reading order."

**Looking for new references**

- "babel: Find what has appeared in open access on this subject in the last five years, and tell me what adds to what I have."
- "babel: This book cites an article I do not have. Look for it."

**Maintaining**

- "babel: What is Babel missing on this subject? Add it to `a_trouver.md`."
- "babel: Look for contradictions between the entries on this theme."
- "babel: Which entries rest only on a summary or a commentary?"
- "babel: What have we added in the past month, and what does it change in my theses?"

These examples set no limits. Babel can also help to prepare an exhibition, an application, a lecture, a correspondence.

# 5. Optional: the collaborative work folder

*You can skip this part. Babel as described so far is complete without it: you add documents, you query them, you build the wiki.*

You can also **write with Claude**. A folder `Babel/travaux/` (work in progress) then serves as a shared space: **YOU** and **CLAUDE** both write in it. `sources/` contains what is finished and nobody modifies; `travaux/` contains what is in the making.

```
Babel/travaux/
└── <project>/             one folder per project
    ├── regles_de_style.md the rules of style
    └── archive/           the previous versions
```

You choose how much to leave to Claude, project by project: only reading over and checking, suggesting an outline or a variant, or truly writing together.

**One example among others: a book in two voices.**

1. You discuss the chapter: what it should say, and with what material from Babel.
2. One of you writes a first draft, you or Claude.
3. You annotate it in Word, with tracked changes and comments.
4. Claude accepts your corrections, replies to your comments, and proposes its own changes in the same way.
5. And so on, until the chapter holds together. Every version is kept.

From your corrections, Claude derives **rules of style**, which it rereads before writing. Ideas born along the way become wiki entries, marked `collaborative`. The same folder suits a translation, a course or the dossier for an exhibition.

**To activate it, send Claude:**

```
babel: I want to work with you on a project: [title, in two sentences].
Create the folder Babel/travaux/ for this project and add to
Babel/CLAUDE.md the rules for collaborative work described in part 5 of
the guide. Then ask me how we are to divide the writing between us.
```

**The rules that Claude then adds to `Babel/CLAUDE.md`:**

- Write in a text only on an explicit instruction. A question or a comment is not agreement.
- Before regenerating a document already delivered, carry over the author's changes; if the file is open, ask for it to be saved and closed.
- Revise with tracked changes; archive every version; `archive/` is not indexed.
- After each round of feedback, note the rules of style that emerge from it.

# 6. Specification, for Claude

*Everything that follows is addressed to Claude. There is nothing in it for you to do.*

## 6.1 Installation

**All commands are run from the root folder**, and refer to Babel as `Babel/…`. Nothing outside `Babel` may be created, modified or moved, with two exceptions, after agreement: the lines added to the root `CLAUDE.md`, and the connection of the protocol check in the root `.claude/settings.json`.

1. Basic tools. Check what is already there (`which python3.12 pdftotext pandoc brew`) and install only what is missing. If Homebrew is absent, guide its installation from brew.sh (it asks for the password, which only the person types). Then, for what is missing only:

```bash
brew install python@3.12 poppler pandoc
```

Tell the person beforehand that Homebrew may, in passing, update components on which these tools depend; putting `HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_UPGRADE=1` before the command avoids this.

2. The `claude` command (Claude Code on the command line): Babel's queue uses it to launch a fresh agent for each document. Check `which claude`; if it is missing, suggest installing it by Anthropic's official method, and wait for agreement.

3. Babel's Python environment:

```bash
/opt/homebrew/bin/python3.12 -m venv Babel/.venv
```

The full path designates Homebrew's Python: another `python3.12` (Anaconda's, for example) may come before it. On a Mac with an Intel processor, the path is `/usr/local/bin/python3.12`.

```bash
Babel/.venv/bin/pip install chromadb==1.5.9 sentence-transformers==5.6.0 pyyaml
```

These version numbers are the ones that have been tested. Change them only if you run `eprouver.py` again.

4. Folder tree (what the person has put in `Babel/sources/` does not move):

```bash
mkdir -p Babel/sources/moi Babel/sources/autres Babel/textes Babel/outils Babel/journal Babel/wiki/sources Babel/wiki/concepts Babel/wiki/entities Babel/index_semantique
```

5. Write into `Babel/outils/` the nine programs of section 6.9, **verbatim**, and into `Babel/` the three sets of instructions of section 6.3 (`seul.md`, `corriger.md`, `reecrire.md`), verbatim. Copy them with the Write tool, block by block, without summarising or "improving" anything: the programs depend on one another (names of sections, files and fields).
6. Create `Babel/CLAUDE.md` (template 6.2), `Babel/wiki/log.md` (one line: `# Ingestion log`), `Babel/a_trouver.md` (a title), `Babel/ecartes.md` (one line: `# Fichiers écartés`).
7. Suggest adding the lines below to the root `CLAUDE.md` (create it if it does not exist), and wait for agreement:

```markdown
## Babel (knowledge wiki)
For any message beginning with "babel:", read Babel/CLAUDE.md and follow it.
```

8. Check: create a short test note in `Babel/sources/moi`, run the programs `extraire.py`, `indexer.py`, `chercher.py`, `controler.py` and `file.py etat`, then delete the test note and reindex. The first indexing downloads the index model (about 500 MB): ask for agreement.
9. Connect the protocol check: tell the person that this adds three "hooks" (commands that Claude Code runs by itself) to the file `.claude/settings.json` in the root folder, without touching the rest, and wait for agreement. Then:

```bash
Babel/.venv/bin/python Babel/outils/ingerer.py installer
```

   Never tell the person to open a new conversation, either here or at the end of the installation: they carry on in the same one, and the next step is message 2. The queue's agents, launched separately, load the check when they start.

## 6.2 Template for `Babel/CLAUDE.md`

The template below is filled in for an example: an essayist who works in English on attention. Replace "Qui je suis" (who I am) and "Projets en cours" (current projects) with the person's answers (step 5), and the example concept ("ecology of attention") with an example from their field; keep all the rest, then enrich it with each correction. The section titles of the entries stay in English, whatever the person's language: the programs read them. The content of the entries is in English by default, even if the person works in another language; "Qui je suis" says which language to speak to them in. If they expressly ask for entries in another language, warn them that quality may drop with Sonnet, suggest Opus (`file.py lecteur opus`), then change the language everywhere it is set: `CLAUDE.md`, `seul.md`, `corriger.md`, `reecrire.md`, `outils/relire.py`.

**Note for Claude: the files are in French.** This template, the instructions of 6.3 and the programs of 6.8 onwards are written in French. They work as they are: copy them verbatim and do not translate them, because the programs read some of their headings (for example `## Concept et thèse` and `## Thèses des documents`). Apart from the replacements described above, only fill in "Qui je suis" from the person's answers, stating their language. Where these files say "fiche", this guide says "entry"; Always speak to the person in their own language, and translate for them what the programs print. The person may use the English formulas of this guide or the French ones of the rules; all of them must work:

| English formula | French formula |
|---|---|
| `babel: hello` | « babel: bonjour » |
| `babel: update` | « babel: mets à jour » |
| `babel: add …`, `babel: ingest …` | « babel: ajoute … », « babel: ingère … » |
| `babel: read with Opus`, `babel: read with Sonnet` | « babel: fais lire par Opus », « babel: fais lire par Sonnet » |
| `babel: where are we` | « babel: où en est-on » |
| `babel: stop the queue` | « babel: arrête la file » |
| `babel: rewrite the entries for …` | « babel: réécris les fiches de … » |
| `babel: goodbye` | « babel: ciao » |
| `babel: …` (any question or request) | « babel: … » |

~~~~markdown
# Babel : règles

## Qui je suis
Essayiste. Je travaille en anglais ; parle-moi en anglais. Champ de recherche : l'attention.
Projet en cours : un essai sur l'attention.

## Mes exigences
- Réponds dans ma langue (ci-dessus). Tout le contenu des fiches du wiki est rédigé en anglais, quelle que soit ma
  langue, guillemets anglais “ ” compris ; les citations restent dans la langue du texte. Les titres de sections sont en anglais aussi (modèle ci-dessous : ## Argument, ## Scope…).
- Distingue toujours ce qui vient de Babel de ce qui vient de tes connaissances
  générales.
- N'invente jamais une référence, une citation, une page. Si tu ne sais pas, dis-le.
- Toute citation est vérifiée dans le texte original avant d'être donnée.
- Ne modifie jamais un texte que j'écris sans que je l'aie demandé. Une question
  n'est pas un accord. Propose, puis attends.
- Ne modifie, ne renomme, ne déplace et ne supprime aucun fichier de
  Babel/sources/, ni rien que tu n'aies créé. Ajouter est permis.
- En dehors de Babel, ne touche à rien.
- Ne télécharge rien et n'envoie rien à l'extérieur sans mon accord.
- Fais tout toi-même : ne me demande pas de nommer, classer ou convertir.

## Commandes (lancées depuis le dossier racine)
Écrire et modifier les fichiers avec les outils Write et Edit, jamais par une commande (python -c, echo,
sed…) : seules les commandes ci-dessous sont permises, et Grep sert à chercher par les mots.
Lancer chaque commande seule et écrite en entier : ni « cd », ni variable, ni boucle, ni plusieurs
commandes enchaînées. Les permissions refusent les formes composées. Les agents reçoivent cette consigne.
Babel/.venv/bin/python Babel/outils/extraire.py
Babel/.venv/bin/python Babel/outils/indexer.py
Babel/.venv/bin/python Babel/outils/controler.py
Babel/.venv/bin/python Babel/outils/chercher.py "idée 1" "idée 2" [--dans wiki|textes] [--sauf nom-du-document]
Babel/.venv/bin/python Babel/outils/file.py ajouter Babel/sources/…|nouveaux   (la file, en arrière-plan)
Babel/.venv/bin/python Babel/outils/file.py etat|suivre|arreter|lecteur
Babel/.venv/bin/python Babel/outils/ingerer.py etat|suspendre|abandon nom-de-la-fiche
Babel/.venv/bin/python Babel/outils/ingerer.py chercher nom-de-la-fiche "idée 1" "idée 2"
Babel/.venv/bin/python Babel/outils/ingerer.py relier Babel/journal/ingestion/nom-de-la-fiche.liens.json
Babel/.venv/bin/python Babel/outils/ingerer.py finir nom-de-la-fiche     (vérifie et clôt le document)
Babel/.venv/bin/python Babel/outils/relire.py nom-de-la-fiche             (relecture indépendante)

## Concept et thèse
Un concept est une unité de sens ; une thèse est une assertion susceptible d'être vraie ou fausse.
Un concept est une idée neuve, une vision du monde, qui
apporte de nouvelles approches opérationnelles dans la recherche ;
dans la meilleure des situations, il ouvre un champ d'idées nouveau et fécond. Un concept est opératoire. Il peut être
associé à une définition (« nous appelons *écologie de l'attention* l'ensemble des lieux et des rythmes qui… »).
D'un concept on ne dit pas qu'il est vrai ou faux : il est pertinent, fécond, mal formé, à affiner.
Une thèse peut toujours se reformuler en une proposition que l'on peut nier, défendre ou réfuter :
« je soutiens que… ».
Toute thèse mobilise des concepts ; un concept peut être posé sans qu'aucune thèse soit encore
affirmée.
Un concept est attaché à un nom ou à une expression forgée qui permet de le reprendre. Pour un
concept d'autrui, ce nom doit être attesté chez son auteur.
Le vrai critère est la nouveauté du sens : un concept est une expression, néologisme ou mots
ordinaires, qui fait naître un sens nouveau au moment où elle est posée. La reprise par plusieurs
sources en est une conséquence et un indice, non une condition. Opposer ou reformuler des termes
déjà compris, pour condenser une affirmation, donne une thèse et non un concept.

## Thèses des documents
En général un article ou un chapitre de livre porte une thèse générale ; quelquefois aucune ;
quelquefois plusieurs, rarement plus de deux ou trois. Chaque fiche de document a une section
« ## Theses » : chaque thèse, en une proposition que l'on peut contester, devient une fiche de thèse
ou est rattachée à une thèse existante avec sa relation (elle l'appuie, la nuance, la contredit) ;
une thèse écartée l'est avec sa raison. S'il n'y en a pas, la section le dit. La carte porte chaque
thèse en une phrase.

## Fiches : une par document
Fidélité : garder les modalisations de l'auteur (« probablement », « dans une certaine mesure ») ;
ne pas durcir une nuance en opposition (« non par… mais par ») ; une citation garde ses restrictions.
Ne jamais prêter à un auteur un rapprochement qu'il ne fait pas (« Young cite Dennett » s'il ne le
cite pas) ; ne jamais écrire « lecture de Claude » : une relation écrite est une lecture. Une fiche de thèse énonce UNE proposition ; ses appuis vont dans Development.
Ne jamais donner comme position de l'auteur une formule qu'il juge lui-même trompeuse, une hypothèse
qu'il écarte, ni ce qu'il rapporte d'autrui.
Clarté : écrire pour un lecteur qui n'a pas lu le texte. Mots simples, phrases complètes ; un titre de
thèse est une phrase que l'on comprend seule ; pas de formule abstraite qui condense sans expliquer
(« la norme de la croyance tient aux conditions d'application du concept » : quelle norme, quel
concept ?) : dire de quoi il s'agit, avec l'exemple de l'auteur s'il en donne un. Un mot technique de
l'auteur est expliqué à sa première apparition.
Une absence (« le mot n'apparaît pas », « l'auteur ne cite pas X ») ne s'affirme qu'après l'avoir
cherchée dans le texte avec Grep. La page d'une citation est celle où se trouvent les mots cités : le texte
extrait d'un PDF porte « [page PDF n] » au début de chaque page ; donner la page imprimée si le document
en a une (la déduire du repère), sinon la page du fichier, écrite « p. n » (jamais « p. PDF n »). Une phrase qui passe d'une page à l'autre : « p. n-n+1 ».
Dans une fiche de concept ou de thèse, chaque renvoi à une page nomme son document : le premier par un
lien, « ([Dennett 1971](../sources/1971-dennett-intentional-systems.md), pp. 87-90) », les suivants
« (Dennett 1971, p. 89) » ; jamais « (p. 89) » ni « (1971, p. 89) » seuls : la fiche réunira plusieurs documents.
Un titre de thèse est une seule proposition, en une phrase : 25 mots visés, 35 au plus (au-delà, le
contrôle refuse) ; conditions, exemples et exceptions vont dans Development, une nuance de plus dans resume.
Ne pas écrire dans une fiche l'état du wiki (« absent de Babel », « aucune autre fiche ») : il change à
chaque ajout. Un texte manquant va dans a_trouver.md ; un document ajouté plus tard sera relié par son ingestion.

Tout document de sources/ a sa fiche, ou figure dans Babel/ecartes.md avec la raison, une ligne
par fichier : « - sources/autres/nom.pdf — fichier vide ».
Nom du fichier, identique au champ id : année-auteur-titre-court.md pour un document ; le nom de
l'idée pour un concept (ecologie-attention.md) ; these- et l'énoncé abrégé pour une thèse.
Titre d'un document : son titre original, exactement, dans sa langue ; jamais traduit ni changé.
Titre d'un concept d'autrui que son auteur nomme dans une autre langue que l'anglais : toujours
« nom en anglais (nom de l'auteur) », par exemple « Tertiary retention (rétention tertiaire) » ; sans
traduction établie, en forger une et garder le nom de l'auteur entre parenthèses. Concept nommé en
anglais par son auteur, ou qui est de moi (origin: self) : son nom seul.
Auteur inconnu : authors: ["inconnu"] ; dans sources/moi, demander à la personne si le texte est
d'elle. Image : auteur et provenance d'après son fichier compagnon ; ce qu'il ignore est dit inconnu.

En-tête à remplir :
---
id: 1998-nom-titre-court
kind: reference
origin: imported
type: article
title: "Readable title"
authors: ["Nom, Prénom"]
year: 1998
lang: en
themes: [attention]            # réutiliser les mots-clés existants
projects:                      # facultatif : à quoi la fiche sert
  nom-du-projet: "pourquoi"
rights: "all rights reserved"
files: ["sources/autres/nom original.pdf"]            # l'original, à partir de Babel/
texts: ["textes/autres/nom original.pdf.txt"]         # le texte indexé ; pour un .md ou .txt,
                                                      # l'original lui-même
date_added: "2026-01-15"
---

kind (nature) et dossier dans Babel/wiki/ :
- reference : document de Babel/sources/autres : œuvre publiée d'autrui (fiche dans wiki/sources/)
- source : document de Babel/sources/moi : tout ce qui est à moi, que j'en sois l'auteur ou le détenteur
  (écrits, lettres, entretiens, archives) (fiche dans wiki/sources/)
- concept : idée attachée à un nom ; thesis : affirmation contestable (concepts/)
- entity : personne, collectif, œuvre, lieu, événement (entities/) ; pas de fiche d'entité pour l'instant

origin (provenance) :
- reference : imported (document en main), analysis (web seul), secondary (d'après qui le cite)
- source : self, shared, external
- concept, thesis : self, external, collaborative (née du dialogue)
- entity : pas d'origin

type (forme), listes fermées :
- reference : article, book, chapter, dissertation, catalogue, interview, web_page,
  artwork, image_set, film, audio, other
- source : publication, translation, research_notes, teaching, artwork, artistic_project,
  archive, image_set, transcript, correspondence, other
- entity : person, collective, work, place, event, institution
- concept, thesis : pas de type

resume : une ligne (300 caractères au plus), obligatoire pour concept et thèse, tenue à jour ;
c'est elle qui compose la carte (wiki/carte.md). Le resume d'une thèse d'autrui dit qui la soutient
(« Dennett argues that… ») ; « I argue » est réservé à mes propres thèses.

Corps (titres de sections en anglais, exactement ceux-ci ; tout le contenu en anglais, sauf les
citations, recopiées dans la langue du texte) :
- document : ## Source (liens), ## Argument, ## Passages (citations exactes, pages),
  ## Scope, ## Theses, puis les sections de liens, séparées :
  (sous ## Theses, chaque thèse retenue est un lien vers sa fiche de thèse, avec ce que le texte en fait et
  le passage ; une thèse écartée y reste en texte, avec sa raison)
  ## Concepts : les concepts seulement (pas les thèses), chacun avec, en une phrase, ce que le texte en dit
  (son contenu, pas seulement le geste : « Dennett calls an intentional system any system whose behaviour
  can be predicted by ascribing beliefs and desires to it, whatever it is made of », et non
  « this text introduces the concept »), puis le passage qui le dit (pas celui qui se borne à le nommer) ;
  s'il n'y en a aucun, dire pourquoi ;
  ## Links : les documents liés à celui-ci, dans les deux sens : ceux que ce document touche (ses verdicts
  « meme » ou « forte »), et ceux qui le touchent, ingérés après lui (ligne écrite par le programme, jamais à
  la main) ; s'il n'y en a aucun, la section reste vide, sans explication ;
  ## Main references, en dernier : les travaux sur lesquels le document s'appuie ou qu'il discute
  (auteur, titre, année, et la page où il les cite ; cinq à dix, en texte, sans lien ; par ordre alphabétique
  des auteurs, puis par année : « - Name, First name, *Title*, year (p. n) »).
  Sans pagination, situer un passage par sa section ou son début de paragraphe.
- concept, thèse : ## Definition, ## Development, ## Sources, ## Relations, et
  ## Relation to my work si origin: external
Les liens sont relatifs, et la phrase qui les porte dit la relation. Une de mes
traductions (source, type translation) est reliée à la fiche de l'original.

## Présentations, images, sons, films
Chaque image ou série reçoit un fichier compagnon nom.ext.md (auteur, date,
provenance, droits, description ; interprétations à part). Son et film :
transcription avec repères de temps. La fiche cite le compagnon dans texts.
Présentation : regarder chaque diapositive du PDF et écrire un compagnon nom.pdf.md qui contient, diapositive par
diapositive, TOUT son texte et la description de ses schémas et images : l'agent lit ce fichier à la place du PDF.
Un seul compagnon et une seule fiche par présentation. Document de ce genre sans compagnon : proposer de l'écrire
avant de l'ajouter à la file. Si la personne demande que ce soit fait d'office, noter sa règle dans « Mes exigences »
et l'appliquer sans redemander ; seule l'installation d'un outil demande encore son accord.

## Droits
Tout ce qui est dans Babel/sources/ est indexé. Noter la situation des droits dans
le champ rights, utile avant de citer ou de reproduire.

## Nouvelles références
Vérifier qu'elle n'est pas déjà là. Chercher une version librement accessible.
Ne contourner aucun péage, protection ou test anti-robot. Demander avant de
télécharger ou de donner mon adresse. Contrôler que le fichier est le bon texte,
complet. Ce qui n'a pas été lu n'est pas présenté comme lu (analysis, secondary).
Introuvable : le noter dans Babel/a_trouver.md et me le rappeler.

## À savoir
- Babel/wiki/index.md est fabriqué par controler.py : ne pas l'écrire à la main.
- Pour un nom ou une expression exacte, chercher aussi les mots dans les fichiers
  de Babel/textes/ et Babel/sources/ : la recherche par le sens peut les manquer.
- Ne jamais me dire d'ouvrir une nouvelle conversation : tout se fait dans celle-ci.
- Ne pas changer les réglages de l'index sans relancer eprouver.py.
- Le détail est dans le guide (Babel/guide_Babel.md, ou guide_Babel_EN.md en anglais), partie 6 : le relire en cas de doute.

## Documents que Babel ne sait pas lire
extraire.py, controler.py et file.py les signalent (liste : Babel/journal/a_convertir.md) : PowerPoint, Keynote,
Pages, Excel, ancien Word (.doc), scans, fichiers protégés ou abîmés, images sans description, sons et films.
- Toujours me le dire, dès l'inventaire ou l'ajout, et encore dans le compte rendu : combien, lesquels (regroupés
  par format si la liste est longue), et le geste à faire. Ne jamais en passer un sous silence. Les autres
  documents n'attendent pas : ils entrent dans la file.
- Me demander de les convertir en PDF et de ranger le PDF à côté de l'original, sous le même nom (cours.pptx,
  cours.pdf) : « mets à jour » le prendra, et l'original ne sera plus signalé.
- Proposer mon choix d'aide : 1. me guider pas à pas dans le logiciel ; 2. convertir toi-même, si un logiciel
  de cet ordinateur le permet (LibreOffice : soffice --headless --convert-to pdf), ou après en avoir installé un
  avec mon accord ; 3. laisser le document de côté (une ligne dans Babel/ecartes.md : il ne sera plus signalé).
- Scan : proposer une reconnaissance de texte (ocrmypdf, à installer avec mon accord, dans la langue du document) ;
  le résultat se range à côté du scan, sous le nom nom.ocr.pdf. Image : la décrire. Son, film : proposer une transcription.
- Avant de convertir, attendre mon accord. Ne jamais modifier ni remplacer l'original. Après, comparer le PDF à
  l'original (nombre de pages ou de diapositives, notes, caractères) et me dire ce qui s'est perdu.
- Un fichier protégé par un mot de passe ou un verrou numérique ne se force pas : me demander une version lisible.

## Ajouter des documents : la file
Tout document entre par la file (outils/file.py) : un document après l'autre, en arrière-plan, chacun lu et
croisé par un agent neuf qui suit Babel/seul.md, puis relu (relire.py) et corrigé (Babel/corriger.md) une fois
clos. Ne jamais ingérer soi-même dans la conversation ; une seule ingestion ouverte à la fois.
- « babel: ajoute … », « babel: ingère … » : Babel/.venv/bin/python Babel/outils/file.py ajouter, suivi des
  chemins (fichiers ou dossiers de Babel/sources/). « babel: mets à jour » : file.py ajouter nouveaux (extrait les
  textes et prend les documents sans fiche, ceux de sources/moi d'abord). Rendre la main AUSSITÔT, en une phrase :
  combien de documents sont dans la file. Puis lancer Babel/.venv/bin/python Babel/outils/file.py suivre avec
  l'outil Bash en arrière-plan (run_in_background) : il écrit une ligne par document clos et se termine avec la
  file ; à la fin, transmettre le compte rendu en quelques lignes (clos, mis de côté et pourquoi, coût, ce que la
  personne doit trancher : doutes des relectures, points « to check » de log.md, concepts créés).
- Si la personne donne une consigne propre à un document (« des citations courtes », « surtout le chapitre 3 »),
  ou pour un livre collectif (attribuer chaque idée à l'auteur de sa section) : ajouter --consigne "…" à la
  commande. Elle complète Babel/seul.md et ne l'allège jamais.
- « babel: fais lire par Opus » : dire que la lecture coûtera environ deux fois plus, puis, si la personne confirme,
  file.py lecteur opus. Retour : file.py lecteur sonnet. Ne jamais changer de lecteur de soi-même.
- « babel: réécris les fiches de … » : suivre Babel/reecrire.md.
- « babel: où en est-on » : file.py etat. « babel: arrête la file » : file.py arreter (après le document en cours).
- Ne rien demander à la personne pendant la file. Un document fautif est mis de côté avec sa raison
  (Babel/ecartes.md) et la file continue ; une ingestion inachevée est suspendue avec ce qui manque ; tout cela
  est dit dans le compte rendu.
- Fonds initial : d'abord une file de cinq documents variés (dont sources/moi, qui fixe les concepts de la
  personne), dont elle relit les fiches ; puis, à sa demande, « mets à jour » pour tout le reste. Annoncer le coût
  d'un grand fonds avant de le lancer, estimé d'après les cinq premiers (journal/file/compte_rendu-…).

## Ingérer un document : les étapes
Principe : un document entre dans Babel quand il est lu, compris dans ses propres termes,
confronté à tous les concepts du wiki, relié dans les deux sens, et que la trace en est écrite.
Les documents se rencontrent dans les concepts : c'est par eux que passe le croisement.
L'agent de la file fait tout, du tour 1 à « ingerer.py finir », dans l'ordre de Babel/seul.md ; les numéros
ci-dessous sont ceux que vérifie « ingerer.py finir ». Lire le texte, la carte et les fiches avec l'outil Read,
et non par une commande : seul Read laisse une trace.

A. Préparer (fait par la file, sans agent)
1. Identifier : la file ne reprend pas un fichier qu'une fiche décrit déjà (champ files ou texts) ; même texte
   sous un autre format ou un autre nom : une seule fiche, qui liste tous les fichiers ; autre édition,
   traduction, version revue : une fiche à part, reliée à la première.
2. Extraire (extraire.py). Document que Babel ne sait pas lire : hors de la file, et signalé (voir plus haut).
   Une image : d'abord son fichier de description ; un son, un film : d'abord la transcription, avec les repères
   de temps.
3. Contrôler, sur le document lui-même et non sur le nom du fichier : bon document, complet, lisible ; auteur,
   titre, date, pagination (agent, tour 2).
   - Autre contenu que celui annoncé, ou fichier vide : ne pas ficher sous le titre annoncé ; ingerer.py
     abandon, une ligne dans ecartes.md, le manque dans a_trouver.md.
   - Document partiel (extrait, résumé) : le ficher, en le disant dans la section Source, et noter le texte
     complet dans a_trouver.md.
   - Fichier qui contient d'autres textes (numéro de revue, actes) : le dire sous ## Source avec les pages de
     chacun ; argument, thèses et citations ne se prennent que dans les pages du document.
4. Indexer (indexer.py, lancé par « ingerer.py finir »).

B. Comprendre, avant de regarder le wiki
5. Lire le document en entier, avec Read, par morceaux (offset, limit) s'il est long, jusqu'à la dernière ligne.
   Un livre se lit par parties, en notant les pages.
6. En tirer, dans ses propres termes, et l'écrire dans journal/ingestion/NOM.notes.md avant d'ouvrir la carte :
   sa thèse principale et ses thèses ; ses concepts (nom attesté, définition en une phrase) ; les personnes et
   œuvres qui comptent ; ses références principales ; quelques passages exacts, avec la page. Distinguer ce que
   l'auteur soutient de ce qu'il rapporte d'autrui. La carte reste fermée tant que ces notes manquent.

C. Confronter
7. Lire en entier la carte des concepts et des thèses (wiki/carte.md) : chaque idée notée est la même qu'une
   fiche existante (peut-être sous un autre nom), voisine (elle la précise, la nuance, la contredit), ou nouvelle.
   Regarder en particulier les thèses de la personne (origin: self).
8. Ouvrir avec Read les fiches qui semblent porter une relation forte avec le document ; pour chaque fiche de
   DOCUMENT reliée, un verdict dans journal/ingestion/NOM.verdicts.json :
   [{"fiche": "nom", "verdict": "meme|forte", "relation": "…", "passage": "…, p. …"}]
   « meme » : la même idée ; « forte » : un passage du document dit quelque chose de ce que l'autre document
   affirme (il l'appuie, la nuance, la contredit, l'instancie, la prolonge, la précède), même sans le nommer.
   Une parenté de thème ou de vocabulaire n'est pas une relation : pas de verdict, pas de lien. La « relation »
   est recopiée telle quelle dans les deux fiches : elle nomme les deux auteurs (« Ajari expose et prolonge la
   théorie des rétentions tertiaires de Stiegler »), jamais « l'autre texte », « ce document » ou « celui-ci ».
9. Chercher. Par le sens : ingerer.py chercher NOM "…" "…" (trois idées au moins, dont une position opposée dite
   avec ses propres mots). Par les mots, avec l'outil Grep sur Babel/wiki : l'auteur, les personnes et les
   références citées.

D. Écrire
11. La fiche du document (en-tête complet, corps de « Fiches : une par document ») : argument fidèle ; passages
    exacts, vérifiés dans le texte, avec la page ; portée ; sous ## Links, seulement les documents de verdict
    « meme » ou « forte », sous la forme « - [Auteur année — titre](nom.md) : relation. “passage”, p. n ». Rien d'autre
    sous ## Links. Les travaux cités vont sous ## Main references.
12. Concepts et thèses : la ou les thèses générales du document (une, rarement deux ou trois ; pour un livre,
    par chapitre), chacune UNE proposition que l'on peut nier ; un concept seulement s'il répond à « Concept et
    thèse » et n'existe pas sous un autre nom. Avant de créer une thèse, l'épreuve : peut-on en nier une partie et
    garder l'autre ? Si oui, elle en contient deux : garder la principale. Ce qui existe déjà est rattaché, pas
    recréé ; une nuance ou une contradiction avec une fiche existante s'y écrit aussi, sans rien effacer. Les
    rattachements du document aux concepts et thèses sont posés par ingerer.py relier, dans les deux sens ; les
    idées examinées et non retenues vont dans journal/ingestion/NOM.propositions.json, avec leur raison.
14. Liens retour : relier les pose pour les concepts et les thèses ; « ingerer.py finir » les écrit dans la fiche
    de chaque document relié (jamais à la main), et la file les met à jour après chaque correction.
15. Un concept ou une thèse créé est cherché à son tour (ingerer.py chercher), pour vérifier qu'il n'existait pas
    ailleurs ; s'il existait, fusionner.
16. L'entrée de log.md (fiches créées, rattachées, liées, examinées, écartées) est écrite par « ingerer.py finir ».

E. Terminer
17. Avant tout, relire la fiche contre le document : chaque affirmation, chaque citation et sa page, auteur,
    titre et date. Puis « ingerer.py finir NOM », qui lance indexer.py et controler.py, vérifie les traces
    (texte lu en entier avant les notes, carte lue après, recherches faites, fiches jugées ouvertes, chaque
    verdict fort écrit en lien, aucun lien faible, liens retour, contrôle sans faute) et clôt. Si un point est
    NON, faire le travail manquant. Un point « à vérifier » (citation non retrouvée, titre de concept, nombre de
    thèses créées) ne bloque pas : il est écrit dans log.md. Une citation non retrouvée n'est jamais modifiée
    pour passer : on la vérifie sur le document. Ne jamais modifier journal/ingestion/*.json ni les traces, ni le
    programme, ni le branchement, pour obtenir un oui.
18. Après la clôture, la file lance la relecture indépendante (relire.py : Opus, sans outils, rapport dans
    journal/relecture/NOM.md) puis, s'il y a des fautes, la correction (Babel/corriger.md) ; jamais pendant une
    ingestion ouverte. Le compte rendu de la file dit à la personne ce que chaque document apporte et ce qu'elle
    doit trancher (origine d'une idée, concept créé, document fautif). Si Babel/travaux existe, signaler un texte
    en cours que le document touche, sans le modifier.

F. Cas particuliers
- Document remplacé par une nouvelle version : mettre à jour la fiche (Babel/reecrire.md), relancer la relecture.
- Document retiré de sources/ : controler.py le signale ; demander à la personne s'il faut garder la fiche, avec
  la mention « original retiré », ou la supprimer.
- Traduction de la personne : fiche source de type translation, reliée à la fiche de l'original.
- Ouvrage trop long pour une séance : ingerer.py suspendre, puis la file le reprend (debut).

## « babel: … »
Répondre depuis Babel : catalogue et liens, puis recherche dans les fiches, puis
dans les textes ; le web seulement si Babel ne suffit pas. Citer les fiches.

## Séances
« babel: bonjour » : relire ce fichier, le dernier compte rendu de Babel/journal/ et de
Babel/journal/file/, a_trouver.md, dire si la file tourne (file.py etat), et signaler les documents sans fiche.
« babel: ciao » : écrire un compte rendu dans Babel/journal/, indexer, contrôler,
dire ce qui reste en suspens.

## Projets en cours
**Essai sur l'attention.** Intention : écrire un essai, en anglais, sur l'attention.
État : Babel vient d'être installé, le fonds n'est pas encore déposé.
~~~~

## 6.3 The agents' instructions

Each agent of the queue is a fresh Claude session, launched by `outils/file.py`, which is told in one sentence the name of the entry and which instructions to follow.

### `Babel/seul.md`: read a document and connect it with the wiki

~~~~markdown
# Un document seul

Tu ingères UN document, seul, et tu fais aussi son croisement avec les concepts et les thèses du wiki.
Tout ce que tu écris dans le wiki est en anglais (sauf les citations, recopiées dans la langue du texte).
La file (outils/file.py) a déjà ouvert l'ingestion et extrait le texte : le message te donne le nom de la
fiche (NOM) et le chemin du texte. Après toi, la file fait relire et corriger la fiche.
Les règles de Babel/CLAUDE.md valent (concept et thèse, thèses des documents, fidélité, en-têtes, noms,
pages, formes des liens) ; tu ne lances ni indexer.py ni controler.py (« ingerer.py finir » s'en charge).

La fiche parle du document, jamais de sa fabrication : aucune phrase sur le programme, l'agent, les
outils ou ce qui « est rattaché » (« les thèses retenues sont rattachées par le programme » est interdit).
Un concept ou une thèse qui a déjà sa fiche garde son nom : reprendre le titre de la carte, ne pas le
retraduire ni en créer un autre.

Visée : 3 minutes, 7 tours. Chaque tour groupe tous ses appels d'outils dans une même réponse, en
parallèle. Pas de tour de vérification ou de relecture d'un fichier qu'on vient d'écrire. Ne rien demander.

Tour 1. Lire ensemble : Babel/CLAUDE.md, ce fichier, et le texte EN ENTIER (Read ; s'il dépasse 2000
lignes, plusieurs Read en parallèle avec offset et limit, jusqu'à la dernière ligne).

Tour 2. Écrire les notes, Babel/journal/ingestion/NOM.notes.md (25 lignes au plus) : thèse principale ;
thèses (une à trois) ; concepts nommés par l'auteur (nom attesté, définition en une phrase) ; personnes et
œuvres qui comptent ; références principales ; quatre à six passages exacts avec la page.
Vérifier dès maintenant auteur, titre, date sur le texte lui-même : un fichier qui n'est pas le document
annoncé → « ingerer.py abandon NOM raison », une ligne dans Babel/ecartes.md, et s'arrêter.
Vérifier aussi que le fichier ne contient que ce document. S'il contient d'autres textes (numéro de revue,
dossier, actes, début ou fin d'un autre article), le noter avec les pages de chacun : la fiche le dit sous
## Source, et l'argument, les thèses et les citations ne se prennent que dans les pages du document.

Tour 3. Ensemble :
- Read de Babel/wiki/carte.md, en entier ;
- Babel/.venv/bin/python Babel/outils/ingerer.py chercher NOM "idée 1" "idée 2" "idée 3" (trois à cinq
  idées du document, dont une position opposée dite avec ses propres mots) ;
- Grep, path Babel/wiki, d'un motif qui réunit l'auteur et les auteurs cités (« Ryle|Quine|Putnam »).
Ne jamais chercher ni lire ailleurs que dans Babel/wiki et le texte du document.

Tour 4. Read, ensemble, des fiches à ouvrir : cinq au plus. Les fiches de concept ou de thèse auxquelles
le document se rattache ou qu'il nuance ou contredit, et les fiches de documents qui semblent porter une
relation forte (même idée, appui, nuance, contradiction, prolongement, précédent). Si la carte est vide ou
que rien ne touche le document, ce tour est sauté.

Tour 5. Tout écrire dans une seule réponse (Write, et Edit seulement sur une fiche lue au tour 4).
Avant d'écrire, deux règles de CLAUDE.md qui comptent le plus : la fidélité (rien de ce que l'auteur
juge trompeur, écarte ou rapporte d'autrui n'est donné comme sa position) et la clarté (un lecteur qui n'a
pas lu le texte comprend chaque titre, résumé et thèse du premier coup, sans formule abstraite).
1. La fiche du document, Babel/wiki/sources/NOM.md, une seule fois, complète (CLAUDE.md, « Corps »).
   Citations recopiées mot pour mot du texte lu au tour 1, avec la page. Sous ## Theses et sous
   ## Concepts, rien pour les thèses et concepts retenus : le programme y écrit les rattachements (point 4),
   chaque thèse sous ## Theses, chaque concept sous ## Concepts. Sous ## Theses, n'écrire que les thèses
   écartées, avec leur raison ; s'il n'y en a pas, rien (ni « aucune thèse écartée », ni rien sur le programme).
   Si le document n'a aucune thèse, le dire avec la raison. Sous ## Concepts, s'il n'y en a aucun, la raison.
   Sous ## Links, les documents de verdict « meme » ou « forte », sous la forme de CLAUDE.md, passage entre
   guillemets “ ” (controler.py compte une faute sinon). Pas de
   section d'entités ni de fiche d'entité ; à la place, ## Main references, en dernière section (CLAUDE.md, « Corps »).
2. Babel/journal/ingestion/NOM.verdicts.json : [{"fiche", "verdict": "meme|forte", "relation", "passage"}]
   pour chaque fiche de DOCUMENT reliée ([] s'il n'y en a aucune). La relation nomme les deux auteurs.
3. Les fiches de concept et de thèse nouvelles, dans Babel/wiki/concepts/ (en-tête : id, kind, origin,
   title, resume, themes, date_added ; ## Definition, ## Development, ## Sources (vide, n'y rien
   écrire : le programme l'écrit), ## Relations, ## Relation to my work si origin: external) :
   - la ou les thèses générales du document (une, rarement deux ou trois ; pour un livre, par chapitre),
     chacune UNE proposition que l'on peut nier, titre de 25 mots visés, 35 au plus ; une thèse qui existe déjà est rattachée, pas recréée ;
     le resume d'une thèse d'autrui dit qui la soutient : « Dennett argues that… », jamais « I
     argue » (« I » est la personne, propriétaire de Babel) ;
   - chaque renvoi de page y nomme son document (CLAUDE.md : « ([Dennett 1971](../sources/NOM.md), p. n) »
     la première fois, puis « (Dennett 1971, p. n) ») ;
   - un concept seulement s'il répond à « Concept et thèse » de CLAUDE.md (nom forgé ou attesté chez
     l'auteur, sens nouveau) et qu'il n'existe pas sous un autre nom ;
   - une nuance ou une contradiction avec une fiche existante s'écrit aussi dans cette fiche (Edit), sans
     rien effacer ; les liens entre concepts, dans ## Relations des deux fiches (controler.py compte une faute
     sinon), la relation dans la phrase ; un document n'y figure qu'en renvoi de page.
4. Babel/journal/ingestion/NOM.liens.json, les rattachements du document à chaque concept ou thèse, ancien
   ou nouveau : [{"fiche": "NOM", "concept": "nom-de-la-fiche", "relation": "…", "pourquoi": "passage, p. n"}]
   La relation dit en une phrase ce que le document affirme du concept ou de la thèse, son contenu et pas
   seulement le geste : « Dennett calls an intentional system any system whose behaviour can be
   predicted by ascribing beliefs and desires to it, whatever it is made of » (et non « this text
   introduces the concept ») ; « Dennett takes up Ryle's concept and extends it to machines » ;
   « Dennett qualifies the thesis: prediction fails as soon as the system is badly designed ».
   Le passage est celui qui dit ce contenu, pas celui qui se borne à nommer le concept ; recopié mot pour
   mot, sans guillemets (le programme les met), suivi de la page.
5. Babel/journal/ingestion/NOM.propositions.json : les idées examinées et non retenues,
   [{"nom", "ecartee": true, "raison"}] ([] s'il n'y en a pas).

Tour 6. Ensemble :
- Babel/.venv/bin/python Babel/outils/ingerer.py relier Babel/journal/ingestion/NOM.liens.json
- si un concept ou une thèse a été créé : Babel/.venv/bin/python Babel/outils/ingerer.py chercher NOM
  "nom du concept nouveau" … (vérifie qu'il n'existait pas ailleurs ; s'il existait, fusionner au tour 7).

Tour 7. Babel/.venv/bin/python Babel/outils/ingerer.py finir NOM. S'il dit NON, faire ce qui manque,
puis finir de nouveau. Ne jamais modifier journal/ingestion/NOM.json, les traces ni le programme.

Réponse finale : une ligne (close, ou ce qui manque).
~~~~

### `Babel/corriger.md`: correct after the review

~~~~markdown
# Corriger les fautes de fidélité d'un document

Une relecture indépendante a comparé les fiches d'un document à son texte. Son rapport est dans
Babel/journal/relecture/NOM.md : une section « Fautes », une section « Doutes ». Tu corriges les fautes,
seul, sans rien demander. Les fiches sont en anglais : toute correction aussi (sauf les citations), et l'entrée
de log.md. Un titre de thèse corrigé reste une seule proposition (25 mots visés, 35 au plus) : les précisions
vont dans Development. Ne pas créer de fiche de concept ou de thèse : si une correction en demande une, le
dire dans l'entrée de log.md et dans la réponse finale.

1. Lire le rapport avec Read. Ne traiter que la section « Fautes ». Les doutes ne se corrigent pas, sauf
   un doute qui signale une citation inexacte ou une page fausse, vérifiable dans le texte.
2. Le texte du document : champ « texte » de Babel/journal/ingestion/NOM.json. Pour chaque faute, retrouver
   le passage dans le texte avec Grep sur quelques mots exacts, puis Read d'une quarantaine de lignes
   autour (offset, limit). Ne pas lire le texte entier.
3. Si le texte donne raison au rapport : corriger avec Edit la fiche nommée (Babel/wiki/sources/NOM.md, ou
   la fiche de concept ou de thèse dans Babel/wiki/concepts/), là où la faute se trouve et partout où elle
   a été reprise dans ces fiches (argument, résumé, définition, liens). Une ligne sous ## Concepts ou ## Theses de
   la fiche du document a son double sous ## Sources de la fiche de concept ou de thèse (même relation, même
   passage) : corriger les deux. Changer le moins de mots possible ;
   garder ce qui est juste ; mettre à jour le « resume » d'une fiche de concept ou de thèse si son sens
   change. Si la faute est une thèse qui réunit deux propositions : garder la proposition générale du
   document, dire l'autre dans Development.
   Si le texte donne tort au rapport : ne rien changer.
   Une faute de clarté (formule obscure, mot technique non expliqué) : réécrire la phrase pour un lecteur
   qui n'a pas lu le texte, en s'aidant de la reformulation du rapport, après l'avoir vérifiée sur le texte.
4. Ajouter à Babel/wiki/log.md une entrée : « correction de fidélité, NOM » et, pour chaque faute,
   corrigée ou écartée, une ligne qui dit pourquoi.
5. Babel/.venv/bin/python Babel/outils/controler.py, et corriger ce qu'il signale dans les fiches touchées.
6. Une seule ligne finale : fautes corrigées, fautes écartées.

Ne jamais modifier journal/ingestion/*.json, les traces, ni le programme.
~~~~

### `Babel/reecrire.md`: rewrite the entries for a document

Only on request (`babel: rewrite the entries for …`), for example after a new version of the document or a new rule.

~~~~markdown
# Réécrire les fiches d'un document

Tu réécris les fiches d'un document déjà ingéré : la fiche du document et les fiches de concept et de thèse
vers lesquelles elle pointe (sous ## Theses et ## Concepts). But : que chacune soit fidèle au texte et claire
pour un lecteur qui n'a pas lu le texte. Seul, sans rien demander. Visée : 6 minutes.

1. Lire ensemble, en parallèle : Babel/CLAUDE.md, ce fichier, le texte du document EN ENTIER (chemin : champ
   « texts » de la fiche ; plusieurs Read avec offset et limit s'il est long), la fiche du document et chacune
   des fiches de concept et de thèse qu'elle relie.
2. Réécrire, chaque fiche en une fois (Write), dans une seule réponse :
   - Fidélité : chaque affirmation se trouve dans le texte ; rien de ce que l'auteur juge trompeur, écarte ou
     rapporte d'autrui n'est donné comme sa position ; les modalisations de l'auteur sont gardées ; chaque
     citation est recopiée mot pour mot, avec la bonne page.
   - Clarté : phrases complètes, mots simples ; pas de formule abstraite qui condense sans expliquer, pas de
     balancement de deux abstractions (« A laisse X sans l'expliquer ; B dit comment le rembourser ») ; dire
     de quoi il s'agit, avec l'exemple de l'auteur s'il en donne un ; un mot technique est expliqué à sa
     première apparition. Un lecteur intelligent qui n'a pas lu le texte comprend chaque phrase du premier
     coup.
   - Ne pas changer : l'en-tête (sauf resume, à garder fidèle et clair), le nom des fichiers, les liens
     (leurs cibles restent les mêmes ; la phrase qui dit la relation peut être éclaircie : sous ## Concepts et
     ## Theses, elle dit ce que le texte affirme du concept ou de la thèse, avec le passage qui le dit, et non
     seulement « ce texte introduit le concept »), l'ordre des
     sections, le titre d'un document. Un titre de thèse ou de concept obscur peut être éclairci.
   - Tout en anglais, sauf les citations ; dans une fiche de concept ou de thèse, chaque renvoi de page nomme son
     document (CLAUDE.md) ; ne rien ajouter qui ne soit pas dans le texte ; ne rien écrire sur la fabrication de la fiche.
3. Babel/.venv/bin/python Babel/outils/controler.py ; corriger ce qu'il signale.
4. Réponse finale : pour chaque fiche, en une ligne, ce qui a changé (fautes de fidélité corrigées, passages
   éclaircis).
~~~~

## 6.4 The queue

`outils/file.py` is the only way in for a document. The Claude of the conversation does no more than launch it and report:

1. `file.py ajouter …` puts the documents in `journal/file/file.json` and, if the queue is not running, launches `file.py tourner` in the background, detached from the conversation; the command hands control back at once. `--consigne "…"` attaches an instruction specific to these documents (short quotations, a chapter to favour, an edited volume).
2. `file.py suivre`, launched by Claude with the Bash tool in the background, writes one line per closed document and ends with the queue: Claude is then notified and gives the report.
3. For each document, in order: preparation without an agent (text, name, `ingerer.py debut … --file`), a `claude-sonnet-5-5` agent (or Opus, if the person has chosen it with `file.py lecteur opus`) that follows `seul.md` through to `ingerer.py finir`, then, once the document is closed, `relire.py` (Opus, without tools) and, if there are errors, a `claude-sonnet-5-5` agent that follows `corriger.md`. The next document starts only after that.
4. The agents are launched with `claude -p`, without a saved session, with the project's settings, in `acceptEdits` mode, and with `Read`, `Write`, `Edit`, `Grep`, `Glob` and the programs in `Babel/outils/` as their only tools. Never `--dangerously-skip-permissions`.
5. Only one ingestion is open at a time (`ingerer.py debut` refuses a second). Review and correction begin only once the document is closed; the check recognises their agents (variable `BABEL_ROLE`) and never blocks them. An ingestion opened by the queue belongs only to its agent: the person's conversation is neither traced nor blocked by it.
6. The person is asked nothing: a file without text, or one that is not the document it was said to be, goes into `ecartes.md` with the reason; an ingestion that the agent could not close is suspended, with a note of what is missing. The queue continues.
7. Records: `journal/file/avis.md` (one line per document), `journal/file/compte_rendu-….md` (at the end), `journal/file/agents/` (each agent's reply and cost), `journal/relecture/NOM.md` (the review report).

## 6.5 The wiki: nature, origin, form

### `kind`: the nature of an entry

| `kind` | One entry for… | Folder |
|---|---|---|
| `reference` | a document in `sources/autres`: a published work by someone else | `sources/` |
| `source` | a document in `sources/moi`: everything that is the person's, whether as its author or its holder (writings, letters, interviews, archives) | `sources/` |
| `concept` | an idea, attached to a reusable name | `concepts/` |
| `thesis` | a claim that could be disputed | `concepts/` |
| `entity` | a person, a collective, a work, a place, an event (reserved: no entity entries for now) | `entities/` |

Concept versus thesis: "the ecology of attention" is a concept; "our attention depends more on the place we are in than on our will" is a thesis.

### `origin`: where it comes from

The question asked depends on the nature of the entry.

| Entry | Question | Values |
|---|---|---|
| `reference` | How was the entry made? | `imported` (document in hand), `analysis` (from the web alone), `secondary` (from another author who cites it) |
| `source` | Who made the material? | `self`, `shared` (by several people, including the person), `external` |
| `concept`, `thesis` | Who had the idea? | `self`, `external`, `collaborative` (born of the dialogue) |

This distinction is what prevents you, two years later, from claiming someone else's idea as your own, or the reverse.

### `type`: the form

The lists are **closed**. Otherwise, `article`, `journal_article` and `paper` soon coexist for the same thing. To add a value, first add it in `outils/controler.py`.

- `reference`: `article`, `book`, `chapter`, `dissertation`, `catalogue`, `interview`, `web_page`, `artwork`, `image_set`, `film`, `audio`, `other`
- `source`: `publication`, `translation`, `research_notes`, `teaching`, `artwork`, `artistic_project`, `archive`, `image_set`, `transcript`, `correspondence`, `other`

## 6.6 The entries

The header and the body are set by the template for `Babel/CLAUDE.md` (6.2, section `## Fiches : une par document`). In short, the section titles, always in English:

```markdown
# Document (reference, source)
## Source            links to the original and to the extracted text (written by the program)
## Argument          what the document says, faithfully
## Passages          exact quotations, with the page
## Scope             range, limits, what the document does not say
## Theses            each thesis: link to its entry, what the text says of it, the passage
## Concepts          each concept: what the text says of it, the passage
## Links             the linked documents, in both directions, with the relation and the passage
## Main references   the works cited, by author then year, with the page

# Concept or thesis
## Definition        the definition, or the statement of the thesis
## Development       the structure of the idea, its supports, its conditions
## Sources           the documents that carry it (lines written by the program)
## Relations         the other ideas: extends, qualifies, contradicts…
## Relation to my work   (essential if origin: external)
```

A thesis title is a single proposition: aim for 25 words, 35 at most (`controler.py` counts an error beyond that). The `## Sources` section of a concept or thesis entry is written by the program (`ingerer.py relier`) and never stays empty; a relation between two ideas is written in `## Relations` in both entries. `controler.py` counts an error in either case. In a concept or thesis entry, every page reference names its document. A translation by the person is a `source` of type `translation`, linked to the `reference` for the original.

## 6.7 Finding and adding a new reference

1. **First check** that Babel does not already have it.
2. **Look for freely accessible versions**: the author's website, open archives (HAL, arXiv), digital libraries (Gallica, Internet Archive, Wikisource), open-access journals, the Unpaywall service for articles (it requires an email address: ask the person for it first).
3. **Respect barriers**: do not get around a paywall, a protection or an anti-robot test. Go through a library, a purchase, the author.
4. **Ask for the person's agreement before downloading**: say what, from where, and why.
5. **Check what you have obtained**: the right text, complete, the right edition. A mislabelled file distorts everything that follows.
6. **Ingest**: place the file in `sources/autres`, then run `file.py ajouter`.
7. **If nothing is accessible**, note the item in `Babel/a_trouver.md`: the full reference, what is expected of it, where you have looked. Remind the person of the list from time to time.

An entry made from a summary or a commentary says so (`analysis` or `secondary`). What has not been read is not passed off as read.

**Maintenance.** `controler.py` checks the headers, the values, broken links and links without a return (including an empty `## Sources` and a `## Relations` without reciprocity), files that cannot be found, isolated entries and the length of thesis titles, lists the documents without an entry, and rebuilds the catalogue, the map and the table of citations. It never overwrites an `index.md` that it did not make. It does not judge substance: that is the role of the review.

## 6.8 The semantic index

Two collections: **`wiki`** (the entries, section by section) and **`textes`** (the extracted documents and the notes). `indexer.py` compares what is on disk with what is indexed, recalculates only what has changed and removes what has disappeared; `ingerer.py finir` runs it after each document. `indexer.py --tout-refaire` rebuilds everything, after a change of setting.

| Setting | Value | Reason |
|---|---|---|
| Model | `paraphrase-multilingual-MiniLM-L12-v2` | multilingual, light, free of charge |
| Length read | 256 tokens (fragments of words) | beyond that, the text is ignored **without any message** |
| Extract | 220 tokens, with an overlap of 40 | about a paragraph |
| At the head of each extract | the title of the document | a passage taken from the middle of a book can still be placed |
| Search (`ef_search`) | 1000 | the default value misses results in a large collection |
| Reading the database | in batches of 5,000 | beyond about 100,000 extracts, reading it all at once fails |

After any change: `eprouver.py`, which checks that passages taken from the middle of the documents are found.

Search by meaning does not replace word search: for a name or an exact phrase, search the text files as well.

## 6.9 The programs

Tested on a trial setup (Python 3.12, chromadb 1.5, sentence-transformers 5.6, Claude Code 2.1). Nine programs, to be copied verbatim into `Babel/outils/`.

### `outils/commun.py`: shared settings

~~~~python
"""Réglages et fonctions partagés par les outils de Babel."""
import re
from pathlib import Path
import yaml

BABEL = Path(__file__).resolve().parent.parent
WIKI = BABEL / "wiki"
INDEX = BABEL / "index_semantique"
MODELE = "paraphrase-multilingual-MiniLM-L12-v2"   # multilingue, léger, tourne sur un ordinateur portable
def verrou(exclusif):
    """Verrou de l'index sémantique, tenu jusqu'à la fin du programme (exclusif pour écrire)."""
    import fcntl
    (BABEL / "index_semantique").mkdir(exist_ok=True)
    f = open(BABEL / "index_semantique" / ".verrou", "a")
    fcntl.flock(f, fcntl.LOCK_EX if exclusif else fcntl.LOCK_SH)
    return f


# ---- formats : ce que Babel lit, et quoi faire du reste ----
PANDOC = {".docx", ".odt", ".epub", ".html", ".htm", ".rtf"}
IMAGES = {".jpg", ".jpeg", ".png", ".tif", ".tiff", ".heic", ".webp"}
SONS = {".mp3", ".wav", ".aif", ".aiff", ".m4a", ".flac", ".ogg", ".mp4", ".mov", ".m4v", ".avi", ".mkv", ".webm"}
PAQUETS = {".pages", ".key", ".numbers", ".rtfd"}      # parfois un dossier que le Mac montre comme un fichier
CONSEILS = {
    (".pages",): "l'ouvrir dans Pages, puis Fichier > Exporter vers > PDF",
    (".key",): "l'ouvrir dans Keynote, puis Fichier > Exporter vers > PDF",
    (".numbers",): "l'ouvrir dans Numbers, puis Fichier > Exporter vers > PDF",
    (".doc", ".dot", ".wps", ".rtfd"): "l'ouvrir dans Word ou Pages et l'enregistrer en PDF (ou en .docx, que Babel lit)",
    (".ppt", ".pptx", ".pps", ".ppsx", ".odp"): "l'ouvrir dans PowerPoint ou Keynote et l'exporter en PDF (pour garder "
                                                "les notes de l'orateur, imprimer en PDF les pages de commentaires)",
    (".xls", ".xlsx", ".ods", ".csv"): "l'ouvrir dans Excel ou Numbers et l'enregistrer en PDF",
    (".mobi", ".azw", ".azw3", ".djvu"): "le convertir en EPUB ou en PDF avec un logiciel comme calibre, s'il n'est pas protégé",
}


def documents(dossier=None):
    """Les documents de sources/ (ou d'un de ses dossiers) : ni fichiers cachés, ni descriptions qui accompagnent
    un document (nom.ext.md), ni originaux dont la version convertie en PDF est à côté."""
    for p in sorted((dossier or BABEL / "sources").iterdir()):
        if p.name.startswith((".", "~$")):
            continue
        if p.is_dir() and p.suffix.lower() not in PAQUETS:
            yield from documents(p)
        elif not (p.suffix.lower() == ".md" and p.with_suffix("").exists()) and not converti(p):
            yield p


def converti(p):
    """La version lisible d'un document est-elle à côté ? « x.pptx » : « x.pdf » ; un scan « x.pdf » : « x.ocr.pdf »."""
    ext = p.suffix.lower()
    if ext == ".pdf":
        return p.with_name(p.stem + ".ocr.pdf").is_file()
    if ext in PANDOC | IMAGES | SONS | {".txt", ".md"}:
        return False
    return any(x.is_file() for x in (p.with_suffix(".pdf"), p.with_name(p.name + ".pdf"),
                                     p.with_suffix(".docx"), p.with_suffix(".epub")))


def obstacle(p):
    """Ce qui empêche Babel de lire ce document, et le geste qui le lève ; None s'il n'y en a pas (après extraire.py)."""
    ext = p.suffix.lower()
    if p.with_name(p.name + ".md").is_file() or ext in (".txt", ".md"):
        return None
    if p.is_file() and p.stat().st_size == 0:
        return "fichier vide : remettre le bon fichier"
    if ext in IMAGES:
        return "image sans description : Claude la décrit, la personne corrige"
    if ext in SONS:
        return "son ou film : il faut d'abord une transcription"
    if ext == ".pdf" or ext in PANDOC:
        t = (BABEL / "textes" / p.relative_to(BABEL / "sources")).with_name(p.name + ".txt")
        if not t.is_file():
            return "le fichier ne s'ouvre pas (abîmé, ou protégé par un mot de passe) : l'ouvrir et l'enregistrer de nouveau en PDF"
        if ext == ".pdf" and len(t.read_text(encoding="utf-8", errors="replace").split()) < 50:
            return "PDF sans texte, sans doute un scan : il faut une reconnaissance de texte (OCR)"
        return None
    geste = next((c for exts, c in CONSEILS.items() if ext in exts),
                 "l'ouvrir dans son logiciel d'origine, puis Fichier > Imprimer > Enregistrer au format PDF")
    return f"format {ext or 'inconnu'} non lu, à convertir en PDF : {geste}"


DOSSIERS_WIKI = {"reference": "sources", "source": "sources", "concept": "concepts",
                 "thesis": "concepts", "entity": "entities"}


def lire_fiche(chemin):
    texte = chemin.read_text(encoding="utf-8", errors="replace")
    if texte.startswith("---"):
        fin = texte.find("\n---", 3)
        if fin != -1:
            try:
                return yaml.safe_load(texte[3:fin]) or {}, texte[fin + 4:]
            except yaml.YAMLError as e:
                return {"_erreur": str(e).split("\n")[0]}, texte
    return {"_erreur": "en-tête absent"}, texte


def fiches():
    for dossier in ("sources", "concepts", "entities"):
        for p in sorted((WIKI / dossier).glob("*.md")):
            meta, corps = lire_fiche(p)
            yield p, meta, corps


def nom_de_champ(nom):
    return "projet_" + re.sub(r"\W+", "_", str(nom).lower()).strip("_")


def tout_lire(collection, champs):
    """collection.get() par tranches : d'un seul coup, la base échoue sur une grande collection."""
    tout, debut = {"ids": [], **{k: [] for k in champs}}, 0
    while True:
        page = collection.get(limit=5000, offset=debut, include=champs)
        if not page["ids"]:
            return tout
        tout["ids"] += page["ids"]
        for k in champs:
            tout[k] += list(page[k])
        debut += len(page["ids"])
~~~~

### `outils/extraire.py`: makes the text versions

~~~~python
#!/usr/bin/env python3
"""Fabrique dans textes/ la version texte de chaque document de sources/ (PDF, Word, EPUB, ODT, HTML),
puis signale chaque document que Babel ne sait pas lire, avec le geste à faire. Ne touche jamais aux originaux."""
import subprocess
from commun import BABEL, IMAGES, PANDOC, documents, fiches, obstacle

SOURCES, TEXTES = BABEL / "sources", BABEL / "textes"
DEBUTS = {".jpg": (b"\xff\xd8",), ".jpeg": (b"\xff\xd8",), ".png": (b"\x89PNG",),
          ".tif": (b"II", b"MM"), ".tiff": (b"II", b"MM"), ".webp": (b"RIFF",)}
faits, courts, illisibles = 0, [], []
for f in documents():
    ext = f.suffix.lower()
    cible = (TEXTES / f.relative_to(SOURCES)).with_name(f.name + ".txt")
    if f.is_file() and f.stat().st_size == 0:
        continue
    if ext in IMAGES:
        with f.open("rb") as flux:
            debut = flux.read(8)
        if not debut or (ext in DEBUTS and not debut.startswith(DEBUTS[ext])):
            illisibles.append(f.relative_to(BABEL))
        continue
    if ext != ".pdf" and ext not in PANDOC:
        continue
    if cible.exists() and cible.stat().st_mtime >= f.stat().st_mtime:
        continue
    cible.parent.mkdir(parents=True, exist_ok=True)
    commande = (["pdftotext", str(f), str(cible)] if ext == ".pdf"
                else ["pandoc", str(f), "-t", "plain", "--wrap=none", "-o", str(cible)])
    if subprocess.run(commande, capture_output=True).returncode == 0:
        faits += 1
        if ext == ".pdf":       # repère visible au début de chaque page (le saut de page \f ne se voit pas à la lecture)
            pages = cible.read_text(errors="replace").split("\f")
            if pages and not pages[-1].strip():
                pages = pages[:-1]
            cible.write_text("".join(f"[page PDF {i}]\n{x}" + ("" if x.endswith("\n") else "\n")
                                     for i, x in enumerate(pages, 1)), encoding="utf-8")
        elif len(cible.read_text(errors="replace").split()) < 50:
            courts.append(f.relative_to(BABEL))
print(f"{faits} texte(s) extrait(s)")
empreintes = {}
for f in sorted(list(SOURCES.rglob("*")) + list(TEXTES.rglob("*.txt"))):
    if f.is_file() and f.suffix.lower() in {".txt", ".md"}:
        cle = "".join(c for c in f.read_text(errors="replace").lower() if c.isalnum())
        if cle:
            empreintes.setdefault(cle, []).append(str(f.relative_to(BABEL)))
reunis = [set((fm.get("files") or []) + (fm.get("texts") or [])) for _, fm, _ in fiches()]
for noms in empreintes.values():
    if len(noms) > 1 and not any(set(noms) <= r for r in reunis):
        print("Même texte sous plusieurs noms :", " = ".join(noms))
for titre, liste in (("Textes de moins de 50 mots", courts), ("Images abîmées", illisibles)):
    if liste:
        print(f"{titre} :"); [print("  ", x) for x in liste]
bloques = [(f.relative_to(BABEL), o) for f in documents() if (o := obstacle(f))]
if bloques:
    print(f"À SIGNALER À LA PERSONNE — {len(bloques)} document(s) que Babel ne peut pas lire en l'état :")
    for f, o in bloques:
        print(f"   {f} — {o}")
~~~~

### `outils/indexer.py`: builds the index

~~~~python
#!/usr/bin/env python3
"""Construit ou met à jour l'index sémantique : collection `wiki` (les fiches) et `textes` (les documents).
Usage : python3 outils/indexer.py [--tout-refaire]
Les extraits sont découpés en TOKENS, jamais en mots : au-delà de sa limite, le modèle ignore le texte
sans rien signaler. Seul ce qui a changé est recalculé ; ce qui a disparu est retiré."""
import sys
import chromadb
from sentence_transformers import SentenceTransformer
from commun import BABEL, INDEX, MODELE, fiches, nom_de_champ, tout_lire, verrou
_VERROU = verrou(True)

LU = 256            # tokens lus par le modèle pour chaque extrait
TAILLE = 220        # tokens de texte par extrait (le reste va au titre rappelé en tête)
RECOUVREMENT = 40
LOT = 256

modele = SentenceTransformer(MODELE)
modele.max_seq_length = LU


def decouper(texte):
    texte = texte.strip()
    if len(texte.strip()) < 15:
        return []
    pos = modele.tokenizer(texte, add_special_tokens=False, return_offsets_mapping=True,
                           verbose=False)["offset_mapping"]
    morceaux, debut = [], 0
    while True:
        fin = min(debut + TAILLE, len(pos))
        if fin < len(pos):                      # ne pas couper un mot
            fin = next((k for k in range(fin, fin - 25, -1) if texte[pos[k][0] - 1].isspace()), fin)
        morceaux.append(texte[pos[debut][0]:pos[fin - 1][1]].strip())
        if fin >= len(pos):
            return morceaux
        debut = fin - RECOUVREMENT
        for k in range(debut, debut - 10, -1):
            if texte[pos[k][0] - 1].isspace():
                debut = k
                break


def extraits(chemin, titre, texte, meta, cle=""):
    court = " ".join(str(titre).split()[:16])
    for i, m in enumerate(decouper(texte)):
        yield f"{chemin}::{cle}{i}", f"[{court}] {m}", {**meta, "source": chemin, "rang": i}


def extraits_wiki():
    for p, fm, corps in fiches():
        chemin = str(p.relative_to(BABEL))
        meta = {"slug": p.stem, "kind": str(fm.get("kind", "")), "origin": str(fm.get("origin") or ""),
                "type": str(fm.get("type") or "")}
        projets = fm.get("projects") or {}
        meta.update({nom_de_champ(n): True for n, note in projets.items() if note})
        titre = fm.get("title", p.stem)
        sections = ("\n" + corps).split("\n## ")
        sections.append("\n".join(f"{n} : {note}" for n, note in projets.items() if note))
        for k, section in enumerate(sections):
            yield from extraits(chemin, titre, section, meta, cle=f"s{k}-")


def extraits_textes():
    # à quelle fiche appartient chaque texte
    fiche_de = {t: p.stem for p, fm, _ in fiches() for t in (fm.get("texts") or [])}
    for racine in ("textes", "sources", "travaux"):
        for f in sorted((BABEL / racine).rglob("*")):
            chemin = str(f.relative_to(BABEL))
            if f.suffix.lower() not in (".txt", ".md") or (racine == "travaux" and "archive" in chemin.lower().split("/")[:-1]):
                continue
            yield from extraits(chemin, f.stem, f.read_text(encoding="utf-8", errors="replace"),
                                {"zone": racine, "fiche": fiche_de.get(chemin, "")})


def synchroniser(client, nom, voulu, refaire):
    if refaire:
        try:
            client.delete_collection(nom)
        except Exception:
            pass
    c = client.get_or_create_collection(nom, metadata={"hnsw:space": "cosine"}, embedding_function=None)
    c.modify(configuration={"hnsw": {"ef_search": 1000}})     # recherche plus large, donc plus sûre
    d = tout_lire(c, ["documents", "metadatas"])
    ancien = {i: (t, m) for i, t, m in zip(d["ids"], d["documents"], d["metadatas"])}
    vus, lot, ecrits = set(), [], 0

    def vider():
        nonlocal ecrits
        if lot:
            ids, docs, metas = map(list, zip(*lot))
            c.upsert(ids=ids, documents=docs, metadatas=metas,
                     embeddings=modele.encode(docs, batch_size=64, show_progress_bar=False).tolist())
            ecrits += len(lot)
            lot.clear()

    for i, texte, meta in voulu:
        vus.add(i)
        if ancien.get(i) != (texte, meta):
            if i in ancien:                     # métadonnées retirées : repartir de zéro pour cet extrait
                c.delete(ids=[i])
            lot.append((i, texte, meta))
            if len(lot) >= LOT:
                vider()
    vider()
    morts = [i for i in ancien if i not in vus]
    for k in range(0, len(morts), 5000):
        c.delete(ids=morts[k:k + 5000])
    print(f"{nom} : {c.count()} extraits ({ecrits} ajoutés ou modifiés, {len(morts)} retirés)")


if __name__ == "__main__":
    INDEX.mkdir(exist_ok=True)
    client = chromadb.PersistentClient(path=str(INDEX))
    refaire = "--tout-refaire" in sys.argv
    synchroniser(client, "wiki", extraits_wiki(), refaire)
    synchroniser(client, "textes", extraits_textes(), refaire)
~~~~

### `outils/chercher.py`: search by meaning

~~~~python
#!/usr/bin/env python3
"""Recherche par le sens.
Usage : python3 outils/chercher.py "question" ["autre question" …] [--sauf nom] [--dans wiki|textes] [-n 8] [--kind concept] [--projet nom]"""
import argparse
import chromadb
from sentence_transformers import SentenceTransformer
from commun import INDEX, MODELE, nom_de_champ, verrou
_VERROU = verrou(False)

a = argparse.ArgumentParser()
a.add_argument("question", nargs="+"); a.add_argument("--dans", choices=["wiki", "textes"], help="par défaut : les deux")
a.add_argument("-n", type=int, default=8); a.add_argument("--kind"); a.add_argument("--projet")
a.add_argument("--sauf", nargs="*", default=[], help="morceaux de noms de fichiers à écarter")
args = a.parse_args()
conditions = [c for c in ({"kind": args.kind} if args.kind else None,
                          {nom_de_champ(args.projet): True} if args.projet else None) if c]
ou = None if not conditions else conditions[0] if len(conditions) == 1 else {"$and": conditions}
client = chromadb.PersistentClient(path=str(INDEX))
modele = SentenceTransformer(MODELE)
for question in args.question:
    vecteur = modele.encode([question], show_progress_bar=False).tolist()
    for nom in [args.dans] if args.dans else ["wiki", "textes"]:
        if nom == "textes" and (args.kind or args.projet) and not args.dans:
            continue                                    # ces filtres ne valent que pour les fiches
        c = client.get_collection(nom, embedding_function=None)
        print(f"\n=== {question} — {'les fiches' if nom == 'wiki' else 'les textes'}")
        r = c.query(query_embeddings=vecteur, n_results=min(args.n * 20, max(c.count(), 1)),
                    where=ou, include=["documents", "metadatas", "distances"])
        vus, passages = set(), set()
        for texte, m, d in zip(r["documents"][0], r["metadatas"][0], r["distances"][0]):
            source = m["source"]
            document = m.get("fiche") or source        # plusieurs fichiers d'une même fiche : un seul résultat
            passage = " ".join(texte.split("] ", 1)[-1].split())
            if document in vus or passage in passages or any(s in source for s in args.sauf):
                continue
            vus.add(document); passages.add(passage)
            print(f"\n— {source}  (proximité {1 - d:.2f})" + (f"  fiche : {m['fiche']}" if m.get("fiche") else ""))
            print(" ".join(texte.split())[:1200])
            if len(vus) == args.n:
                break
~~~~

### `outils/controler.py`: checks the wiki, makes the catalogue and the map

~~~~python
#!/usr/bin/env python3
"""Contrôle la cohérence du wiki et régénère wiki/index.md (le catalogue, jamais écrit à la main).
Usage : python3 outils/controler.py"""
import re
from commun import BABEL, WIKI, DOSSIERS_WIKI, documents as a_lire, fiches, obstacle, verrou
_VERROU = verrou(True)

ORIGINES = {"reference": {"imported", "analysis", "secondary"},
            "source": {"self", "shared", "external"},
            "concept": {"self", "external", "collaborative"},
            "thesis": {"self", "external", "collaborative"}}
TYPES = {
    "reference": {"article", "book", "chapter", "dissertation", "catalogue", "interview", "web_page",
                  "artwork", "image_set", "film", "audio", "other"},
    "source": {"publication", "translation", "research_notes", "teaching", "artwork", "artistic_project",
               "archive", "image_set", "transcript", "correspondence", "other"},
    "entity": {"person", "collective", "work", "place", "event", "institution"},
}
LIEN = re.compile(r"\[[^\]]*\]\(([^)#]+\.md)\)")

toutes = list(fiches())
connus = {p.resolve() for p, _, _ in toutes}
journal = (WIKI / "log.md").read_text(encoding="utf-8") if (WIKI / "log.md").exists() else ""
fautes, cibles, catalogue, a_verifier = [], set(), {}, []
documents_et_idees, liens = set(), set()
for p, fm, corps in toutes:
    s = p.stem
    def faute(t): fautes.append(f"[{s}] {t}")
    if "_erreur" in fm:
        faute(fm["_erreur"]); continue
    kind = fm.get("kind")
    if kind == "thesis":                       # titre de thèse : une proposition, 25 mots visés, faute au-delà de 35
        nmots = len(str(fm.get("title", "")).split())
        if nmots > 35:
            faute(f"thesis title too long ({nmots} words, 35 at most): keep one proposition, move the rest to Development")
        elif nmots > 25 or re.search(r"; |, and (?:it|that|this)\b| and that ", str(fm.get("title", ""))):
            a_verifier.append(f"[{s}] thesis title: {nmots} words" + (" (two claims?)" if nmots <= 25 else ""))
    if kind in ("concept", "thesis"):           # ## Sources : au moins un document, écrit par ingerer.py relier
        m = re.search(r"(?ms)^## Sources[^\n]*\n(.*?)(?=^## |\Z)", corps)
        if not (m and LIEN.search(m[1])):
            faute("no document under ## Sources (ingerer.py relier writes it)")
        for l in (m[1].splitlines() if m else []):
            if "](../sources/" in l and "“" not in l:
                faute("line under ## Sources without the quoted passage (ingerer.py relier writes it): " + l[:80])
    if kind in ("reference", "source"):          # ## Links : chaque document lié avec son passage cité
        m = re.search(r"(?ms)^## Links[^\n]*\n(.*?)(?=^## |\Z)", corps)
        for l in (m[1].splitlines() if m else []):
            if LIEN.search(l) and not re.search(r"“[^”]+”[,.]?\s*(?:pp?\.|§|$)", l.strip()):
                faute("line under ## Links without the quoted passage (“…”, p. n): " + l[:80])
    if kind not in DOSSIERS_WIKI:
        faute(f"unknown kind: {kind!r}"); continue
    if p.parent.name != DOSSIERS_WIKI[kind]:
        faute(f"a {kind} page belongs in wiki/{DOSSIERS_WIKI[kind]}/")
    if fm.get("id") != s:
        faute("id differs from the file name")
    for champ in ("title", "date_added"):
        if not fm.get(champ):
            faute(f"missing field: {champ}")
    if kind in ORIGINES and fm.get("origin") not in ORIGINES[kind]:
        faute(f"invalid origin: {fm.get('origin')!r}")
    if kind in TYPES and fm.get("type") not in TYPES[kind]:
        faute(f"type not in the list: {fm.get('type')!r}")
    for chemin in (fm.get("files") or []) + (fm.get("texts") or []):
        if not (BABEL / chemin).exists():
            faute(f"file not found: {chemin}")
    for cible in LIEN.findall(corps):
        r = (p.parent / cible.replace("%20", " ")).resolve()
        if r.is_relative_to(WIKI.resolve()):
            if r in connus:
                if r != p.resolve():
                    liens.add((p.resolve(), r))
                    if kind != "entity":
                        cibles.add(r)
            else:
                faute(f"broken link: {cible}")
    if s not in journal:
        faute("no entry in wiki/log.md")
    catalogue.setdefault(kind, []).append((str(fm.get("title", s)), p, fm))

lignes = ["# Wiki catalogue", "", "File made by outils/controler.py. Do not edit by hand.", ""]
for kind in DOSSIERS_WIKI:
    if kind in catalogue:
        lignes += [f"## {kind} ({len(catalogue[kind])})", ""]
        for titre, p, fm in sorted(catalogue[kind], key=lambda x: x[0].lower()):
            infos = " · ".join(str(x) for x in (fm.get("type"), fm.get("origin"), ", ".join(fm.get("themes") or [])) if x)
            lignes.append(f"- [{titre}]({p.relative_to(WIKI)}) — {infos}")
        lignes.append("")
catalogue_md = WIKI / "index.md"
if catalogue_md.exists() and "outils/controler.py" not in catalogue_md.read_text(encoding="utf-8", errors="replace"):
    print("WARNING: wiki/index.md was not made by this program. It is not overwritten; move it first.")
else:
    catalogue_md.write_text("\n".join(lignes), encoding="utf-8")
genre = {p.resolve(): fm.get("kind") for p, fm, _ in toutes}
idees, documents = {"concept", "thesis"}, {"reference", "source"}
nom = {p.resolve(): (str(fm.get("title", p.stem)).replace("[", "(").replace("]", ")"), p) for p, fm, _ in toutes}

# la carte des concepts et des thèses, lue en entier à chaque ingestion
carte = ["# Map of concepts and theses", "", "File made by outils/controler.py. Do not edit by hand.", ""]
def court(r, n=120):
    """Carte compacte : résumé coupé à n caractères, au mot près ; la fiche s'ouvre quand l'entrée touche le document."""
    r = str(r or "").strip()
    return r if len(r) <= n else r[:n].rsplit(" ", 1)[0] + "…"


sans_resume = []
for p, fm, _ in sorted(toutes, key=lambda x: x[0].stem):
    if fm.get("kind") not in idees:
        continue
    r = p.resolve()
    voisins = {y for x, y in liens if x == r} | {x for x, y in liens if y == r}
    n = sum(genre.get(v) in documents for v in voisins)
    if not fm.get("resume"):
        sans_resume.append(p.stem)
    carte.append(f"- `{p.stem}` ({fm.get('kind')}, {fm.get('origin')}, {n} linked documents, for or against) — {fm.get('title')} : {court(fm.get('resume', ''))}")
(WIKI / "carte.md").write_text("\n".join(carte) + "\n", encoding="utf-8")

# qui renvoie à qui, entre documents
par = {}
for x, y in liens:
    if genre.get(x) in documents and genre.get(y) in documents:
        par.setdefault(y, set()).add(x)
cit = ["# Citations between documents", "", "File made by outils/controler.py. Do not edit by hand.", ""]
for y in sorted(par, key=lambda k: (-len(par[k]), nom[k][0])):
    cit += [f"## [{nom[y][0]}]({nom[y][1].relative_to(WIKI)}) — {len(par[y])}",
            "Cited by: " + " · ".join(f"[{nom[x][0]}]({nom[x][1].relative_to(WIKI)})" for x in sorted(par[y])), ""]
(WIKI / "citations.md").write_text("\n".join(cit), encoding="utf-8")

seules = [p.stem for p, fm, _ in toutes if p.resolve() not in cibles]
sans_concept = [p.stem for p, fm, corps in toutes
                if fm.get("kind") in documents and not re.search(r"(?ms)^## Concepts[^\n]*\n\s*[^\s#]", corps)
                and not any((x == p.resolve() and genre.get(y) in idees) or (y == p.resolve() and genre.get(x) in idees)
                            for x, y in liens)]
if sans_resume:
    print(f"{len(sans_resume)} concept(s) or thesis(es) without resume:", ", ".join(sans_resume[:30]))
if sans_concept:
    print(f"{len(sans_concept)} document(s) without concept and without reason:", ", ".join(sans_concept[:30]))
sens_unique = sorted(f"{x.stem} -> {y.stem}" for x, y in liens
                     if (y, x) not in liens and "entity" not in (genre[x], genre[y])
                     and (genre[x] in idees or genre[y] in idees))
if sens_unique:
    print(f"{len(sens_unique)} link(s) without return:", "; ".join(sens_unique[:30]))
# entre deux idées, la relation s'écrit dans ## Relations des deux fiches
relations = {}
for p, fm, corps in toutes:
    if fm.get("kind") in idees:
        m = re.search(r"(?ms)^## Relations[^\n]*\n(.*?)(?=^## |\Z)", corps)
        relations[p.resolve()] = {(p.parent / c.replace("%20", " ")).resolve() for c in LIEN.findall(m[1] if m else "")}
for x, cibles_x in relations.items():
    for y in sorted(cibles_x):
        if y in relations and y != x and x not in relations[y]:
            fautes.append(f"[{x.stem}] ## Relations links {y.stem}, whose ## Relations does not link back: write the relation there too")
print(f"{len(toutes)} pages; {len(fautes)} fault(s); {len(seules)} page(s) cited by no other")
for f in fautes:
    print("  ", f)
if a_verifier:
    print(f"{len(a_verifier)} thesis title(s) to check:", "; ".join(a_verifier[:30]))
if seules:
    print("To link:", ", ".join(seules[:30]))

# documents de sources/ qu'aucune fiche ne décrit encore
decrits = {str(c) for _, fm, _ in toutes for champ in ("files", "texts") for c in (fm.get(champ) or [])}
liste = BABEL / "ecartes.md"                           # « - sources/… — raison »
ecartes = set(re.findall(r"^- (sources/.+?) — \S", liste.read_text(encoding="utf-8"), re.M)) if liste.exists() else set()
if ecartes:
    print(f"{len(ecartes)} document(s) set aside, with their reason: ecartes.md")
a_ficher, a_convertir = [], []
for f in a_lire():
    chemin = str(f.relative_to(BABEL))
    if chemin not in decrits and chemin not in ecartes:
        o = obstacle(f)
        if o:
            a_convertir.append(f"- {chemin} — {o}")
        else:
            a_ficher.append(chemin)
(BABEL / "journal").mkdir(exist_ok=True)
(BABEL / "journal" / "a_ficher.txt").write_text("\n".join(a_ficher), encoding="utf-8")
print(f"{len(a_ficher)} document(s) without a page (list: journal/a_ficher.txt)")
(BABEL / "journal" / "a_convertir.md").write_text("\n".join(a_convertir), encoding="utf-8")
if a_convertir:
    print(f"{len(a_convertir)} document(s) Babel cannot read yet, to report with what to do (list: journal/a_convertir.md)")
~~~~

### `outils/ingerer.py`: checks the ingestion protocol

~~~~python
#!/usr/bin/env python3
"""Contrôle par la machine du protocole d'ingestion (Babel/CLAUDE.md). Depuis le dossier racine :

  ingerer.py installer                  branche le contrôle sur Claude Code (une fois, avec accord)
  ingerer.py debut NOM TEXTE            ouvre l'ingestion d'un document (une seule ouverte à la fois)
  ingerer.py chercher NOM "idée" …      cherche dans Babel par le sens et note la recherche
  ingerer.py etat NOM                   dit, point par point, ce qui est prouvé
  ingerer.py finir NOM                  vérifie et clôt (sans NOM : toutes les ingestions ouvertes)
  ingerer.py relier FICHIER.json        pose les liens document <-> concept dans les deux sens
  ingerer.py retours NOM                met à jour, dans les documents liés, les lignes reprises de NOM (après correction)
  ingerer.py suspendre NOM              remet à plus tard (debut reprend là où l'on en était)
  ingerer.py abandon NOM "raison"       abandon, signalé à la personne
  ingerer.py hook                       appelé par Claude Code, jamais à la main
Les documents arrivent un par un, par la file (outils/file.py), qui ouvre l'ingestion, lance l'agent et clôt.

Les traces de lecture sont écrites par Claude Code, pas par Claude. Ce programme prouve qu'un fichier
a été ouvert et une recherche lancée ; il ne prouve pas que la lecture a été bien faite."""
import json, os, re, subprocess, sys, time, unicodedata
from collections import Counter
from pathlib import Path

BABEL = Path(__file__).resolve().parent.parent
RACINE = BABEL.parent
W = BABEL / "wiki"
D = BABEL / "journal" / "ingestion"


def charger(p, defaut):
    try:
        return json.loads(Path(p).read_text(encoding="utf-8"))
    except Exception:
        return defaut


def ecrire(p, x):
    Path(p).parent.mkdir(parents=True, exist_ok=True)
    Path(p).write_text(json.dumps(x, ensure_ascii=False, indent=1), encoding="utf-8")


def texte_de(p):
    p = Path(p)
    return p.read_text(encoding="utf-8", errors="replace") if p.is_file() else ""


def dossiers(statut=None):
    tous = [charger(p, {}) for p in D.glob("*.json")]
    return [s for s in tous if isinstance(s, dict) and s.get("slug") and statut in (None, s.get("statut"))]


def traces(slug):
    return [json.loads(x) for x in texte_de(D / f"{slug}.traces.jsonl").splitlines() if x.strip()]


def noter(slug, **evt):
    D.mkdir(parents=True, exist_ok=True)
    evt["t"] = time.time()
    with (D / f"{slug}.traces.jsonl").open("a", encoding="utf-8") as f:
        f.write(json.dumps(evt, ensure_ascii=False) + "\n")


def lu_en_entier(tr, chemin):
    """Les lectures couvrent-elles toutes les lignes du fichier ? On compte ce que l'outil Read a réellement
    rendu (startLine, numLines de sa réponse, que le hook enregistre). Une lecture dont on ne connaît pas
    l'étendue ne compte pour rien : jamais « 2000 lignes » par défaut."""
    chemin = str(Path(chemin).resolve())
    brut = texte_de(chemin)                      # lignes comme les compte Read : seulement les « \n »
    total = len(brut.split("\n")) - (1 if brut.endswith("\n") else 0)   # (splitlines compterait aussi les sauts de page)
    vues, lectures = set(), []
    for e in tr:
        if e.get("outil") == "Read" and e.get("fichier") == chemin:
            lectures.append(e)
            if not e.get("limit"):
                continue
            debut = max(int(e.get("offset") or 1), 1)
            vues.update(range(debut, min(debut + int(e["limit"]), total + 1)))
    return total - len(vues), lectures


def normal(s):
    s = unicodedata.normalize("NFKC", s)
    s = re.sub(r"-\s*\n\s*", "", s).replace("’", "'").replace("‘", "'").replace("“", '"').replace("”", '"')
    return re.sub(r"\s+", " ", s).strip().lower()


def sans_accents(s):
    s = unicodedata.normalize("NFKD", s.lower())
    s = "".join(ch for ch in s if not unicodedata.combining(ch)).replace("’", "'")
    return re.sub(r"\s+", " ", re.sub(r"[^\w' -]", " ", s)).strip()


def liens(p):
    return {Path(x).stem for x in re.findall(r"\]\(([^)#]+\.md)", texte_de(p))}


def sec(t, titre):
    m = re.search(rf"(?ms)^## {titre}(?! retours)[^\n]*\n(.*?)(?=^## |\Z)", t)
    return m[1] if m else ""


def champ(t, nom):
    m = re.search(rf"^{nom}:\s*(\[.*\])\s*(#.*)?$", t, re.M)
    try:
        return json.loads(m[1]) if m else []
    except ValueError:
        return []


def entete(t, nom):
    m = re.search(rf'^{nom}:\s*"?([^"\n]*)"?\s*$', t, re.M)
    return m[1].strip() if m else ""


def indexe(collection, source):
    try:
        import chromadb
        from commun import verrou
        _v = verrou(False)
        c = chromadb.PersistentClient(path=str(BABEL / "index_semantique")).get_collection(collection, embedding_function=None)
        return c.get(where={"source": source}, include=["documents"])["documents"]
    except Exception:
        return []


def outil(nom, *args):
    return subprocess.run([sys.executable, str(BABEL / "outils" / nom), *args], capture_output=True, text=True, cwd=RACINE)


def fiche_de(nom):
    """Chemin d'une fiche documents/concepts/thèses d'après son nom (ou un chemin) ; None si absente."""
    nom = Path(str(nom)).stem
    for d in ("sources", "concepts"):
        if (W / d / f"{nom}.md").is_file():
            return W / d / f"{nom}.md"
    return None


def une_a_la_fois(slug):
    """Un document à la fois : on n'ouvre pas une ingestion tant qu'une autre est ouverte."""
    ouv = [x["slug"] for x in dossiers("ouverte") if x["slug"] != slug]
    if ouv:
        sys.exit("Refused: an ingestion is already open (" + ", ".join(ouv) + "): finish, suspend or abandon it first.")


def recherches_de(s):
    return [e for e in traces(s["slug"]) if e.get("outil") == "recherche"]


def lu_avant_ses_notes(slug, texte):
    """Celui qui a écrit les notes avait-il, à ce moment-là, ouvert tout le texte ?"""
    notes = str((D / f"{slug}.notes.md").resolve())
    lect = [json.loads(x) for x in (D / "lectures.jsonl").read_text(encoding="utf-8").splitlines() if x.strip()] if (D / "lectures.jsonl").exists() else []
    for n in traces(slug):
        if n.get("outil") == "Write" and n.get("fichier") == notes:
            siennes = [x for x in lect if x.get("agent") == n.get("agent") and x["t"] < n["t"]]
            if lu_en_entier(siennes, texte)[0] <= 0:
                return True
    return False


def liens_de(t):
    return [Path(x).stem for x in re.findall(r"\]\(([^)#]+\.md)", t)]


# ---------------------------------------------------------------- citations ---------------------------------

def source_propre(texte, fichiers):
    """Le texte du document, sans numéros de ligne en marge ni en-têtes/pieds de page répétés."""
    brut = texte_de(texte)
    for f in fichiers:          # un PDF en deux colonnes coupe les phrases : lecture sans colonnes
        if f.lower().endswith(".pdf") and (BABEL / f).is_file():
            brut += "\n" + subprocess.run(["pdftotext", str(BABEL / f), "-"], capture_output=True, text=True).stdout
    lignes = brut.splitlines()
    repetees = Counter(l.strip() for l in lignes if 0 < len(l.strip()) < 80)
    garde = [l for l in lignes if not re.fullmatch(r"\s*\d{1,4}\s*", l) and not re.fullmatch(r"\[page PDF \d+\]", l.strip())
             and not (0 < len(l.strip()) < 80 and repetees[l.strip()] >= 3)]
    return normal("\n".join(garde))


def citations_a_verifier(slug, fiche, texte):
    t = texte_de(fiche)
    reglees = {normal(x) for x in charger(D / f"{slug}.citations-reglees.json", [])}
    src = source_propre(texte, champ(t, "files"))
    out = []
    for l in sec(t, "Passages").splitlines():
        page = re.search(r"\bp\.\s*(PDF\s*)?[\d–-]+", l)
        for x in re.findall(r"[«\"“]\s*([^«»\"“”]{25,}?)\s*[»\"”]", l):
            n = normal(x).rstrip(".,;:…")
            if n not in src and n not in reglees:
                out.append(f"« {x[:70]}… » ({page[0] if page else 'page ?'})")
    return out


# ---------------------------------------------------------------- contrôles ---------------------------------

def controles(slug):
    s = charger(D / f"{slug}.json", {})
    tr = traces(slug)
    texte = RACINE / s.get("texte", "?")
    fiche = W / "sources" / f"{slug}.md"
    carte = W / "carte.md"
    res = []

    def c(etape, libelle, ok, detail="", bloquant=True):
        res.append((etape, libelle, bool(ok), "" if ok else detail, bloquant))

    c("1", "duplicate checked at opening", "proches" in s)
    c("2-3", "text present and not empty", texte.is_file() and len(texte_de(texte).strip()) >= 50, s.get("texte", ""))
    rel = s.get("texte", "").removeprefix(BABEL.name + "/")
    c("4", "text indexed", indexe("textes", rel), "run indexer.py")
    c("5", "document read in full, by the author of the notes, before the notes", texte.is_file() and lu_avant_ses_notes(slug, texte),
      "read the WHOLE text file with Read, in parts if it is long, yourself, then (re)write the notes")
    notes = str((D / f"{slug}.notes.md").resolve())
    ecrites = [e for e in tr if e.get("outil") == "Write" and e.get("fichier") == notes]
    manque, lectures = lu_en_entier(tr, carte)
    avant = False
    if ecrites:
        n = ecrites[0]
        memes = [e["t"] for e in lectures if e.get("agent") == n.get("agent")]
        avant = memes and min(memes) > n["t"]
    c("6", "ideas of the document noted before opening the map", avant, f"redo: abandon, debut, reread the document, notes ({notes}), then the map")
    c("7", "map read in full", lectures and manque == 0, f"{manque} line(s) not opened")

    ouverts = {Path(e["fichier"]).stem for e in tr
               if e.get("outil") in ("Read", "Write") and "/wiki/" in e.get("fichier", "")}
    lues = {Path(e["fichier"]).stem for e in tr if e.get("outil") == "Read" and "/wiki/" in e.get("fichier", "")}
    cites = liens(fiche)
    concepts = {x for x in cites if (W / "concepts" / f"{x}.md").exists()}

    # 8. verdicts sur les documents reliés
    verdicts = charger(D / f"{slug}.verdicts.json", None)
    vd = {}
    if isinstance(verdicts, list):
        for x in verdicts:
            if isinstance(x, dict) and x.get("fiche"):
                vd[Path(str(x["fiche"])).stem] = x
    mauvais = [n for n, x in vd.items() if x.get("verdict") not in ("meme", "forte", "aucune")
               or (x.get("verdict") in ("meme", "forte") and not (str(x.get("relation", "")).strip() and str(x.get("passage", "")).strip()))]
    c("8", "verdicts well formed (meme/forte/aucune; relation and passage for meme and forte)", not mauvais, ", ".join(mauvais)[:400])
    non_lues = sorted(n for n in set(vd) if fiche_de(n) and n not in lues)
    c("8", "each judged page opened with Read", not non_lues, "not opened: " + ", ".join(non_lues)[:400])
    sans_lien = []
    for n, x in vd.items():
        if x.get("verdict") not in ("meme", "forte"):
            continue
        p = fiche_de(n)
        ok = n in cites or (p is not None and p.parent.name == "concepts" and slug in liens(p))
        if not ok:
            sans_lien.append(n)
    c("8", "each « meme » or « forte » verdict written as a link", not sans_lien, "no link: " + ", ".join(sorted(sans_lien))[:400])
    def venu_de(n):           # lien écrit par l'ingestion d'un autre document, qui a jugé celui-ci
        return any(isinstance(x, dict) and Path(str(x.get("fiche", ""))).stem == slug and x.get("verdict") in ("meme", "forte")
                   for x in (charger(D / f"{n}.verdicts.json", []) or []))
    faibles = sorted(n for n in liens_de(sec(texte_de(fiche), "Links")) if fiche_de(n) and n != slug
                     and vd.get(n, {}).get("verdict") not in ("meme", "forte") and not venu_de(n))
    c("8", "no weak link under ## Links (every link to a page has a strong verdict)", not faibles,
      "remove or judge: " + ", ".join(faibles)[:400])
    sans_retour = sorted(n for n, x in vd.items() if x.get("verdict") in ("meme", "forte")
                         and (W / "sources" / f"{n}.md").is_file() and n != slug and slug not in liens(W / "sources" / f"{n}.md"))
    c("14", "link written back in each linked document (by finir)", not sans_retour, ", ".join(sans_retour)[:400])
    c("8", "all linked concept pages opened", concepts <= ouverts, "not opened: " + ", ".join(sorted(concepts - ouverts)))

    q = [e for e in tr if e.get("outil") == "recherche"]
    n = len({i for e in q for i in e.get("idees", [])})
    c("9", "at least 3 ideas searched by meaning", n >= 3, f"{n} idea(s): ingerer.py chercher")
    c("9", "word search in Babel", any(e.get("outil") == "mots" for e in tr), "Grep tool on Babel/")

    c("11", "page written", fiche.is_file())
    if fiche.is_file():
        t = texte_de(fiche)
        fausses = citations_a_verifier(slug, fiche, texte)
        c("11", "quotations under « ## Passages » found in the text", not fausses,
          "to check (not blocking; never alter a quotation to make it pass): " + " | ".join(fausses), bloquant=False)
        c("12", "theses stated under « ## Theses », or their absence said", re.search(r"^## Theses[^\n]*\n\s*\S", t, re.M), "section to write in the page")
        c("12", "at least one concept, or the reason under « ## Concepts »", concepts or sec(t, "Concepts").strip())
        sr = [x for x in concepts if not re.search(r"^resume:\s*\S", texte_de(W / "concepts" / f"{x}.md"), re.M)]
        c("12", "resume on each linked concept", not sr, ", ".join(sorted(sr)))
        sans = [x for x in concepts if slug not in liens(W / "concepts" / f"{x}.md")]
        c("14", "links back from the concepts", not sans, ", ".join(sorted(sans)))
    neufs = [p for p in (W / "concepts").glob("*.md") if p.stem not in s.get("concepts_avant", [])]
    if neufs:
        t_neuf = min(getattr(p.stat(), "st_birthtime", p.stat().st_mtime) for p in neufs)
        c("15", "new concept searched in turn", any(e["t"] > t_neuf for e in recherches_de(s)), ", ".join(p.stem for p in neufs))
        sans_par = [p.stem for p in neufs if entete(texte_de(p), "kind") == "concept" and entete(texte_de(p), "origin") == "external"
                    and "(" not in entete(texte_de(p), "title") and entete(texte_de(fiche), "lang") not in ("en", "eng", "english")]
        c("12", "external concept: title « name in my language (author's name) »", not sans_par,
          "to check (unless the author names it in English): " + ", ".join(sans_par), bloquant=False)
        theses = [p.stem for p in neufs if entete(texte_de(p), "kind") == "thesis"]
        doubles = [x for x in theses if re.search(r" et |;| ; ", entete(texte_de(W / "concepts" / f"{x}.md"), "title"))]
        c("12", "thesis created: a single proposition (title without « and » or « ; » between two claims)", not doubles,
          "to check: " + ", ".join(doubles), bloquant=False)
        typ = entete(texte_de(fiche), "type")
        c("12", "at most 3 theses created" + (" per chapter" if typ == "book" else ""), typ == "book" or len(theses) <= 3,
          f"{len(theses)} theses created ({', '.join(theses)})" + (": book, count per chapter" if typ == "book" else ": keep only the general thesis or theses"),
          bloquant=False)
    log = texte_de(W / "log.md")
    c("16", "entry in log.md, with the pages examined",
      any(slug in b and re.search("examin", b, re.I) for b in re.split(r"(?m)^## ", log)))
    if fiche.is_file():
        c("17", "map rebuilt after the page", carte.is_file() and carte.stat().st_mtime >= fiche.stat().st_mtime, "run controler.py")
        docs = indexe("wiki", f"wiki/sources/{slug}.md")
        corps = normal(texte_de(fiche))
        c("17", "page indexed in its last version", docs and all(normal(d).split("] ", 1)[-1][-60:] in corps for d in docs), "run indexer.py")
    sortie = outil("controler.py").stdout
    fautes = re.search(r"(\d+) fault\(s\)", sortie)
    autres = [x for x in sortie.splitlines() if re.match(r"\d+ (link\(s\) without return|document\(s\) without concept|concept\(s\))", x)
]
    c("17", "controler.py with no fault and no link to fix", fautes and fautes[1] == "0" and not autres,
      " ; ".join(([fautes[0]] if fautes else ["unreadable output"]) + autres)[:300])
    return res


def rapport(slug):
    res = controles(slug)
    lignes = [f"Ingestion of {slug} — what the machine checked:"]
    for etape, libelle, ok, d, bloquant in res:
        marque = "yes" if ok else ("NO" if bloquant else "to check")
        lignes.append(f"  {marque}  [{etape}] {libelle}" + (f" — {d}" if d else ""))
    lignes.append("  Not checkable: the quality of the reading, the soundness of the links, the report.")
    return "\n".join(lignes), [r for r in res if not r[2] and r[4]], [r for r in res if not r[2] and not r[4]]


def signaler_au_log(slug, signaux):
    if not signaux:
        return
    with (W / "log.md").open("a", encoding="utf-8") as f:
        f.write(f"\n## {time.strftime('%Y-%m-%d')} — {slug}: flagged by ingerer.py at closing\n"
                + "".join(f"- [{e}] {lib} — {d}\n" for e, lib, _, d, _ in signaux))


def clore(slug):
    s = charger(D / f"{slug}.json", {})
    texte, manques, signaux = rapport(slug)
    if manques:
        print(f"{slug} — NOT closed:\n  " + "\n  ".join(x for x in texte.splitlines() if " NO " in x or "to check" in x))
        return False
    s["statut"] = "close"
    ecrire(D / f"{slug}.json", s)
    (D / f"{slug}.rapport.txt").write_text(texte + "\n", encoding="utf-8")
    signaler_au_log(slug, signaux)
    print(texte + f"\n{slug} : close" + (f", {len(signaux)} point(s) to check (written in log.md)" if signaux else ""))
    return True


def phrase_retour(etiquette, titre, slug, rel, pas):
    """Ligne écrite dans la fiche du document cité : « [Autre document] est en relation avec ce texte », la relation
    (posée par l'autre document), puis le passage de l'autre document, attribué : « Auteur, p. n : « … » »."""
    rel = re.sub(r"\s+", " ", str(rel or "")).strip().rstrip(" .;")
    pas = re.sub(r"\s+", " ", str(pas or "")).strip().rstrip(" .;")
    auteur = etiquette.rsplit(" ", 1)[0] if re.search(r" \d{4}$", etiquette) else etiquette
    rel = sans_claude(rel)
    e = re.match(r"^([^\W\d_]+(?: (?:et|and) [^\W\d_]+)*(?: en partie| in part)?)\s*(\([^)]*\))?\s*(?::\s*(.+))?$", rel)
    verbes = set(RELATIONS) | set(PRONOMS) | {"cite", "voisin", "voisine"}
    if e and e[1].split()[0].lower() in verbes and (e[3] or len(e[1].split()) <= 4):
        en = [PRONOMS.get(x, RELATIONS.get(x, x)).replace(" it", "") for x in re.split(r" et | and ", e[1].lower().replace(" en partie", "").replace(" in part", ""))]
        ligne = f"- [{etiquette} — {titre}]({slug}.md) {' and '.join(en)}{' in part' if 'partie' in e[1] or 'in part' in e[1] else ''} this text" + (f" {e[2]}" if e[2] else "")
        ligne += f" : {e[3].strip()}." if e[3] else "."
    else:                     # une phrase qui nomme les deux auteurs se lit des deux côtés : même forme que ## Liens
        ligne = f"- [{etiquette} — {titre}]({slug}.md)" + (f" : {rel[0].upper() + rel[1:]}." if rel else "")
    if pas:
        morceaux = []
        for m in pas.split(" ; "):
            m = m.strip()
            q = re.match(r"^(.*?),\s*((?:p|pp)\.\s*(?:PDF\s*)?[\divxlc][\w\-–, ]*|§\s*[\d.]+)$", m)
            cit, page = (q.group(1), q.group(2)) if q else (m, "")
            cit = cit.strip().strip("«»\"“” ").strip()
            morceaux.append((cit, page))
        if all(page for _, page in morceaux):        # même forme que les autres lignes : « passage », page
            ligne += " " + "; ".join(f"“{cit}”, {page}" for cit, page in morceaux)
        else:
            ligne += f" “{pas.strip('«»“” ')}”"
    return ligne


def retours_documents(slug):
    """Écrit dans la fiche de chaque document jugé « meme » ou « forte » le lien retour vers le nouveau document."""
    verdicts = charger(D / f"{slug}.verdicts.json", None)
    fiche = W / "sources" / f"{slug}.md"
    if not isinstance(verdicts, list) or not fiche.is_file():
        return 0
    tf = texte_de(fiche)
    titre = (re.search(r'^title:\s*"?([^"\n]+)', tf, re.M) or [0, slug])[1].strip()
    an = entete(tf, "year")
    nom = (champ(tf, "authors") or [""])[0].split(",")[0].strip()
    etiquette = f"{nom} {an}".strip() or titre
    faits = 0
    for x in verdicts:
        if not isinstance(x, dict) or x.get("verdict") not in ("meme", "forte"):
            continue
        cible = W / "sources" / f"{Path(str(x.get('fiche', ''))).stem}.md"
        if not cible.is_file() or cible == fiche or slug in liens(cible):
            continue
        rel = str(x.get("relation", "")).strip()
        ligne = phrase_retour(etiquette, titre, slug, rel, x.get("passage", ""))
        cible.write_text(section(texte_de(cible), "Links", ligne), encoding="utf-8")
        faits += 1
    if faits:
        noter(slug, outil="retours", nombre=faits)
    return faits


def actualiser_retours(slug):
    """Après une correction : si une ligne de ## Links de ce document a changé, la ligne jumelle de l'autre
    document la reprend. Une relation retirée n'est pas effacée en face : elle est signalée."""
    tf = texte_de(W / "sources" / f"{slug}.md")
    faits, signales = [], []
    for x in charger(D / f"{slug}.verdicts.json", []) or []:
        if not isinstance(x, dict) or x.get("verdict") not in ("meme", "forte"):
            continue
        nom = Path(str(x.get("fiche", ""))).stem
        cible = W / "sources" / f"{nom}.md"
        if nom == slug or not cible.is_file():
            continue
        tc = texte_de(cible)
        face = re.search(rf"(?m)^(- \[[^\n]*?\]\({re.escape(slug)}\.md\)) : (.+)$", sec(tc, "Links"))
        ici = re.search(rf"(?m)^- \[[^\n]*?\]\({re.escape(nom)}\.md\) ?: (.+)$", sec(tf, "Links"))
        if not face:
            continue
        if not ici:
            signales.append(nom)
        elif ici[1].strip() != face[2].strip():
            cible.write_text(tc.replace(face[0], f"{face[1]} : {ici[1].strip()}", 1), encoding="utf-8")
            faits.append(nom)
    print("Links updated in: " + (", ".join(faits) or "none"))
    if signales:
        print("To check, link no longer readable in " + slug + " but still present in: " + ", ".join(signales))


def journal(slug):
    """L'entrée de log.md (fiches créées, rattachements, liens, fiches examinées et écartées) est écrite par le
    programme d'après les traces, les verdicts et les propositions, une seule fois."""
    s = charger(D / f"{slug}.json", {})
    lg = texte_de(W / "log.md") if (W / "log.md").is_file() else "# Ingestion log\n"
    if f"## {slug} — " in lg:                      # un second « finir » refait l'entrée, sans la doubler
        lg = re.sub(rf"\n## {re.escape(slug)} — [^\n]*\((?:document seul|single document)\)\n(?:(?!## )[^\n]*\n)*", "\n", lg)
        (W / "log.md").write_text(lg, encoding="utf-8")
    tr = traces(slug)
    ouvertes = sorted({Path(e["fichier"]).stem for e in tr if e.get("outil") == "Read" and "/wiki/" in e.get("fichier", "")
                       and Path(e["fichier"]).stem not in ("carte", "index", "log", "citations")})
    neufs = sorted(p.stem for p in (W / "concepts").glob("*.md") if p.stem not in s.get("concepts_avant", []) and slug in texte_de(p))
    fiche = W / "sources" / f"{slug}.md"
    concepts = sorted(x for x in liens(fiche) if (W / "concepts" / f"{x}.md").exists()) if fiche.is_file() else []
    vd = charger(D / f"{slug}.verdicts.json", [])
    forts = sorted(str(x.get("fiche")) for x in vd if isinstance(x, dict) and x.get("verdict") in ("meme", "forte"))
    pr = charger(D / f"{slug}.propositions.json", [])
    ecartees = [f"{x.get('nom')} ({x.get('raison') or x.get('relation')})" for x in pr if isinstance(x, dict) and x.get("ecartee")]
    l = [f"\n## {slug} — {time.strftime('%Y-%m-%d %H:%M')} (single document)",
         "Concept or thesis pages created: " + (", ".join(neufs) or "none"),
         "Attached to existing concepts or theses: " + (", ".join(c for c in concepts if c not in neufs) or "none"),
         "Strong links to documents: " + (", ".join(forts) or "none"),
         "Pages examined: " + (", ".join(x for x in ouvertes if x != slug) or "none"),
         "Candidates rejected: " + ("; ".join(ecartees) or "none")]
    with (W / "log.md").open("a", encoding="utf-8") as f:
        f.write("\n".join(l) + "\n")


def liens_source(slug):
    """Met en tête de « ## Source » les liens cliquables vers l'original et le texte extrait (champs files et texts)."""
    fiche = W / "sources" / f"{slug}.md"
    if not fiche.is_file():
        return
    t = texte_de(fiche)
    m = re.search(r"(?m)^## Source[^\n]*\n", t)
    if not m or "](../../" in t[m.end():m.end() + 600]:
        return
    url = lambda c: "../../" + str(c).replace(" ", "%20")
    morceaux = [f"[Original]({url(c)})" for c in champ(t, "files") or []]
    morceaux += [f"[Extracted text]({url(c)})" for c in champ(t, "texts") or [] if c not in (champ(t, "files") or [])]
    if morceaux:
        fiche.write_text(t[:m.end()] + " · ".join(morceaux) + "\n\n" + t[m.end():].lstrip("\n"), encoding="utf-8")


def trier_citations(slug):
    """Range « ## Citations principales » par auteur (ordre alphabétique), puis par année."""
    fiche = W / "sources" / f"{slug}.md"
    if not fiche.is_file():
        return
    t = texte_de(fiche)
    m = re.search(r"(?ms)^## Main references\n(.*?)(?=^## |\Z)", t)
    if not m:
        return
    lignes = [l for l in m[1].splitlines() if l.strip()]
    if not lignes or not all(l.startswith("- ") for l in lignes):
        return
    def cle(l):
        an = re.search(r"\b(1[5-9]\d\d|20\d\d)\b", l)
        auteur = re.split(r"[,(«“*]", l[2:].strip(" *«“"), maxsplit=1)[0]
        return (re.split(r" et | and ", sans_accents(auteur))[0], an[1] if an else "9999", sans_accents(l))
    bloc = "\n".join(sorted(lignes, key=cle)) + "\n"
    fiche.write_text(t[:m.start(1)] + bloc + ("\n" if t[m.end():] else "") + t[m.end():], encoding="utf-8")


def finir(slug=None):
    """Refait carte et index une fois, puis vérifie et clôt ; n'affiche que ce qui manque."""
    cibles = [slug] if slug else [s["slug"] for s in concernees()]
    for x in cibles:
        liens_source(x)
        trier_citations(x)
        journal(x)
    for x in cibles:
        n = retours_documents(x)
        if n:
            print(f"{x}: {n} link(s) written back in the linked document pages")
    for p in ("controler.py", "indexer.py"):
        outil(p)
    reste = sum(0 if clore(x) else 1 for x in cibles)
    print(f"{reste} ingestion(s) not closed.")
    if reste:
        sys.exit(1)


# ---------------------------------------------------------------- hook ---------------------------------------

def hook():
    e = json.load(sys.stdin)
    evt, nom, ent = e.get("hook_event_name"), e.get("tool_name"), e.get("tool_input") or {}
    role = os.environ.get("BABEL_ROLE", "")       # posé par outils/file.py pour ses agents
    if role in ("relecture", "correction"):       # ni traces ni blocage : la correction ne touche à aucune ingestion
        return
    ouvertes = dossiers("ouverte")
    sess = e.get("session_id")

    def mienne(s):
        """Une ingestion ouverte par la file n'appartient qu'à l'agent que la file a lancé pour elle ; les
        autres conversations (celle de la personne, par exemple) ne sont ni tracées ni bloquées par elle."""
        if s.get("file"):
            return role == "ingestion" and os.environ.get("BABEL_NOM") == s["slug"]
        vues = set(texte_de(D / f"{s['slug']}.session").split())
        return not vues or not sess or sess in vues

    if evt == "PreToolUse":
        f = Path(ent.get("file_path") or "x")
        agent = e.get("agent_id")
        cible = f.resolve()
        if nom == "Read" and cible == (W / "carte.md").resolve():
            lus = [s for s in ouvertes if any(x.get("outil") == "Read" and x.get("agent") == agent
                   and x.get("fichier") == str((RACINE / s.get("texte", "?")).resolve()) for x in traces(s["slug"]))]
            sans = [s["slug"] for s in (lus or [s for s in ouvertes if mienne(s)]) if mienne(s) and not (D / f"{s['slug']}.notes.md").is_file()]
            if sans:
                print("The map opens after the step 6 notes: read and note the document first (Write tool):\n  "
                      + "\n  ".join(f"{D.relative_to(RACINE)}/{x}.notes.md" for x in sans), file=sys.stderr)
                sys.exit(2)
        if (nom == "Write" and f.suffix == ".md" and f.parent.resolve() == (W / "sources").resolve()
                and not f.exists() and f.stem not in [s["slug"] for s in ouvertes]):
            print(f"New page refused: open the ingestion first:\n  {BABEL.name}/.venv/bin/python "
                  f"{BABEL.name}/outils/ingerer.py debut {f.stem} <text path>\nthen follow {BABEL.name}/CLAUDE.md.", file=sys.stderr)
            sys.exit(2)

    elif evt == "PostToolUse":
        lu = Path(ent.get("file_path") or "x")
        rep = e.get("tool_response")
        fichier_lu = rep.get("file") if isinstance(rep, dict) else None
        if nom == "Read":
            if isinstance(fichier_lu, dict) and fichier_lu.get("numLines"):   # ce qui a réellement été reçu
                ent = {**ent, "offset": fichier_lu.get("startLine"), "limit": fichier_lu["numLines"]}
            else:                                                            # étendue inconnue : ne compte pas
                ent = {**ent, "limit": ent.get("limit") if ent.get("limit") and ent.get("offset") else None}
        if nom == "Read" and lu.suffix in (".txt", ".md") and W not in lu.resolve().parents:
            D.mkdir(parents=True, exist_ok=True)
            with (D / "lectures.jsonl").open("a", encoding="utf-8") as j:
                j.write(json.dumps({"outil": "Read", "fichier": str(lu.resolve()), "offset": ent.get("offset"),
                                    "limit": ent.get("limit"), "agent": e.get("agent_id"), "t": time.time()}) + "\n")
        if nom == "Bash":
            m = re.search(r"ingerer\.py\s+debut\s+(\S+)", ent.get("command", ""))
            if m and e.get("session_id"):
                with (D / f"{m[1]}.session").open("a", encoding="utf-8") as j:
                    j.write(e["session_id"] + "\n")
        for s in ouvertes:
            if not mienne(s):
                continue
            agent = e.get("agent_id")
            if nom in ("Read", "Write", "Edit") and ent.get("file_path"):
                noter(s["slug"], outil="Write" if nom == "Edit" else nom, fichier=str(Path(ent["file_path"]).resolve()),
                      offset=ent.get("offset"), limit=ent.get("limit"), agent=agent)
            elif nom == "Grep" and BABEL.name in str(ent.get("path", "")):
                noter(s["slug"], outil="mots", motif=ent.get("pattern"), agent=agent)
            elif nom == "Bash" and re.search(rf"\b(grep|rg)\b[^|;&]*{BABEL.name}/", ent.get("command", "")):
                noter(s["slug"], outil="mots", motif=ent["command"][:200], agent=agent)

    elif evt == "Stop":
        ouvertes = [s for s in ouvertes if mienne(s)]
        connues = set(charger(D / "connues.txt", []))
        suivies = {s["slug"] for s in dossiers()}
        manques = [f"page written without ingestion: {p.stem}" for p in sorted((W / "sources").glob("*.md"))
                   if p.stem not in connues | suivies]
        manques += [f"ingestion not closed: {s['slug']} (ingerer.py etat {s['slug']}, then finir, suspendre or abandon)" for s in ouvertes]
        n = charger(D / "blocages.txt", 0) + 1 if manques else 0
        if manques or (D / "blocages.txt").exists():
            ecrire(D / "blocages.txt", n)
        attente = sorted(s["slug"] for s in dossiers("suspendue"))
        if not manques and attente != charger(D / "signalees.txt", []):
            ecrire(D / "signalees.txt", attente)
            if attente:
                print(json.dumps({"systemMessage": "Babel: ingestion(s) suspended, hence incomplete: " + ", ".join(attente)}))
        if 0 < n <= 3:
            print("Ingestion protocol not finished:\n- " + "\n- ".join(manques), file=sys.stderr)
            sys.exit(2)
        if n > 3:
            ecrire(D / "blocages.txt", 0)
            print(json.dumps({"systemMessage": "WARNING — Babel: protocol not followed: " + " ; ".join(manques)}))


def installer():
    reglages = RACINE / ".claude" / "settings.json"
    if reglages.exists() and charger(reglages, None) is None:
        sys.exit(f"{reglages} est illisible : je n'y touche pas.")
    r = charger(reglages, {})
    commande = (f'"$CLAUDE_PROJECT_DIR/{BABEL.name}/.venv/bin/python" '
                f'"$CLAUDE_PROJECT_DIR/{BABEL.name}/outils/ingerer.py" hook')
    for evt, motif in (("PreToolUse", "Read|Write|Edit"), ("PostToolUse", "Read|Write|Edit|Grep|Bash"), ("Stop", None)):
        blocs = r.setdefault("hooks", {}).setdefault(evt, [])
        if not any("ingerer.py" in h.get("command", "") for b in blocs for h in b.get("hooks", [])):
            bloc = {"hooks": [{"type": "command", "command": commande}]}
            blocs.append({"matcher": motif, **bloc} if motif else bloc)
    ecrire(reglages, r)
    ecrire(D / "connues.txt", sorted(p.stem for p in (W / "sources").glob("*.md")))
    print(f"Contrôle branché dans {reglages}.")


def concernees():
    return sorted(dossiers("ouverte"), key=lambda s: s["slug"])


def section(t, titre, ligne):
    """Ajoute une ligne à la fin de la section « ## titre » (créée si elle manque)."""
    m = re.search(rf"(?m)^## {titre}(?! retours)[^\n]*\n", t)
    if not m:
        return t.rstrip() + f"\n\n## {titre}\n{ligne}\n"
    fin = re.search(r"(?m)^## ", t[m.end():])
    i = m.end() + fin.start() if fin else len(t)
    return t[:i].rstrip() + "\n" + ligne + "\n" + ("\n" + t[i:] if fin else "")


RELATIONS = {"definit": "defines", "définit": "defines", "introduit": "introduces",
             "instancie": "illustrates", "illustre": "illustrates", "precise": "refines", "précise": "refines",
             "appuie": "supports", "nuance": "qualifies", "contredit": "contradicts", "prolonge": "extends",
             "applique": "applies", "precede": "precedes", "précède": "precedes", "discute": "discusses",
             "meme": "takes up", "même": "takes up", "reprend": "takes up", "mobilise": "uses", "emploie": "uses",
             "soutient": "supports"}
RELATIONS.update({v.split()[0]: v for v in set(RELATIONS.values())})       # les mêmes verbes, donnés en anglais
RELATIONS.update({"define": "defines", "introduce": "introduces", "illustrate": "illustrates", "refine": "refines",
                  "support": "supports", "qualify": "qualifies", "contradict": "contradicts", "extend": "extends",
                  "apply": "applies", "precede": "precedes", "discuss": "discusses", "use": "uses"})


M = r"(?:lectures?|rapprochements?|analogies?|hypoth[eè]ses?|remarques?) de claude"


def sans_claude(s):
    """Retire les mentions « lecture de Claude », « rapprochement de Claude » (une relation écrite est toujours une
    lecture), en ne touchant que leur voisinage immédiat."""
    s = re.sub(r"(?i)[^\S\n]*\(" + M + r"\)", "", s)
    s = re.sub(r"(?i)\(" + M + r"[^\S\n]*[,;:][^\S\n]*", "(", s)
    s = re.sub(r"(?i)[^\S\n]*[;,][^\S\n]*" + M + r"(?=[^\S\n]*[.)\n])", "", s)
    s = re.sub(r"(?i)(^|- |[.:] )" + M + r"[^\S\n]*[,;:]?[^\S\n]*([a-zà-ÿ]?)",
               lambda m: m[1] + m[2].upper(), s, flags=re.M)
    s = re.sub(r"(?i)" + M + r"[^\S\n]*[,;:]?[^\S\n]*", "", s)
    s = re.sub(r"connaissances de Claude", "connaissances générales", s)
    return re.sub(r"(?i)(?:\(|, )?claude's (?:reading|analogy|suggestion|own reading)\)?", "", s)


def relation_en_clair(rel, kind="concept"):
    """« pose », « Nuance (lecture de Claude) » deviennent « ce texte définit le concept », « ce texte nuance la thèse
    (lecture de Claude) » ; une phrase reste telle quelle."""
    r = re.sub(r"\s+", " ", str(rel or "")).strip().rstrip(" .;")
    r = sans_claude(r)
    m = re.match(r"^([^\W\d_]+(?: (?:et|and) [^\W\d_]+)*)( en partie| in part)?\s*(\(.*\))?$", r)
    if not m:
        return r
    mots, partie, note = re.split(r" et | and ", m[1].lower()), (" in part" if m[2] else ""), (" " + m[3]) if m[3] else ""
    mots = [x for x in mots if x not in ("pose", "poses")]   # « pose » ne dit rien de ce que le texte fait du concept
    if not mots:
        return m[3][1:-1].strip() if m[3] else ""     # reste la précision entre parenthèses, s'il y en a une
    objet = "the concept" if kind == "concept" else "the thesis"
    if mots in (["voisin"], ["voisine"], ["close"]):
        return f"this text is close to {objet}{note}"
    vs = [RELATIONS.get(x) for x in mots]
    return f"this text {'partly ' if partie else ''}{' and '.join(vs)} {objet}{note}" if all(vs) else r


PRONOMS = {"appuie": "supports it", "nuance": "qualifies it", "contredit": "contradicts it", "prolonge": "extends it",
           "precede": "precedes it", "précède": "precedes it", "precise": "refines it", "précise": "refines it",
           "applique": "applies it", "cite": "cites it", "reprend": "takes it up", "illustre": "illustrates it",
           "instancie": "illustrates it", "discute": "discusses it", "soutient": "supports it", "complete": "complements it",
           "complète": "complements it", "corrige": "corrects it", "critique": "criticizes it"}
PRONOMS.update({"supports": "supports it", "qualifies": "qualifies it", "contradicts": "contradicts it", "extends": "extends it",
                "precedes": "precedes it", "refines": "refines it", "applies": "applies it", "cites": "cites it",
                "illustrates": "illustrates it", "discusses": "discusses it", "complements": "complements it",
                "corrects": "corrects it", "criticizes": "criticizes it"})


def relation_document(rel):
    """Relation d'un document vers un autre document lié : « Appuie et nuance (lecture de Claude) » devient
    « ce texte l'appuie et le nuance (lecture de Claude) » ; une phrase reste telle quelle (majuscule initiale)."""
    r = re.sub(r"\s+", " ", str(rel or "")).strip().rstrip(" .;")
    r = sans_claude(r)
    m = re.match(r"^([^\W\d_]+(?: (?:et|and) [^\W\d_]+)*)( en partie| in part)?\s*(\(.*\))?$", r)
    if m:
        vs = [PRONOMS.get(x) for x in re.split(r" et | and ", m[1].lower())]
        if all(vs):
            return f"this text {' and '.join(vs)}{' in part' if m[2] else ''}" + (f" {m[3]}" if m[3] else "")
    return r[:1].upper() + r[1:]


def cite(pas):
    """« passage, p. 90 » devient « « passage », p. 90 » ; un passage déjà entre guillemets reste tel quel."""
    pas = re.sub(r"\s+", " ", str(pas or "")).strip().rstrip(" .;")
    if pas[:1] in "«“\"" :
        return pas
    m = re.match(r"^(.*?),\s*((?:p|pp)\.\s*(?:PDF\s*)?[\divxlc][\w\-–, ]*|§\s*[\d.]+)$", pas)
    return f"“{m[1].strip()}”, {m[2]}" if m else pas


def relier(chemin):
    """Pose d'un coup les liens forts dans les deux sens, d'après une liste JSON :
    [{"fiche": "...", "concept": "...", "relation": "phrase", "pourquoi": "passage, page"}]"""
    faits, refus = 0, []
    titre = lambda p: (re.search(r'^title:\s*"?([^"\n]+)', texte_de(p), re.M) or [0, p.stem])[1].strip()
    for x in json.loads(Path(chemin).read_text(encoding="utf-8")):
        nom = x.get("concept") or ""
        f, c = W / "sources" / f"{x.get('fiche')}.md", W / "concepts" / f"{nom}.md"
        if not (f.is_file() and c.is_file() and x.get("relation") and x.get("pourquoi")):
            refus.append(f"{x.get('fiche')} / {nom}: page missing, or relation or reason missing")
            continue
        tf, tc = texte_de(f), texte_de(c)
        pas = cite(x["pourquoi"])
        if f"../concepts/{c.name})" not in sec(tf, "Theses") + sec(tf, "Concepts"):   # un renvoi ailleurs ne compte pas
            rel = relation_en_clair(x["relation"], entete(tc, "kind"))
            f.write_text(section(tf, "Theses" if entete(tc, "kind") == "thesis" else "Concepts", f"- [{titre(c)}](../concepts/{c.name}) : " + (f"{rel}. " if rel else "") + pas), encoding="utf-8")
        # une ligne écrite à la main sous ## Sources, sans passage cité, est remplacée par celle du programme
        sans_passage = [l for l in sec(tc, "Sources").splitlines() if f"../sources/{f.name})" in l and "“" not in l]
        if sans_passage:
            tc = "\n".join(l for l in tc.splitlines() if l not in sans_passage) + "\n"
            c.write_text(tc, encoding="utf-8")
        if f"../sources/{f.name})" not in sec(tc, "Sources"):     # le renvoi de page de Definition ne compte pas
            rc = relation_en_clair(x["relation"], entete(tc, "kind"))
            c.write_text(section(tc, "Sources", f"- [{titre(f)}](../sources/{f.name})" + (f" — {rc}" if rc else "") + f" : {pas}"), encoding="utf-8")
        faits += 1
    print(f"{faits} link(s) written both ways" + ("\nRefused:\n  " + "\n  ".join(refus) if refus else ""))


def main():
    a = sys.argv[1:]
    if not a:
        print(__doc__)
        return
    if a[0] == "hook":
        try:
            hook()
        except SystemExit:
            raise
        except Exception as err:  # un contrôle en panne ne bloque pas le travail, mais se voit
            print(json.dumps({"systemMessage": f"Babel: ingestion control failed: {err}"}))
        return
    if a[0] == "installer":
        return installer()
    if a[0] == "finir":
        return finir(a[1] if len(a) > 1 else None)
    if a[0] == "relier":
        if len(a) < 2:
            sys.exit("usage : ingerer.py relier Babel/journal/ingestion/liens.json")
        return relier(RACINE / a[1])
    if a[0] == "retours" and len(a) > 1:
        return actualiser_retours(Path(a[1]).stem)
    if a[0] not in ("debut", "chercher", "etat", "fin", "suspendre", "abandon"):
        sys.exit(f"commande inconnue : {a[0]}\n\n{__doc__}")
    if len(a) < 2:
        sys.exit(f"usage : ingerer.py {a[0]} nom-de-la-fiche" + (" chemin-du-texte" if a[0] == "debut" else "")
                 + (' "idée" …' if a[0] == "chercher" else ""))
    par_la_file = "--file" in a                  # ouverte par outils/file.py
    a = [x for x in a if x not in ("--seul", "--file")]
    cmd, slug = a[0], Path(a[1]).stem
    dossier = D / f"{slug}.json"
    s = charger(dossier, {})
    if cmd == "debut":
        if s.get("statut") == "suspendue":
            s["statut"] = "ouverte"
            ecrire(dossier, s)
            return print(f"Ingestion resumed: {slug}")
        if len(a) < 3:
            sys.exit("usage : ingerer.py debut nom-de-la-fiche Babel/textes/…")
        if not (RACINE / a[2]).is_file():
            sys.exit(f"text not found (path from the root folder): {a[2]}")
        if not (W / "carte.md").exists():
            outil("controler.py")
        mots = [x for x in slug.split("-") if len(x) > 3 and not x.isdigit()]
        proches = [p.stem for d in ("sources", "concepts") for p in (W / d).glob("*.md")
                   if p.stem != slug and sum(m in p.stem for m in mots) >= 2][:8]
        une_a_la_fois(slug)
        ecrire(dossier, {"slug": slug, "texte": a[2], "statut": "ouverte", "proches": proches,
                         "concepts_avant": [p.stem for p in (W / "concepts").glob("*.md")], **({"file": True} if par_la_file else {})})
        (D / f"{slug}.traces.jsonl").unlink(missing_ok=True)
        print(f"Ingestion opened: {slug}\nClose by name: {', '.join(proches) or 'none'}\n"
              f"Notes de l'étape 6, à écrire avant d'ouvrir la carte : {D.relative_to(RACINE)}/{slug}.notes.md")
    elif not s:
        sys.exit(f"no ingestion named {slug}")
    elif cmd == "chercher":
        if len(a) < 3:
            sys.exit(f'usage : ingerer.py chercher {slug} "idée" ["idée" …]')
        r = outil("chercher.py", *a[2:], "--sauf", slug, Path(s["texte"]).name.removesuffix(".txt"))
        print(r.stdout or r.stderr)
        if r.returncode == 0:
            noter(slug, outil="recherche", idees=a[2:])
    elif cmd == "etat":
        print(rapport(slug)[0])
    elif cmd == "fin":
        finir(slug)
    elif cmd in ("suspendre", "abandon"):
        s.update(statut="suspendue" if cmd == "suspendre" else "abandonnee", raison=" ".join(a[2:]))
        ecrire(dossier, s)
        print(f"{s['statut'].upper()}: {slug}. Tell the person. {s['raison']}")


if __name__ == "__main__":
    main()
~~~~

### `outils/file.py`: the background ingestion queue

~~~~python
#!/usr/bin/env python3
"""La file d'ingestion : plusieurs documents, traités l'un après l'autre, en arrière-plan. Depuis le dossier racine :

  Babel/.venv/bin/python Babel/outils/file.py ajouter CHEMIN [CHEMIN …]   met des documents dans la file et la
                     lance en arrière-plan si elle ne tourne pas ; rend la main aussitôt. CHEMIN : un fichier de
                     Babel/sources/ (« Babel/sources/autres/x.pdf » ou « sources/autres/x.pdf »), un dossier de
                     sources/, ou le mot « nouveaux » (les documents sans fiche, d'après journal/a_ficher.txt).
                     --consigne "…" (facultatif) : une consigne propre à ces documents, transmise à leur agent.
  Babel/.venv/bin/python Babel/outils/file.py etat       où en est-on : document en cours, faits, en attente, coût
  Babel/.venv/bin/python Babel/outils/file.py suivre     attend la fin de la file en écrivant une ligne par document
                     clos, puis le compte rendu (à lancer en arrière-plan par Claude, pour être prévenu)
  Babel/.venv/bin/python Babel/outils/file.py lecteur [sonnet|opus]   le modèle qui lit et écrit les fiches (sonnet par
                     défaut ; opus : environ deux fois plus cher) ; le choix reste jusqu'au suivant
  Babel/.venv/bin/python Babel/outils/file.py arreter    arrête la file après le document en cours

Pour chaque document, sans rien demander à personne :
  1. préparation sans agent : texte extrait (extraire.py), nom de la fiche, ouverture de l'ingestion ;
  2. un agent neuf (claude-sonnet-5-5, ou le lecteur choisi) lit, croise et écrit, en suivant Babel/seul.md ; « ingerer.py finir » clôt ;
  3. une fois le document clos (aucune ingestion ouverte) : relecture indépendante (outils/relire.py, Opus sans
     outils), puis, s'il y a des fautes, correction par un agent neuf (Babel/corriger.md) ;
  4. une ligne dans journal/file/avis.md ; à la fin de la file, un compte rendu dans journal/file/.
Un document que Babel ne sait pas lire (PowerPoint, Pages, ancien Word, scan, image sans description…) n'entre pas dans
la file : il est signalé aussitôt, avec le geste à faire, et listé dans journal/a_convertir.md. Un document fautif
(autre texte que celui annoncé) est mis de côté avec sa raison dans Babel/ecartes.md, et la file continue. Une ingestion que l'agent n'a pas pu clore est suspendue, avec la raison."""
import json, os, re, shutil, subprocess, sys, time, unicodedata
from pathlib import Path

from commun import IMAGES, PAQUETS, SONS, documents, obstacle

BABEL = Path(__file__).resolve().parent.parent
RACINE = BABEL.parent
F = BABEL / "journal" / "file"
ETAT = F / "file.json"
AVIS = F / "avis.md"
PID = F / "pid"
STOP = F / "arreter"
PY = sys.executable
LECTEURS = {"sonnet": "claude-sonnet-5-5", "opus": "claude-opus-5-5"}
LECTEUR = F / "lecteur.txt"     # le choix de la personne ; absent : sonnet
MODELE_CORRECTION = "claude-sonnet-5-5"
OUTILS_AGENT = ["Read", "Write", "Edit", "Grep", "Glob", f"Bash({BABEL.name}/.venv/bin/python {BABEL.name}/outils/*)"]
DUREE_MAX = 45 * 60            # secondes par agent


def lecteur():
    choix = LECTEUR.read_text(encoding="utf-8").strip() if LECTEUR.exists() else ""
    return choix if choix in LECTEURS else "sonnet"


def charger():
    try:
        return json.loads(ETAT.read_text(encoding="utf-8"))
    except Exception:
        return {"documents": []}


def sauver(e):
    F.mkdir(parents=True, exist_ok=True)
    tmp = ETAT.with_suffix(".tmp")
    tmp.write_text(json.dumps(e, ensure_ascii=False, indent=1), encoding="utf-8")
    tmp.replace(ETAT)


def maintenant():
    return time.strftime("%Y-%m-%d %H:%M")


def dire(ligne):
    """Une ligne d'avis : écrite dans journal/file/avis.md et sur la sortie."""
    F.mkdir(parents=True, exist_ok=True)
    with AVIS.open("a", encoding="utf-8") as f:
        f.write(f"- {maintenant()} {ligne}\n")
    print(ligne, flush=True)


def tourne():
    """La file tourne-t-elle déjà (processus vivant) ?"""
    try:
        pid = int(PID.read_text())
        os.kill(pid, 0)
        return pid
    except Exception:
        return 0


def outil(nom, *args, env=None):
    return subprocess.run([PY, str(BABEL / "outils" / nom), *args], capture_output=True, text=True, cwd=RACINE, env=env)


def statut(nom):
    try:
        return json.loads((BABEL / "journal" / "ingestion" / f"{nom}.json").read_text(encoding="utf-8")).get("statut")
    except Exception:
        return None


# ---------------------------------------------------------------- noms ---------------------------------------

VIDES = {"the", "a", "an", "of", "and", "in", "on", "for", "to", "as", "is", "are", "was", "be", "there", "it", "its", "this",
         "that", "what", "how", "why", "at", "by", "or", "de", "la", "le", "les", "des", "du", "et", "l", "d", "un", "une",
         "vers", "from", "with", "est", "il", "y"}


def ascii_bas(s):
    return unicodedata.normalize("NFKD", s).encode("ascii", "ignore").decode().lower()


def nom_de(fichier):
    """« 1971 - Dennett - Intentional Systems.pdf » devient « 1971-dennett-intentional-systems »."""
    fichier = Path(fichier).stem if Path(fichier).suffix.lower() in IMAGES | SONS else fichier
    f = re.sub(r"(\.ocr)?\.(pdf|txt|md|epub|docx?|odt|html?|rtf)$", "", fichier, flags=re.I)
    f = re.sub(r"\[[^\]]*\]|\([^)]*\)", "", f)
    p = [x.strip() for x in f.split(" - ")]
    an = p[0][:4] if p and p[0][:4].isdigit() else ""
    aut = (p[1].replace(" and ", " ").split() or [""])[0] if len(p) > 2 else ""
    tit = p[-1] if len(p) > 1 else f
    mots = [m for m in re.split(r"[^\w]+", ascii_bas(tit).replace("_", " ")) if m and m not in VIDES]
    return re.sub(r"-+", "-", "-".join(x for x in [an, ascii_bas(aut)] + mots[:3] if x)).strip("-") or "document"


def deja_fiche(rel):
    """Une fiche décrit-elle déjà ce fichier (champ files ou texts) ?"""
    for p in (BABEL / "wiki" / "sources").glob("*.md"):
        t = p.read_text(encoding="utf-8", errors="replace")
        if f'"{rel}"' in t.split("\n---", 1)[0]:
            return p.stem
    return None


def texte_de(rel):
    """Chemin (depuis la racine) du texte lu pour un fichier de sources/ ; None s'il manque."""
    src = BABEL / rel
    if src.suffix.lower() in (".md", ".txt"):
        return f"{BABEL.name}/{rel}"
    if src.with_name(src.name + ".md").is_file():       # image, son, film : sa description ou sa transcription
        return f"{BABEL.name}/{rel}.md"
    t = BABEL / "textes" / Path(rel).relative_to("sources").parent / (src.name + ".txt")
    if not t.is_file():
        outil("extraire.py")
    return f"{BABEL.name}/{t.relative_to(BABEL)}" if t.is_file() else None


def ecarter(rel, raison):
    liste = BABEL / "ecartes.md"
    t = liste.read_text(encoding="utf-8") if liste.exists() else "# Fichiers écartés\n"
    if f"- {rel} — " not in t:
        liste.write_text(t.rstrip("\n") + f"\n- {rel} — {raison}\n", encoding="utf-8")


# ---------------------------------------------------------------- agents -------------------------------------

def agent(message, modele, role, nom):
    """Lance un agent neuf (claude -p), avec les seuls outils de Babel ; rend (résultat, coût, secondes)."""
    env = {k: v for k, v in os.environ.items() if k not in ("CLAUDECODE", "CLAUDE_CODE_ENTRYPOINT")}
    env.update(BABEL_ROLE=role, BABEL_NOM=nom)
    (F / "agents").mkdir(parents=True, exist_ok=True)
    sortie = F / "agents" / f"{role}-{nom}-{time.strftime('%Y%m%d-%H%M%S')}.json"
    t = time.time()
    try:
        r = subprocess.run([shutil.which("claude") or "claude", "-p", message, "--model", modele, "--output-format", "json",
                            "--no-session-persistence", "--setting-sources", "project,local", "--permission-mode", "acceptEdits",
                            "--allowedTools", *OUTILS_AGENT],
                           stdin=subprocess.DEVNULL, capture_output=True, text=True, cwd=RACINE, env=env, timeout=DUREE_MAX)
        j = json.loads(r.stdout)
    except subprocess.TimeoutExpired:
        j = {"result": f"arrêté au bout de {DUREE_MAX // 60} minutes", "is_error": True}
    except (ValueError, OSError) as e:
        j = {"result": f"agent illisible : {str(e)[:200]}", "is_error": True}
    j["secondes"] = round(time.time() - t)
    sortie.write_text(json.dumps(j, ensure_ascii=False, indent=1), encoding="utf-8")
    return str(j.get("result") or "").strip(), float(j.get("total_cost_usd") or 0), j["secondes"]


def relire_et_corriger(d):
    """Après la clôture : relecture indépendante, puis correction des fautes. Jamais pendant une ingestion ouverte."""
    nom = d["nom"]
    ouvertes = [p.stem for p in (BABEL / "journal" / "ingestion").glob("*.json") if statut(p.stem) == "ouverte"]
    if ouvertes:
        d["relecture"] = "reportée : ingestion ouverte (" + ", ".join(ouvertes) + ")"
        return
    r = outil("relire.py", nom)
    rap = BABEL / "journal" / "relecture" / f"{nom}.json"
    try:
        res = json.loads(rap.read_text(encoding="utf-8"))
    except Exception:
        res = {"erreur": (r.stderr or r.stdout)[-300:]}
    d["cout"] = round(d.get("cout", 0) + float(res.get("cout_usd") or 0), 2)
    if res.get("erreur") or res.get("erreur_appel"):
        d["relecture"] = "illisible : " + str(res.get("erreur") or res.get("erreur_appel"))[:200]
        return
    fautes = len(res.get("fautes") or [])
    d["relecture"] = f"{fautes} faute(s), {len(res.get('doutes') or [])} doute(s)"
    if fautes:
        rep, cout, sec = agent(f"babel: corrige les fautes de fidélité de {nom} : suis {BABEL.name}/corriger.md (NOM = {nom}).",
                               MODELE_CORRECTION, "correction", nom)
        d["cout"] = round(d.get("cout", 0) + cout, 2)
        lignes = [l.strip(" -*") for l in rep.splitlines() if re.search(r"corrig|écart|correct|reject", l, re.I)]
        d["correction"] = (lignes[-1] if lignes else " ".join(rep.split())[-200:] or "pas de réponse")[:300]
        r = outil("ingerer.py", "retours", nom)       # la correction a pu changer une phrase de ## Links
        if r.returncode or "To check" in r.stdout:
            d["correction"] += " ; liens retour à vérifier : " + (r.stderr or r.stdout).strip()[-200:]
    outil("indexer.py")
    outil("controler.py")


def traiter(d):
    rel, debut = d["fichier"], time.time()
    if not (BABEL / rel).exists():
        d.update(statut="écarté", raison="fichier introuvable")
        return
    deja = deja_fiche(rel)
    if deja:
        d.update(statut="déjà fiché", nom=deja)
        return
    texte = texte_de(rel)
    raison = obstacle(BABEL / rel) or ("" if texte else "aucun texte extrait")
    if raison:                                    # rien dans ecartes.md : le document redevient nouveau une fois converti
        d.update(statut="à convertir", raison=raison)
        return
    if len((RACINE / texte).read_text(encoding="utf-8", errors="replace").split()) < 50:
        d.update(statut="écarté", raison="moins de 50 mots : à ficher avec la personne, ou à laisser de côté")
        ecarter(rel, d["raison"])
        return
    nom = d.get("nom") or nom_de(Path(rel).name)
    if (BABEL / "wiki" / "sources" / f"{nom}.md").exists() and statut(nom) != "ouverte":
        k = 2
        while (BABEL / "wiki" / "sources" / f"{nom}-{k}.md").exists():
            k += 1
        nom = f"{nom}-{k}"
    d["nom"] = nom
    if statut(nom) != "ouverte":
        for essai in range(120):                  # une autre ingestion ouverte : attendre (une seule à la fois)
            r = outil("ingerer.py", "debut", nom, texte, "--file")
            if r.returncode == 0:
                break
            time.sleep(30)
        else:
            d.update(statut="en attente", raison="une autre ingestion est restée ouverte")
            return
    rep, cout, sec = agent(f"babel: document seul. NOM = {nom} ; texte = {texte}. Suis {BABEL.name}/seul.md. Premier tour : "
                           f"lis ensemble, en parallèle, {BABEL.name}/CLAUDE.md, {BABEL.name}/seul.md et le texte en entier."
                           + (f" Consigne propre à ce document : {d['consigne']}" if d.get("consigne") else ""),
                           LECTEURS[lecteur()], "ingestion", nom)
    d.update(lecteur=lecteur(), cout=round(cout, 2), agent_s=sec, reponse=rep[-300:])
    st = statut(nom)
    if st == "ouverte":                           # l'agent s'est arrêté avant la fin : le programme tente de clore
        outil("ingerer.py", "finir", nom)
        st = statut(nom)
    if st == "ouverte":
        manque = outil("ingerer.py", "etat", nom).stdout
        manque = "; ".join(l.strip() for l in manque.splitlines() if " NO " in l)[:300]
        outil("ingerer.py", "suspendre", nom, f"inachevée : {manque}")
        d.update(statut="suspendu", raison=f"ingestion inachevée : {manque}")
    elif st == "abandonnee":
        raison = (json.loads((BABEL / "journal" / "ingestion" / f"{nom}.json").read_text(encoding="utf-8")).get("raison")
                  or rep[-200:] or "abandon")
        ecarter(rel, raison)
        d.update(statut="écarté", raison=raison)
    elif st == "close":
        d["statut"] = "clos"
        relire_et_corriger(d)
    else:
        d.update(statut="erreur", raison=rep[-200:])
    d["duree_s"] = round(time.time() - debut)


def avis(d):
    if d["statut"] == "clos":
        crees = re.search(r"Concept or thesis pages created: (.*)", lire_log(d["nom"]))
        return (f"{d['nom']} : clos ; créés : {crees[1] if crees else '?'} ; relecture : {d.get('relecture', '?')}"
                + (f" ; correction : {d['correction']}" if d.get("correction") else "")
                + f" ; {d.get('duree_s', 0) // 60} min, {d.get('cout', 0):.2f} $")
    return f"{d.get('nom') or d['fichier']} : {d['statut']}" + (f" — {d['raison']}" if d.get("raison") else "")


def lire_log(nom):
    lg = (BABEL / "wiki" / "log.md").read_text(encoding="utf-8", errors="replace") if (BABEL / "wiki" / "log.md").exists() else ""
    i = lg.rfind(f"## {nom} — ")
    return lg[i:i + 2000] if i >= 0 else ""


def tourner():
    if tourne() and tourne() != os.getpid():
        return
    F.mkdir(parents=True, exist_ok=True)
    PID.write_text(str(os.getpid()))
    STOP.unlink(missing_ok=True)
    debut, faits = time.time(), []
    try:
        while True:
            e = charger()
            attente = [d for d in e["documents"] if d["statut"] == "attente"]
            if not attente or STOP.exists():
                break
            d = attente[0]
            d.update(statut="en cours", debut=maintenant())
            sauver(e)
            traiter(d)
            e = charger()                         # la file a pu grandir pendant ce temps : ne garder que ce document
            e["documents"] = [d if x["fichier"] == d["fichier"] and x["statut"] in ("attente", "en cours") else x
                              for x in e["documents"]]
            sauver(e)
            faits.append(d)
            dire(avis(d))
        compte_rendu(faits, time.time() - debut)
    finally:
        PID.unlink(missing_ok=True)


def compte_rendu(faits, duree):
    if not faits:
        return
    clos = [d for d in faits if d["statut"] == "clos"]
    autres = [d for d in faits if d["statut"] != "clos"]
    cout = sum(d.get("cout", 0) for d in faits)
    controle = outil("controler.py").stdout.strip().splitlines()
    lignes = [f"# File d'ingestion — {maintenant()}", "",
              f"{len(faits)} document(s) traité(s) en {round(duree / 60)} min, {cout:.2f} $ : {len(clos)} clos, {len(autres)} non clos.", ""]
    lignes += ["## Clos"] + [f"- {avis(d)}" for d in clos] + [""]
    if autres:
        lignes += ["## Non clos (raison)"] + [f"- {avis(d)}" for d in autres] + [""]
    attente = BABEL / "journal" / "a_convertir.md"
    if attente.exists() and attente.read_text(encoding="utf-8").strip():
        lignes += ["## Documents que Babel ne sait pas lire : les signaler, avec le geste à faire",
                   *attente.read_text(encoding="utf-8").splitlines(), ""]
    lignes += ["## Contrôle", *[f"    {l}" for l in controle], ""]
    lignes += ["Relectures : Babel/journal/relecture/ ; ce qui reste à trancher : les « doutes » des relectures, "
               "les points « to check » de wiki/log.md, Babel/ecartes.md, Babel/a_trouver.md."]
    p = F / f"compte_rendu-{time.strftime('%Y-%m-%d-%Hh%M')}.md"
    p.write_text("\n".join(lignes) + "\n", encoding="utf-8")
    dire(f"File terminée : {len(clos)} clos, {len(autres)} non clos, {cout:.2f} $ — compte rendu : {p.relative_to(RACINE)}")


def a_ajouter(args):
    out = []
    for a in args:
        if a == "nouveaux":
            outil("extraire.py")
            outil("controler.py")
            liste = (BABEL / "journal" / "a_ficher.txt").read_text(encoding="utf-8").split("\n")
            out += sorted((x for x in liste if x.strip()), key=lambda x: (not x.startswith("sources/moi"), x))
            continue
        a = a.removeprefix(f"{BABEL.name}/")
        p = BABEL / a
        if p.is_dir() and p.suffix.lower() not in PAQUETS:
            out += sorted(str(x.relative_to(BABEL)) for x in documents(p))
        elif p.exists():
            out.append(a)
        else:
            print(f"introuvable : {a}")
    return [x for x in out if x.startswith("sources/")]


def etat():
    e = charger()
    docs = e["documents"]
    cours = [d for d in docs if d["statut"] == "en cours"]
    att = [d for d in docs if d["statut"] == "attente"]
    fin = [d for d in docs if d["statut"] not in ("attente", "en cours")]
    print(("La file tourne." if tourne() else "La file ne tourne pas.")
          + f" Faits : {len(fin)} ; en cours : {len(cours)} ; en attente : {len(att)} ; coût : {sum(d.get('cout', 0) for d in docs):.2f} $")
    for d in cours:
        print(f"  en cours depuis {d.get('debut')} : {d['fichier']}")
    for d in att[:20]:
        print(f"  en attente : {d['fichier']}")
    if AVIS.exists():
        print("Derniers avis :\n" + "\n".join(AVIS.read_text(encoding="utf-8").splitlines()[-10:]))


def suivre():
    vus = len(AVIS.read_text(encoding="utf-8").splitlines()) if AVIS.exists() else 0
    while True:
        lignes = AVIS.read_text(encoding="utf-8").splitlines() if AVIS.exists() else []
        for l in lignes[vus:]:
            print(l, flush=True)
        vus = len(lignes)
        if not tourne():
            break
        time.sleep(20)


def main():
    a = sys.argv[1:]
    if not a or a[0] not in ("ajouter", "etat", "suivre", "lecteur", "arreter", "tourner"):
        sys.exit(__doc__)
    if a[0] == "etat":
        return etat()
    if a[0] == "suivre":
        return suivre()
    if a[0] == "lecteur":
        if len(a) > 1:
            if a[1] not in LECTEURS:
                sys.exit("lecteur : sonnet ou opus")
            F.mkdir(parents=True, exist_ok=True)
            LECTEUR.write_text(a[1], encoding="utf-8")
        return print(f"Lecteur : {lecteur()} ({LECTEURS[lecteur()]}), à partir du prochain document.")
    if a[0] == "arreter":
        F.mkdir(parents=True, exist_ok=True)
        STOP.write_text(maintenant())
        return print("La file s'arrêtera après le document en cours.")
    if a[0] == "tourner":
        return tourner()
    if not shutil.which("claude"):
        sys.exit("La commande « claude » (Claude Code en ligne de commande) est introuvable : la file ne peut pas lancer "
                 "ses agents. L'installer (guide, partie 6.1), puis recommencer.")
    consigne = ""
    if "--consigne" in a:
        i = a.index("--consigne")
        if i + 1 >= len(a):
            sys.exit("--consigne attend un texte entre guillemets")
        consigne = a[i + 1].strip()
        del a[i:i + 2]
    e = charger()
    connus ={d["fichier"] for d in e["documents"] if d["statut"] in ("attente", "en cours", "clos", "déjà fiché")}
    neufs = [x for x in dict.fromkeys(a_ajouter(a[1:])) if x not in connus]
    outil("extraire.py")
    bloques = {x: o for x in neufs if (o := obstacle(BABEL / x))}
    neufs = [x for x in neufs if x not in bloques]
    outil("controler.py")                         # tient journal/a_convertir.md à jour
    attente = BABEL / "journal" / "a_convertir.md"
    signaler = attente.read_text(encoding="utf-8").strip() if "nouveaux" in a else "\n".join(f"- {x} — {o}" for x, o in bloques.items())
    if signaler:
        print("À SIGNALER À LA PERSONNE — documents que Babel ne peut pas lire en l'état (demander un PDF, proposer son aide) :\n" + signaler)
    if not neufs and not tourne():
        return print("Aucun document lisible à ajouter à la file.")
    e["documents"] += [{"fichier": x, "statut": "attente", "ajoute": maintenant(), **({"consigne": consigne} if consigne else {})}
                       for x in neufs]
    sauver(e)
    if not tourne():
        F.mkdir(parents=True, exist_ok=True)
        with (F / "sortie.log").open("a") as log:
            subprocess.Popen([PY, str(Path(__file__).resolve()), "tourner"], cwd=RACINE, stdin=subprocess.DEVNULL,
                             stdout=log, stderr=log, start_new_session=True)
        time.sleep(1)
    print(f"{len(neufs)} document(s) ajouté(s) à la file ; la file tourne en arrière-plan. "
          f"Où en est-on : {BABEL.name}/.venv/bin/python {BABEL.name}/outils/file.py etat")


if __name__ == "__main__":
    main()
~~~~

### `outils/relire.py`: independent review

~~~~python
#!/usr/bin/env python3
"""Relecture indépendante d'un document clos. Depuis le dossier racine :

  Babel/.venv/bin/python Babel/outils/relire.py NOM

Un relecteur (claude-opus-5-5, sans aucun outil) reçoit le texte du document, sa fiche et les fiches de concept
et de thèse créées par son ingestion ; il vérifie l'argument, chaque citation et sa page, les thèses, les concepts,
la clarté. Il ne modifie rien. Sortie : Babel/journal/relecture/NOM.md (sections « Fautes » et « Doutes ») et
NOM.json ; la correction (Babel/corriger.md) part de ce rapport. Lancé par la file (outils/file.py) après la
clôture du document, jamais pendant une ingestion ouverte."""
import json, os, re, subprocess, sys, time
from pathlib import Path

BABEL = Path(__file__).resolve().parent.parent
RACINE = BABEL.parent
W = BABEL / "wiki"
D = BABEL / "journal" / "ingestion"
M = BABEL / "journal" / "relecture"
MODELE = "claude-opus-5-5"
SYSTEME = ("Tu travailles pour Babel, un wiki de recherche personnel. Tu n'as aucun outil : tout ce dont tu as "
           "besoin est dans le message. Tu réponds exactement dans le format demandé, en français.")


def texte_de(p):
    p = Path(p)
    return p.read_text(encoding="utf-8", errors="replace") if p.is_file() else ""


def charger(p, defaut):
    try:
        return json.loads(Path(p).read_text(encoding="utf-8"))
    except Exception:
        return defaut


def liens(t):
    return {Path(x).stem for x in re.findall(r"\]\(([^)#]+\.md)", t)}


def reparer_guillemets(s):
    """Échappe les guillemets droits laissés dans une chaîne JSON (« le "vrai" coupable ») : un guillemet n'est
    structurel que s'il suit { [ , : ou précède : , } ] (espaces mis à part)."""
    out, dans = [], False
    for i, ch in enumerate(s):
        if ch == '"' and (i == 0 or s[i - 1] != "\\"):
            avant = s[:i].rstrip()[-1:] if s[:i].strip() else "{"
            apres = s[i + 1:].lstrip()[:1]
            if not dans and avant in "{[,:":
                dans = True
            elif dans and apres in ":,}]":
                dans = False
            elif dans:
                out.append("\\")
        out.append(ch)
    return "".join(out)


def json_dans(rep):
    m = re.search(r"```(?:json)?\s*(.*?)```", rep, re.S)
    corps = m[1] if m else rep
    m = re.search(r"[\[{].*[\]}]", corps, re.S)
    if not m:
        return None
    try:
        return json.loads(m[0])
    except ValueError:
        return json.loads(reparer_guillemets(m[0]))


def appeler(nom, consigne):
    (M / "appels").mkdir(parents=True, exist_ok=True)
    (M / "appels" / f"{nom}.consigne.txt").write_text(consigne, encoding="utf-8")
    t = time.time()
    env = {k: v for k, v in os.environ.items() if k not in ("CLAUDECODE", "CLAUDE_CODE_ENTRYPOINT")}
    env["BABEL_ROLE"] = "relecture"
    try:
        r = subprocess.run(["claude", "-p", "--model", MODELE, "--tools", "", "--setting-sources", "project,local", "--strict-mcp-config",
                            "--no-session-persistence", "--output-format", "json", "--system-prompt", SYSTEME],
                           input=consigne, capture_output=True, text=True, timeout=1800, cwd=RACINE, env=env)
        j = json.loads(r.stdout)
    except (ValueError, subprocess.TimeoutExpired) as e:
        return {"nom": nom, "erreur": str(e)[:200], "reponse": ""}
    rep = j.get("result", "") or ""
    (M / "appels" / f"{nom}.reponse.txt").write_text(rep, encoding="utf-8")
    u = j.get("usage", {})
    return {"nom": nom, "reponse": rep, "secondes": round(time.time() - t), "cout": j.get("total_cost_usd"),
            "tokens_lus": u.get("input_tokens", 0) + u.get("cache_read_input_tokens", 0) + u.get("cache_creation_input_tokens", 0),
            "tokens_ecrits": u.get("output_tokens", 0)}


def relecture(slug):
    s = charger(D / f"{slug}.json", {})
    fiche = W / "sources" / f"{slug}.md"
    texte = texte_de(RACINE / s.get("texte", "?"))
    if not (fiche.is_file() and texte):
        sys.exit("fiche ou texte introuvable")
    texte = texte if len(texte) < 1_000_000 else texte[:1_000_000] + "\n[… texte coupé]"
    avant = s.get("concepts_avant")                  # liste vide : wiki vide au départ, tout est nouveau
    crees = [p for p in sorted((W / "concepts").glob("*.md")) if avant is not None and p.stem not in set(avant) and slug in liens(texte_de(p))]
    regles = re.search(r"(?ms)^## Concept et thèse\n(.*?)(?=^## )", texte_de(BABEL / "CLAUDE.md"))
    regles2 = re.search(r"(?ms)^## Thèses des documents\n(.*?)(?=^## )", texte_de(BABEL / "CLAUDE.md"))
    consigne = f"""=== DÉFINITIONS (règles du wiki)
{regles[1] if regles else ''}
{regles2[1] if regles2 else ''}

=== TEXTE DU DOCUMENT
{texte}

=== FICHE DU DOCUMENT
{texte_de(fiche)}

=== FICHES DE CONCEPT ET DE THÈSE CRÉÉES PAR CETTE INGESTION ({len(crees)})
""" + "\n\n".join(f"--- {p.stem}\n{texte_de(p)}" for p in crees) + """

=== CONSIGNE
Tu es un relecteur indépendant et sévère. Vérifie, contre le texte du document :
1. l'argument de la fiche est fidèle (rien d'attribué à l'auteur qu'il ne soutient pas ; ce qu'il rapporte d'autrui distingué) ;
2. CHAQUE citation est mot pour mot dans le texte, et sa page est juste ;
3. chaque thèse est une seule proposition que l'on peut nier, et c'est bien une thèse du document ;
4. chaque concept répond à la définition (nom attesté chez l'auteur, sens nouveau, opératoire) et son titre suit la règle des noms ;
5. le titre et le resume de chaque fiche de concept et de thèse sont fidèles : ils ne donnent pas comme position de l'auteur une
   formule qu'il juge trompeuse, une hypothèse qu'il écarte, ou ce qu'il rapporte d'autrui ;
6. tout est clair pour un lecteur qui n'a pas lu le texte : titres, resume, thèses, argument. Est une faute une formule abstraite
   qui condense sans expliquer (« la norme de la croyance tient aux conditions d'application du concept » : quelle norme, quel
   concept ?), un mot technique non expliqué, une phrase qu'il faut relire pour comprendre. Donner la reformulation claire ;
7. sous ## Concepts et ## Theses de la fiche du document, chaque ligne dit ce que le texte affirme du concept ou de la thèse,
   avec le passage qui le dit ; « this text introduces the concept » suivi d'un passage qui se borne à le nommer est une faute ;
   la même exigence vaut pour la ligne qui lui répond sous ## Sources de la fiche de concept ou de thèse ;
8. dans une fiche de concept ou de thèse, un renvoi de page qui ne nomme pas son document (« (p. 89) », « (1971, p. 89) ») est une faute ;
9. une phrase sur la fabrication de la fiche ou sur l'état du wiki (« no thesis card yet », « not in Babel », « attached by the program ») est une faute.
Une faute est certaine (preuve dans le texte) ; un doute ne l'est pas. Réponds par un seul objet JSON :
{"fautes": [{"ou": "section ou fiche", "quoi": "…", "preuve": "passage du texte, page"}], "doutes": [{"ou": "…", "quoi": "…"}], "citations_verifiees": 0}
Dans les valeurs, guillemets typographiques “ ” ou « » seulement, jamais de guillemets droits. Les reformulations
proposées sont en anglais, comme les fiches.
"""
    r = appeler(f"relecture-{slug}", consigne)
    try:
        res = json_dans(r["reponse"]) or {}
    except ValueError:
        res = {"erreur": "réponse illisible"}
    res.update(slug=slug, date=time.strftime("%Y-%m-%d %H:%M"), cout_usd=r.get("cout"), secondes=r.get("secondes"), erreur_appel=r.get("erreur"))
    M.mkdir(parents=True, exist_ok=True)
    (M / f"{slug}.json").write_text(json.dumps(res, ensure_ascii=False, indent=1), encoding="utf-8")
    md = [f"# Relecture de {slug} ({res['date']})", "", f"Coût : {res.get('cout_usd')} $, {res.get('secondes')} s. "
          f"Citations vérifiées : {res.get('citations_verifiees', '?')}.", ""] \
        + ([f"## RELECTURE ILLISIBLE : {res['erreur']} (réponse dans journal/relecture/appels/)", ""] if res.get("erreur") else []) + ["## Fautes"] \
        + [f"- [{x.get('ou')}] {x.get('quoi')} — {x.get('preuve', '')}" for x in res.get("fautes", [])] + ["", "## Doutes"] \
        + [f"- [{x.get('ou')}] {x.get('quoi')}" for x in res.get("doutes", [])]
    (M / f"{slug}.md").write_text("\n".join(md) + "\n", encoding="utf-8")
    print("\n".join(md))


if __name__ == "__main__":
    a = sys.argv[1:]
    if len(a) != 1:
        sys.exit(__doc__)
    relecture(Path(a[0]).stem)
~~~~

### `outils/eprouver.py`: tests the search

~~~~python
#!/usr/bin/env python3
"""Éprouve la recherche : tire des passages au milieu des documents et vérifie que l'index les retrouve.
Usage : python3 outils/eprouver.py [-n 100]   (à lancer après tout changement de réglage)"""
import random, sys
import chromadb
from sentence_transformers import SentenceTransformer
from commun import INDEX, MODELE, tout_lire

n = int(sys.argv[sys.argv.index("-n") + 1]) if "-n" in sys.argv else 100
c = chromadb.PersistentClient(path=str(INDEX)).get_collection("textes", embedding_function=None)
d = tout_lire(c, ["documents", "metadatas"])
rng = random.Random(1)
cas = [(t.split(), m["source"]) for t, m in zip(d["documents"], d["metadatas"]) if len(t.split()) >= 60]
rng.shuffle(cas)
cas = cas[:n]
if not cas:
    sys.exit("Pas encore assez de texte pour un essai.")
modele = SentenceTransformer(MODELE)
modele.max_seq_length = 256
passage = document = 0
for mots, source in cas:
    i = rng.randrange(10, len(mots) - 30)
    question = " ".join(mots[i:i + 25])
    r = c.query(query_embeddings=modele.encode([question], show_progress_bar=False).tolist(), n_results=10, include=["documents", "metadatas"])
    cle = " ".join(mots[i + 8:i + 16])
    passage += any(cle in " ".join(t.split()) for t in r["documents"][0])
    document += any(m["source"] == source for m in r["metadatas"][0])
print(f"{len(cas)} essais : passage retrouvé {100 * passage / len(cas):.0f} %, bon document {100 * document / len(cas):.0f} %")
~~~~
