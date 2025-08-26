# cartman-is-fat
Generates random insults for your code commits.
#!/usr/bin/env python3
"""
commit_burns.py
Generates random, rating-aware (G → R+) commit "insults" that never target protected groups.
Designed for playful roast vibes; keep it friendly at work :)

Usage:
  python commit_burns.py --rating PG-13 --count 1
  python commit_burns.py -r R -n 3 --as-comment
  python commit_burns.py -r G --style haiku

Tip:
  Use with the provided prepare-commit-msg hook to auto-prepend a line to commit messages.
"""

import argparse
import random
import sys
import textwrap

# Absolutely no references to South Park or real people.
# No slurs, no protected-class targeting, no hate speech—ever.
# Just silly, code-focused roasts. No Cartmans were harmed.

RATINGS = ["G", "PG", "PG-13", "R", "BEYOND"]

BURNS = {
    "G": [
        "This code is… fine. Like store-brand cereal: does the job.",
        "Did you mean to commit TODOs or were they emotional support?",
        "Linter says 'thanks for the job security.'",
        "Your indentation has commitment issues.",
        "Looks like you CTRL+C’d ambition and CTRL+V’d reality.",
        "This change runs, but only because the runtime is forgiving.",
        "Unit tests? More like unit guesses.",
        "You refactored the same way I fold laundry: optimistically.",
    ],
    "PG": [
        "Your code smells like it marinated in global state.",
        "You invented a new pattern: spaghetti-driven development.",
        "Magic numbers? Bold. Like putting ketchup on everything.",
        "This diff has more mysteries than an escape room.",
        "Your error handling is mostly prayer-based.",
        "You and the linter are not on speaking terms, I see.",
    ],
    "PG-13": [
        "This code is a Jenga tower built during an earthquake.",
        "Naming things is hard. You chose not to try.",
        "Your commit message reads like a ransom note to future-you.",
        "Concurrency? You mean ‘chaos with threads’.",
        "If copy-paste were a sport, you'd be an Olympian.",
        "You fixed the bug by relocating it to a busier neighborhood.",
        "Tech debt collectors just left a voicemail.",
    ],
    "R": [
        "This code treats edge cases like speed bumps at 90 mph.",
        "You didn’t refactor—you witness-relocated the mess.",
        "The stack trace wrote a diss track about you.",
        "Your try/except is just a rug hiding a crime scene.",
        "Performance so slow it qualifies for time dilation.",
        "Your TODOs formed a union and filed grievances.",
    ],
    # “BEYOND” keeps it spicy without hate speech or slurs—just strong language.
    "BEYOND": [
        "This codebase is a dumpster fire doing parkour.",
        "Your regex summoned an ancient one and it’s not happy.",
        "The linter rage-quit and left a note.",
        "You didn’t squash bugs—you opened a bed-and-breakfast for them.",
        "Refactor plan: nap, denial, folklore.",
        "Your abstraction leaked so hard we need towels.",
    ],
}

STYLES = {
    "one-liner": lambda s: s,
    "haiku": lambda s: "\n".join(textwrap.wrap(s, width=17)) + ("\n" if not s.endswith("\n") else ""),
    "pirate": lambda s: f"Arr! {s} (yarrr)",
}

def choose_pool(rating: str):
    # Map any rating string to the closest known bucket
    key = rating.upper()
    if key not in RATINGS:
        # fuzzy fallback: map common forms
        key = key.replace(" ", "").replace("-", "")
        mapping = {"G":"G","PG":"PG","PG13":"PG-13","R":"R","X":"BEYOND","NC17":"BEYOND","BEYOND":"BEYOND"}
        key = mapping.get(key, "PG-13")
    return BURNS["G"] if key=="G" else \
           BURNS["PG"] if key=="PG" else \
           BURNS["PG-13"] if key=="PG-13" else \
           BURNS["R"] if key=="R" else \
           BURNS["BEYOND"]

def main(argv=None):
    p = argparse.ArgumentParser(description="Generate random commit roasts (G → R+).")
    p.add_argument("-r", "--rating", default="PG-13", help="G, PG, PG-13, R, BEYOND (default: PG-13)")
    p.add_argument("-n", "--count", type=int, default=1, help="How many lines to generate")
    p.add_argument("--as-comment", action="store_true", help="Prefix with comment marker (# ) for commit messages")
    p.add_argument("--style", choices=list(STYLES.keys()), default="one-liner", help="Output style")
    p.add_argument("--sep", default="\n", help="Separator between lines (default: newline)")
    args = p.parse_args(argv)

    pool = choose_pool(args.rating)
    style_fn = STYLES[args.style]

    rng = random.SystemRandom()
    lines = []
    for _ in range(max(1, args.count)):
        s = rng.choice(pool)
        s = style_fn(s)
        if args.as-comment:
            # comment each line (safe for git commit messages)
            s = "\n".join(f"# {line}" if line.strip() else "#" for line in s.splitlines())
        lines.append(s)

    out = args.sep.join(lines)
    sys.stdout.write(out + ("\n" if not out.endswith("\n") else ""))

if __name__ == "__main__":
    main()

    export COMMIT_BURNS_RATING=R
export COMMIT_BURNS_STYLE=one-liner
