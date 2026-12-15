# Voiceprint

Voiceprint’s Create mode looks at your past writing, whether that’s sent emails, LinkedIn posts, or longer pieces like articles and newsletters. It finds your writing fingerprint in the words you choose, the rhythm of your sentences, and the way you get a point across.

Once you’ve reviewed it, Voiceprint saves that fingerprint as a reusable Claude skill, so Claude can draft new writing in your voice. You can create a separate voiceprint for each kind of writing.

## Install

[Download voiceprint.skill](https://github.com/grahac/voiceprint/releases/download/v1.0.0/voiceprint.skill) to upload it as a custom skill.

```text
/plugin marketplace add grahac/claude_skills
/plugin install voiceprint@grahac-claude-plugins
/voiceprint:voiceprint
```

You can also copy [`skills/voiceprint/`](skills/voiceprint/) into `~/.claude/skills/` and invoke `/voiceprint`. For an uploadable bundle, run `bash script/package-skills.sh voiceprint` in this checkout to build `dist/voiceprint.skill`.

## Create your voiceprint

After installing Voiceprint, say one of these to Claude.

- “create my email voice print”
- “create my LinkedIn voice print”
- “create my content voice print”

## How it works

1. Choose a medium and provide examples you wrote. Voiceprint can work from sent email, a LinkedIn export, or longform URLs. Email access depends on the connectors you have enabled.
2. Review the style profile and sample rewrites. The profile captures patterns like phrasing, structure, and sentence rhythm, with excerpts for reference.
3. Save the approved profile as an installable skill. Rerun Voiceprint in refine mode to update it as your writing changes.

The generated skill can contain verbatim excerpts. Keep it private if those excerpts came from private correspondence.

## Example

Here is an illustrative email rewrite using a fictional profile that leads with the decision and gives one concrete reason.

**Before:** “I wanted to reach out regarding our proposed timeline. Please let me know if there are any concerns about moving the meeting.”

**After:** “Can we move this to Thursday? The numbers land Wednesday, and I’d rather review them together.”

**From the generated profile:** “Open with the ask. Give the practical reason in one sentence. Use contractions where you’d use them aloud.”

## Feedback

If you try Voiceprint, I’d love to hear what sounds like you and where the drafts still feel off. [Share feedback on GitHub](https://github.com/grahac/voiceprint/issues).

Voiceprint is part of [Charlie Graham’s skills collection](https://github.com/grahac/claude_skills). MIT licensed.
