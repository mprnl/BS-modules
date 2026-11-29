# BS-modules

Catalogue des modules de [BACKSTAGE](https://github.com/mprnl/backstage).

L'application lit ce dépôt pour connaître l'ensemble des modules, qu'ils soient
integrés au monorepo (`bundled`) ou installables depuis leur propre dépôt
(`external`, `mprnl/BS-<nom>`).

## Modules

| id | source | emplacement | distribue | env |
| --- | --- | --- | --- | --- |
| `accreditations` | bundled | `modules/accreditations` | `v1.0.0` | `GROQ_API_KEY` |
| `calendar` | external | `mprnl/BS-calendar` `v1.0.1` | oui | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| `concerts` | external | `mprnl/BS-concerts` `v1.0.1` | oui | `OPENWEATHERMAP_API_KEY`, `BRAVE_SEARCH_API_KEY` |
| `daily-brief` | external | `mprnl/BS-daily-brief` `v1.0.1` | oui | — |
| `emails` | external | `mprnl/BS-emails` `v1.0.1` | oui | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| `followups` | external | `mprnl/BS-followups` `v1.0.1` | oui | — |
| `github` | external | `mprnl/BS-github` `v1.0.1` | oui | `GITHUB_TOKEN`, `GITHUB_REPO` |
| `photo` | external | `mprnl/BS-photo` `v1.0.1` | oui | — |
| `reminders` | bundled | `modules/reminders` | — | — |
| `schedule` | bundled | `modules/schedule` | — | `CESAR_USERNAME`, `CESAR_PASSWORD` |
| `weather` | external | `mprnl/BS-weather` `v1.0.1` | oui | `OPENWEATHERMAP_API_KEY` |
| `web` | external | `mprnl/BS-web` `v1.0.1` | oui | `BRAVE_SEARCH_API_KEY` |
| `watch-later` | external | `mprnl/BS-watch-later` `v1.0.1` | oui | — |
| `daily-quote` | external | `mprnl/BS-daily-quote` `v1.0.0` | oui | — |

## Regles

- `source: bundled` : le module vit dans `mprnl/backstage`.
- `source: external` : le module vit dans son dépôt `mprnl/BS-*`.
- `distributable` : `true` quand un dépôt distant existe et porte une ref figée,
  `repo`, `ref` et `visibility` renseignés. Un module peut être `bundled` **et**
  `distributable` : c'est le cas d'`accreditations`, encore chargé par le
  monorepo mais déjà installable depuis son dépôt.
- `ref` ne change qu'après une release du dépôt du module, jamais une branche
  mobile.
- `id` unique, égal à l'identifiant déclaré par le module.
- Le catalogue n'est pas une source de confiance : l'application revérifie
  l'`id`, la ref figée et la compatibilité du kit avant d'installer.
- `schedule` et `reminders` restent `bundled` : leurs jobs et leur
  synchronisation dépendent de services internes du noyau (cartes de
  notification, focus, Microsoft To Do, CESAR), voir
  [issue #310](https://github.com/mprnl/backstage/issues/310).

## Validation

```bash
node scripts/validate.mjs
```

La CI exécute la même commande sur chaque pull request.
