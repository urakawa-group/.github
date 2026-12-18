# Urakawa Group

Software of the Urakawa group, Catalysis Engineering, TU Delft: the programs that run and watch our experimental set-ups, the code that turns instrument output into data, our course material and a few public pages.

## Public repositories

| Repository | Package | Purpose |
|---|---|---|
| [urakawa-group/lab-data-parser](https://github.com/urakawa-group/lab-data-parser) | `lab_data_parser` | read and process raw instrument data |
| [urakawa-group/web-site-demos](https://github.com/urakawa-group/web-site-demos) | – | interactive browser demos: spectroscopy, kinetics, reactors and instruments ([open the demos](https://urakawa-group.github.io/web-site-demos/)) |

## What lives here

### Laboratory software

Most of the organisation. Control software talks to the instruments of a set-up and runs it: mass flow controllers, heaters, valves, pressure regulators, analysers. Monitoring software watches a running set-up without controlling it. Data software reads what the instruments write and turns it into data that can be analysed.

### Teaching

Course material and computer exams for the courses the group teaches, at the moment the CH3682A Reactor and Kinetics midterms. These repositories are private.

### Web and infrastructure

Public pages and the glue between services. So far this is the [demos site](https://urakawa-group.github.io/web-site-demos/).

> [!NOTE]
> **What about research code?** Models, simulations and analysis code from individual research projects usually stay in their authors' own repositories for now. If such code becomes shared and maintained by the group, it can move here under a `research-` prefix (see [Possible future prefixes](#possible-future-prefixes)).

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
| `category` | what kind of software it is within that area; for `edu` the course | `control`, `monitoring`, `data`, `site`, `hooks`, `rk` |
| `name` | the actual name of the project or set-up | `parser`, `b67box2-highpressuresetup` |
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
| `lab-control-` | software that operates equipment or a set-up: instrument drivers, control applications, sequence and recipe runners | `lab-control-b67box2-highpressuresetup` |
| `lab-monitoring-` | software that watches a set-up without controlling it: live dashboards, data loggers, alarms and notifications | `lab-monitoring-setup1` |
| `lab-data-` | software that handles measured data after the fact: instrument file parsers, conversion, cleaning, processing | `lab-data-parser` |
| `web-site-` | the group website and other public pages | `web-site-demos` |
| `web-hooks-` | integrations and automation between services: webhooks, bots, scheduled jobs, notifications | `web-hooks-teams` |
| `edu-<course>-` | teaching material and computer exams for one course, with a short course name as category | `edu-rk-computer-exam` |

> [!TIP]
> None of these fit? Propose a new prefix in the same `<area>-<category>-` form before creating the repository, and add it to this table.

### Possible future prefixes

Not in use yet. If shared research code moves into the organisation later, these are the suggested prefixes:

| prefix | what it would be for | example |
|---|---|---|
| `research-modeling-` | scientific models: kinetics, thermodynamics, reactor models, fitting of physical models | `research-modeling-kinetics` |
| `research-analysis-` | analysis and evaluation workflows of research data, figures and reproducible notebooks | `research-analysis-drifts` |
| `research-simulation-` | numerical simulations and computational studies (e.g. CFD, DFT workflows) | `research-simulation-reactor` |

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
| `lab` | read access to all `lab-` repositories: set-up control, monitoring and lab data |
| `edu` | read access to all `edu-` repositories: course material and computer exams |

You need to be in at least the `lab` team to see all lab repositories, and in the `edu` team for the teaching ones. The right to change a repository comes from a child team per set-up, shared library or course, which inherits the read access of its parent. Members find the full team structure and the list of repositories on the organisation's members-only page.

To join the organisation or a team, contact Julius Sommer or Manoj Coppens. For questions about one project, ask its maintainer or open an issue in its repository.
