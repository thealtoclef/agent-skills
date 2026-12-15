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

These skills are maintained upstream, not copied into this repository.
The commands below install only the selected skills globally in
`~/.agents/skills`.

### [mattpocock/skills](https://github.com/mattpocock/skills)

- `codebase-design`
- `domain-modeling`
- `grill-me`
- `grill-with-docs`
- `grilling`
- `improve-codebase-architecture`
- `pr`
- `research`
- `tdd`
- `wait-what`
- `writing-for-agents`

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
    writing-for-agents
```

### [danyuchn/first-principles-skill](https://github.com/danyuchn/first-principles-skill)

- `first-principles` — Challenge requirements and assumptions before designing
  a solution.

```sh
npx skills add danyuchn/first-principles-skill \
  --global \
  --agent universal \
  --yes \
  --skill first-principles
```

### [anvyxhq/asd-ste100-multilingual](https://github.com/anvyxhq/asd-ste100-multilingual)

- `asd-ste100` — Rewrite ambiguous technical text in English or Vietnamese.

```sh
npx skills add anvyxhq/asd-ste100-multilingual \
  --global \
  --agent universal \
  --yes \
  --skill asd-ste100
```
