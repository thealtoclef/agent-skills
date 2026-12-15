# agent-skills

## Install this repository

Requires Node.js and npm (`npx`).

Install **all skills** from [thealtoclef/agent-skills](https://github.com/thealtoclef/agent-skills)
globally in the canonical user skills directory only:

```sh
npx skills add thealtoclef/agent-skills \
  --global \
  --agent universal \
  --yes \
  --skill '*'
```

Skills are installed user-wide in `~/.agents/skills` without links to other
agent directories.

## External skills

Install the selected skills from all three upstream repositories globally in
`~/.agents/skills`. `skills add` accepts one repository at a time, so this
command uses `&&` to stop if an install fails.

```sh
npx skills add mattpocock/skills \
  --global \
  --agent universal \
  --yes \
  --skill \
    codebase-design \
    domain-modeling \
    grill-me \
    grill-with-docs \
    grilling \
    improve-codebase-architecture \
    pr \
    research \
    tdd \
    wait-what \
    writing-for-agents && \
npx skills add danyuchn/first-principles-skill \
  --global \
  --agent universal \
  --yes \
  --skill first-principles && \
npx skills add anvyxhq/asd-ste100-multilingual \
  --global \
  --agent universal \
  --yes \
  --skill asd-ste100
```

## References

- [mattpocock/skills](https://github.com/mattpocock/skills)
- [danyuchn/first-principles-skill](https://github.com/danyuchn/first-principles-skill) —
  Challenge requirements and assumptions before designing a solution.
- [anvyxhq/asd-ste100-multilingual](https://github.com/anvyxhq/asd-ste100-multilingual) —
  Rewrite ambiguous technical text in English or Vietnamese.
