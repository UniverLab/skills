# letria skill

Pointer to the agent skill of [Letria](https://github.com/UniverLab/letria) (formerly TeXForge), the LaTeX to PDF compiler with no external distribution.

The skill itself is embedded in the binary and versioned with it:

```bash
letria skill               # the skill
letria skill --references  # plus the bundled references
```

This directory only tells the agent to run that command, so it never drifts from the installed version.
