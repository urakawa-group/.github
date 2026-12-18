# Urakawa Group

Software of the Urakawa group, Catalysis Engineering, TU Delft: the programs that run our experimental set-ups and process their data, teaching material and a few public pages.

## Public repositories

| Repository | Package | Purpose |
|---|---|---|
| [urakawa-group/lab-data-parser](https://github.com/urakawa-group/lab-data-parser) | `lab_data_parser` | read and process raw instrument data |
| [urakawa-group/web-site-demos](https://github.com/urakawa-group/web-site-demos) | – | interactive browser demos on spectroscopy, kinetics, reactors and instruments |

## Websites

1. [Interactive demos](https://urakawa-group.github.io/web-site-demos/): spectroscopy, kinetics, reactors and instruments, explained by playing with them.

## What lives here

### Laboratory software

Most of the organisation. Control software runs a set-up, monitoring software watches it without controlling it, and data software turns what the instruments write into data that can be analysed.

### Teaching

Teaching material. These repositories are private.

### Web and infrastructure

The websites above and the glue between services.

## Repository naming

> [!IMPORTANT]
> Every repository name follows one pattern, so that its purpose is clear from the name alone and related repositories sort next to each other:
>
> ```
> <area>-<category>-<name>[-<part>]
> ```

| element | meaning | examples |
|---|---|---|
| `area` | where the software lives | `lab`, `web`, `edu` |
| `category` | what kind of software it is within that area | `control`, `monitoring`, `data`, `site`, `hooks` |
| `name` | the actual name of the project or set-up | `parser`, `setup1` |
| `part` | optional; one repository of a project that needs several | `gc-helper` |

> [!NOTE]
> **Reading a name, by example**
>
> ```
> lab  -  data  -  parser
>  │       │        │
>  │       │        └── name:     the parser project
>  │       └─────────── category: handles measured data
>  └─────────────────── area:     laboratory software
> ```

### Prefixes in use

| prefix | what it is for | example |
|---|---|---|
| `lab-control-` | software that operates equipment or a set-up: instrument drivers, control applications, sequence and recipe runners | `lab-control-setup1` |
| `lab-monitoring-` | software that watches a set-up without controlling it: live dashboards, data loggers, alarms and notifications | `lab-monitoring-setup1` |
| `lab-data-` | software that handles measured data after the fact: instrument file parsers, conversion, cleaning, processing | `lab-data-parser` |
| `web-site-` | the group website and other public pages | `web-site-demos` |
| `web-hooks-` | integrations and automation between services: webhooks, bots, scheduled jobs, notifications | `web-hooks-teams` |
| `edu-` | teaching material | |

> [!TIP]
> None of these fit? Propose a new prefix in the same `<area>-<category>-` form before creating the repository, and add it to this table.

### Projects with several repositories

When one project needs more than one repository, all of them start with the project's base name, and each additional repository appends its part. That way they always sort together:

```
lab-control-setup1              the main control software of set-up 1
lab-control-setup1-gc-helper    a helper for the GC attached to set-up 1
lab-control-setup1-dashboard    a dashboard that belongs to the same set-up
```

### General rules

| do | don't |
|---|---|
| `lab-data-parser` | `Lab_Data_Parser`, `lab data parser` |
| `lab-monitoring-setup1` | `lab-mon-s1` |
| `lab-data-parser` | `phd-parser-jsommer` |

- Lowercase letters, digits and hyphens only; no spaces, underscores or capitals.
- Full words rather than abbreviations, except for established names of a technique or instrument (`gc`, `ms`, `xrd`, `drifts`).
- Python packages inside a repository use the same name with underscores (`lab-data-parser` installs `lab_data_parser`).

> [!WARNING]
> **No personal names, initials or degree programmes** (`phd`, `msc`) in repository names. Repositories belong to the group and outlive any single project or person.

## Contributing

Group members and collaborators are welcome to contribute. Read the README of the repository first, and use issues and pull requests, so changes are discussed and reviewed before they land.

## Access and contact

Most repositories are private. Being a member of the organisation alone shows none of them; access goes through teams:

| team | gives access to |
|---|---|
| `lab` | read access to all `lab-` repositories |
| `edu` | read access to all `edu-` repositories |

The right to change a repository comes from a child team, which inherits the read access of its parent. Members find the full team structure and the list of repositories on the organisation's members-only page.

To join the organisation or a team, contact Julius Sommer or Manoj Coppens. For questions about one project, ask its maintainer or open an issue in its repository.
