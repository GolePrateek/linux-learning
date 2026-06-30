# Speaker Notes — Linux Journey: Input, Output & Text-Fu

Audience: Rani, Priya, Pooja  
Language goal: simple English, A1–A2 friendly  
Session length: 15–20 minutes  
Style: hands-on, playful, not a lecture

## Before starting

Open two terminals. Run `tty` in both and note their `/dev/pts/X` values.

Keep the Linux Journey page open. Say clearly that the slides are only a bridge to the Linux Journey lessons, not a replacement.

Good rule for the session: after every command, ask: **Where is the text flowing?**

---

## Slide 1 — How commands listen, speak, and show mistakes

Goal: Set the mood. This is practical and friendly.

Say:
- Today we are connecting Command Line to Text-Fu.
- We will not memorise many commands.
- We will understand one simple idea: text goes in, text comes out.
- Then Text-Fu will feel easier.

Ask:
- When we type a command, what do we usually see after that?

Timing: 1 minute

---

## Slide 2 — We are not memorising commands

Goal: Connect to Justuju learning culture.

Say:
- At Justuju, we want strong basics.
- A command is not just a word to remember.
- A command is a small tool.
- If we understand how tools work, we can use new tools more easily.

Keep it short. This slide is for motivation only.

Timing: 1 minute

---

## Slide 3 — We are here

Goal: Tie directly to Linux Journey.

Say:
- We already did Introduction and Command Line.
- We opened terminal and typed commands.
- Now Linux Journey moves to Text-Fu.
- Text-Fu means working with text better.

Possible simple explanation:
- “Fu” here means skill. So Text-Fu means text skill.

Timing: 1–2 minutes

---

## Slide 4 — A command is a small worker

Goal: Build the mental model.

Say:
- Think of each command as a small worker.
- We give it something.
- It does work.
- It gives something back.
- Sometimes it gives an error.

Demo:
```bash
echo hello
```

Ask:
- What did we give?
- What came back?

Timing: 2 minutes

---

## Slide 5 — stdin, stdout, stderr

Goal: Introduce the three words gently.

Say:
- stdin means standard input. Simple word: input.
- stdout means standard output. Simple word: normal output.
- stderr means standard error. Simple word: error output.
- Same program can have normal output and error output.

Use body analogy:
- stdin is like ears.
- stdout is like mouth.
- stderr is like warning voice.

Avoid deep details here. Do not explain file descriptor numbers yet unless someone asks.

Timing: 2 minutes

---

## Slide 6 — Same terminal, different output

Goal: Make stdout/stderr visible through examples.

Say:
- `echo hello` gives normal output.
- `ls` also gives normal output.
- `ls missingfile` gives error output.
- It appears in the same terminal, but Linux treats it as a different path.

Demo:
```bash
echo hello
ls
ls missingfile
```

Ask:
- Which command worked?
- Which command showed an error?

Backup explanation:
- Same screen does not always mean same path.
- stdout and stderr can both appear on the same terminal.

Timing: 2 minutes

---

## Slide 7 — A command has small parts

Goal: Tie concept to syntax.

Say:
- Most commands have a name and extra words.
- `echo` is the command name.
- `hello` is the text we give to echo.
- `>` sends normal output to a file.

Demo:
```bash
echo hello > file.txt
cat file.txt
```

Ask:
- Why did `hello` not show immediately on screen?
- Where did it go?

Expected answer:
- It went to the file.

Timing: 2 minutes

---

## Slide 8 — Make two terminals talk

Goal: Fun demo. Make streams feel real.

Before demo:
- In Terminal A, run `tty`.
- In Terminal B, run `tty`.
- Use Terminal B’s path in Terminal A.

Demo in Terminal A:
```bash
echo "Hello team" > /dev/pts/X
```

Say:
- We sent stdout to another terminal.
- Terminal is also file-like.
- Linux lets us connect text paths.

Important clarification:
- This prints text in the other terminal.
- It does not type a command for the other person.
- It is just output, not keyboard input.

Timing: 3 minutes

---

## Slide 9 — One command can feed another

Goal: Bridge to pipe.

Say:
- Pipe means send output from one command into another command.
- stdout from the first command becomes stdin for the next command.

Demo:
```bash
printf "mango\napple\nbanana\n" | sort
```

Ask:
- What did `printf` produce?
- What did `sort` do?
- Where did the sorted result go?

Expected answer:
- `printf` produced text.
- `sort` sorted the lines.
- Result went to screen.

Timing: 2 minutes

---

## Slide 10 — Now Text-Fu makes sense

Goal: Connect the mental model to the upcoming lessons.

Say:
- Linux gives us a lot of text.
- Text-Fu commands help us handle that text.
- `head` means see first lines.
- `tail` means see last lines.
- `sort` means arrange lines.
- `grep` means find matching text.

Mini example if time:
```bash
printf "mango\napple\nbanana\n" | grep apple
```

Timing: 2 minutes

---

## Slide 11 — Mini practice

Goal: Move from watching to doing.

Ask everyone to try:

```bash
cat
```
Type two lines, then press `Ctrl+D`.

Then:
```bash
ls missingfile 2> error.txt
cat error.txt
```

Then:
```bash
printf "c\nb\na\n" | sort
```

For every command, ask:
- Where was stdin?
- Where was stdout?
- Was there stderr?

Timing: 4–6 minutes depending on available time

---

## Slide 12 — Takeaway

Goal: Close with one clear memory.

Say:
- Commands are not magic.
- They read text.
- They write text.
- Errors have a separate path.
- We can connect commands together.
- That is why Text-Fu is powerful.

Final line:
- Next time we use a command, ask: “Where is the text flowing?”

Timing: 1 minute

---

# Optional deeper answers if someone asks

## Are stdin, stdout, stderr shared?
No. Each process gets its own file descriptors. But many processes may point to the same terminal.

Simple explanation:
- Rani and Priya can both have a notebook named “math notebook.”
- The name is same, but each person has their own notebook.

## Why do stdout and stderr both show on screen?
Because both are connected to the same terminal by default.

Simple explanation:
- Two roads can end at the same place.
- That does not mean they are the same road.

## What are 0, 1, 2?
Linux also calls them numbers:
- 0 = stdin
- 1 = stdout
- 2 = stderr

Keep this as an extra, not main teaching content.

## Why does writing to `/dev/pts/X` not run a command there?
Because we are writing output to the terminal display. We are not sending keyboard input to that shell.

Simple explanation:
- It is like writing on someone’s screen, not pressing keys on their keyboard.

