# Claude Configuration

Personal Claude Code configuration, skills, and settings.

## Structure

- `settings.json` - Global Claude Code settings with permissions
- `skills/` - Custom Claude skills for various workflows

## Skills

- **design** - Gather requirements and create feature specifications
- **deslop** - Remove AI-generated code slop from branches
- **handoff** - Create comprehensive handoff documents for task continuation
- **roast** - Critically analyze code changes for optimality

## Usage

Symlink this to your Claude configuration directory:

```bash
ln -s ~/Development/Claude ~/.claude
```

Or copy individual files as needed.
