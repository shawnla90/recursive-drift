# CLI Patterns

`claude -p` is the backbone of every automated pipeline. it takes a prompt, returns text, and exits. no interactive session, no human in the loop. everything here builds on that.

---

## Basic Usage

### simple prompt

```bash
echo "explain the difference between TCP and UDP in two sentences" | claude -p --output-format text
```

### model selection

```bash
echo "write a haiku about debugging" | claude -p --model opus --output-format text
```

the `--model` flag selects which model handles the request. available options depend on your subscription tier.

### output format

`--output-format text` gives you clean text output with no JSON wrapping. use this for pipelines where you want to capture the raw response.

```bash
# text output (clean, no wrapper)
echo "hello" | claude -p --output-format text

# json output (structured, includes metadata)
echo "hello" | claude -p --output-format json
```

### system prompt

```bash
echo "review this code for bugs" | claude -p --system-prompt "you are a senior code reviewer. be concise." --output-format text
```

---

## Piping Input via stdin

`claude -p` reads from stdin, which means you can pipe anything into it.

### file contents

```bash
cat src/auth.ts | claude -p --output-format text --system-prompt "review this file for security issues"
```

### command output

```bash
git diff HEAD~3 | claude -p --output-format text --system-prompt "summarize these changes in bullet points"
```

### combined context

```bash
(echo "here is the error log:"; cat /tmp/error.log; echo "here is the relevant code:"; cat src/handler.ts) | claude -p --output-format text --system-prompt "diagnose the root cause"
```

---

## Subprocess Spawning from Python

call `claude -p` from Python scripts. this is how you build generation into existing toolchains.

```python
import subprocess

def call_claude(system_prompt: str, user_prompt: str) -> str:
    """call Claude via the CLI. no API key needed with Max subscription.
    uses `claude -p` (print mode) for non-interactive generation.
    """
    full_prompt = f"{system_prompt}\n\n---\n\n{user_prompt}"

    result = subprocess.run(
        ["claude", "-p", "--model", "opus", "--output-format", "text"],
        input=full_prompt,
        capture_output=True,
        text=True,
        timeout=180,
    )

    if result.returncode != 0:
        raise RuntimeError(f"claude CLI failed: {result.stderr}")

    return result.stdout.strip()
```

### usage in a pipeline

```python
# generate a blog draft
draft = call_claude(
    system_prompt="you are a technical writer. write in a direct, substance-first style.",
    user_prompt="write a blog post about recursive system design. 800 words."
)

# review the draft
review = call_claude(
    system_prompt="you are an editor. identify weak sections and suggest improvements.",
    user_prompt=f"review this draft:\n\n{draft}"
)

# rewrite based on review
final = call_claude(
    system_prompt="you are a technical writer. incorporate all feedback.",
    user_prompt=f"original draft:\n\n{draft}\n\n---\n\nreview feedback:\n\n{review}\n\n---\n\nrewrite the draft incorporating the feedback."
)
```

---

## Subprocess Spawning from Bash

the same pattern works in bash scripts.

```bash
#!/bin/bash

generate() {
    local system_prompt="$1"
    local user_prompt="$2"

    echo "${system_prompt}

---

${user_prompt}" | claude -p --model opus --output-format text
}

# generate and save
DRAFT=$(generate "you are a technical writer." "write about recursive system design.")
echo "$DRAFT" > output/draft.md

# review
REVIEW=$(generate "you are an editor. be specific." "review this: $DRAFT")
echo "$REVIEW" > output/review.md
```

---

## Building Automated Pipelines

chain multiple `claude -p` calls together to build generation pipelines. each step's output feeds the next step's input. this is the recursive property in practice.

### multi-pass content pipeline

```bash
#!/bin/bash
set -e

TOPIC="$1"
OUTPUT_DIR="output/$(date +%Y-%m-%d)"
mkdir -p "$OUTPUT_DIR"

# step 1: research and outline
echo "generating outline..."
echo "create a detailed outline for a technical blog post about: $TOPIC" \
    | claude -p --output-format text \
    > "$OUTPUT_DIR/01-outline.md"

# step 2: write first draft from outline
echo "writing draft..."
(echo "write a full blog post from this outline:"; cat "$OUTPUT_DIR/01-outline.md") \
    | claude -p --output-format text \
    > "$OUTPUT_DIR/02-draft.md"

# step 3: review and critique
echo "reviewing..."
(echo "review this blog post. identify weak arguments, missing context, and unclear sections:"; cat "$OUTPUT_DIR/02-draft.md") \
    | claude -p --output-format text \
    > "$OUTPUT_DIR/03-review.md"

# step 4: final rewrite
echo "rewriting..."
(cat "$OUTPUT_DIR/02-draft.md"; echo "---"; echo "incorporate this feedback:"; cat "$OUTPUT_DIR/03-review.md") \
    | claude -p --output-format text \
    > "$OUTPUT_DIR/04-final.md"

echo "done. output in $OUTPUT_DIR/"
```

---

## Cron Integration

schedule pipelines to run automatically. daily content generation, nightly code reviews, weekly summaries.

### daily generation

```cron
# run the content pipeline every morning at 6am
0 6 * * * cd /path/to/project && ./scripts/generate.sh "topic of the day" >> /tmp/generate.log 2>&1
```

### nightly code review

```cron
# review the day's commits every night at 11pm
0 23 * * * cd /path/to/project && git log --since="1 day ago" --oneline | claude -p --output-format text --system-prompt "summarize today's development activity" > /tmp/daily-review.md 2>&1
```

### weekly digest

```cron
# generate a weekly summary every Sunday at 8am
0 8 * * 0 cd /path/to/project && ./scripts/weekly-digest.sh >> /tmp/weekly.log 2>&1
```

---

## Tips

- always set a `timeout` when calling from scripts. `claude -p` can take 30-120 seconds for complex prompts. 180 seconds is a safe default.
- use `--output-format text` for pipelines. the JSON format includes metadata you probably don't need.
- write intermediate outputs to files. if step 3 of a 5-step pipeline fails, you don't want to re-run steps 1 and 2.
- log stderr separately. `claude -p` writes errors to stderr and output to stdout.
- test your prompts interactively first, then move them to scripts once they produce consistent results.
