# Urakawa Group

Software of the Urakawa group, Catalysis Engineering, TU Delft: the programs that run our experimental set-ups and handle their data, our teaching material, and the code behind our public web pages.

## Public repositories

> [!TIP]
> **[lab-data-parser](https://github.com/urakawa-group/lab-data-parser)**, Python package `lab_data_parser`, MIT licence
>
> Reads raw files from catalysis instruments (IR, Raman, MS, GC, process data, XRD, TGA, physisorption) into one consistent xarray form, with a shared time origin and every piece of metadata the files hold. It reads and does not interpret: modelling and plotting are left to the analysis built on top. [How to install it](https://github.com/urakawa-group/lab-data-parser#readme).

## Websites

1. [Interactive demos](https://urakawa-group.github.io/web-site-demos/): spectroscopy, kinetics, reactors and instruments, explained by playing with them.

## What lives here

Most repositories are lab software. Control software runs a set-up, monitoring software watches one without touching it, and data software turns what the instruments write into data ready for analysis. Next to that there is teaching material, which stays private, and the code behind the websites above.

## Repository naming

> [!IMPORTANT]
> Every repository name follows one pattern, so its purpose shows in the name and related repositories sort next to each other:
>
> ```
> <area>-<category>-<name>[-<part>]
> ```

| element | meaning | examples |
|---|---|---|
| `area` | where the software lives | `lab`, `web`, `edu` |
| `category` | what kind of software it is within that area | `control`, `monitoring`, `data`, `site`, `hooks` |
| `name` | the project or set-up | `parser`, `setup1` |
| `part` | optional: one repository of a project that needs several | `gc-helper` |

> [!NOTE]
> **Reading a name**
>
> ```
> lab  -  data  -  parser
>  │       │        │
>  │       │        └── name:     the parser project
>  │       └─────────── category: handles measured data
>  └─────────────────── area:     laboratory software
> ```

### Prefixes in use

| prefix | for | example |
|---|---|---|
| `lab-control-` | operating equipment or a set-up: instrument drivers, control programs, recipe runners | `lab-control-setup1` |
| `lab-monitoring-` | watching a set-up without controlling it: dashboards, data loggers, alarms | `lab-monitoring-setup1` |
| `lab-data-` | handling measured data afterwards: file parsers, conversion, cleaning | `lab-data-parser` |
| `web-site-` | websites and other public pages | `web-site-demos` |
| `web-hooks-` | glue between services: webhooks, bots, scheduled jobs | `web-hooks-teams` |
| `edu-` | teaching material | |

> [!TIP]
> Nothing fits? Propose a new prefix in the same `<area>-<category>-` form before you create the repository, and add it here.

### Projects with several repositories

All repositories of one project start with its base name, and each further one adds its part, so they sort together:

```
lab-control-setup1              control software of set-up 1
lab-control-setup1-gc-helper    a helper for the GC on set-up 1
lab-control-setup1-dashboard    a dashboard for the same set-up
```

### General rules

| do | don't |
|---|---|
| `lab-data-parser` | `Lab_Data_Parser`, `lab data parser` |
| `lab-monitoring-setup1` | `lab-mon-s1` |
| `lab-data-parser` | `phd-parser-jsommer` |

- Lowercase letters, digits and hyphens only.
- Full words, except established names of a technique or instrument (`gc`, `ms`, `xrd`, `drifts`).
- A Python package inside takes the same name with underscores: `lab-data-parser` installs `lab_data_parser`.

> [!WARNING]
> **No personal names, initials or degree programmes** (`phd`, `msc`) in repository names. Repositories belong to the group and outlive any project or person.

## Contributing

Group members and collaborators are welcome. Read the repository's README first, then work through issues and pull requests, so every change is discussed and reviewed before it lands.

## Access and contact

Most repositories are private, and membership of the organisation alone shows none of them. Access comes through teams:

| team | gives |
|---|---|
| `lab` | read access to every `lab-` repository |
| `edu` | read access to every `edu-` repository |

Write access comes from a child team, which inherits the read access of its parent. Members find the full team structure and every repository on the organisation's members-only page.

To join the organisation or a team, ask Julius Sommer or Manoj Coppens. Questions about one project go to its maintainer or to an issue in its repository.
