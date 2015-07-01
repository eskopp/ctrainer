# C-Trainer: Angriffe gegen den rochierten König

Website: <https://ctrainer.erikskopp.de>

Lehrprobe zur C-Trainer-Hausarbeit. **Stand: nur Gerüst.**

| Ordner | Inhalt |
| --- | --- |
| `paper/` | Hausarbeit in LaTeX |
| `praxis/` | Platzhalter für den Praxisteil in JavaScript |
| `site/` | Website mit Hugo und Hextra |

```sh
make paper   # PDF, braucht Docker
make test    # braucht Node
make site    # alles, braucht Hugo und Go
```

Ein Push auf `main` baut alles und veröffentlicht die Website.
