# Confucious

A collection of Claude teaching skills for learning any topic systematically.

Named after the ancient philosopher and educator—focused on wisdom through structured learning.

## Skills

Each skill is a specialized Claude teaching module. Place in your `.claude/skills/` for use.

- `teaching-intro` - Introduction to structured learning
- `teaching-deep-dive` - Deep exploration of topics
- `teaching-practice` - Practical exercises and drills
- (Add more skills as you create them)

## Setup

### Local Usage
Link or copy skills to your Claude Code skills directory:
```bash
ln -s ~/Documents/Confucious/skills ~/.claude/skills/confucious
```

Or copy individual skills:
```bash
cp ~/Documents/Confucious/skills/*.md ~/.claude/skills/
```

Then invoke with `/teaching-intro`, `/teaching-deep-dive`, etc.

### GitHub Publishing
Push this repo to GitHub to share and version control your teaching skills.

## File Structure

```
confucious/
├── skills/
│   ├── teaching-intro.md
│   ├── teaching-deep-dive.md
│   ├── teaching-practice.md
│   └── ... (add more skills)
├── README.md
├── LICENSE
└── .gitignore
```

## Using with Learning Vault

Pair these skills with your Obsidian vault at `~/Documents/Learning/` for integrated learning:

1. Use `/teaching-intro` to start a new topic
2. Claude teaches you the fundamentals
3. Take notes in `~/Documents/Learning/Topics/`
4. Use `/teaching-deep-dive` to explore further
5. Practice with `/teaching-practice`
6. Keep a learning log in daily notes

---

**Version:** 0.1.0  
**Author:** pleyva2004  
**License:** MIT
