<div align="center">

# 🧊 Brizglass

**Un jeu de devinettes pour apprendre à se connaître, en équipe ou entre amis.**

[**brizglass.h2t.club**](https://brizglass.h2t.club) · Initiative [h2t.club](https://www.h2t.club)

<img src="docs/screenshot.jpg" alt="Page d'accueil de Brizglass : créer ou rejoindre une partie" width="820">

</div>

## Comment on joue

1. **Créer une partie** et partager le code ou le QR code.
2. **Écrire trois affirmations** sur soi : deux mensonges et une vérité.
3. **Deviner l'auteur** de chaque série d'affirmations.
4. **Trouver la vérité** parmi les trois.
5. **Marquer des points** en devinant juste ou en piégeant les autres.

Le déroulement complet, les points et l'API sont décrits dans [docs/ICEBREAKER.md](docs/ICEBREAKER.md).

## Démarrer

Il faut Node.js 24, pnpm 10 et une base MongoDB.

```bash
git clone https://github.com/AlexisAnzieu/brizglass.git
cd brizglass
pnpm install
cp .env.example .env   # à compléter
pnpm dev:all           # site et serveur temps réel
```

Le site tourne sur <http://localhost:3000> et l'administration Payload sur <http://localhost:3000/admin>.

| Variable | Rôle |
| --- | --- |
| `DATABASE_URI` | Connexion MongoDB |
| `PAYLOAD_SECRET` | Clé secrète de Payload |
| `NEXT_PUBLIC_PARTYKIT_HOST` | Serveur temps réel, `localhost:1999` en local |
| `BLOB_READ_WRITE_TOKEN` | Stockage des médias (Vercel Blob) |

## Commandes

| Commande | Effet |
| --- | --- |
| `pnpm dev:all` | Next.js et PartyKit ensemble |
| `pnpm lint` | Vérification Biome |
| `pnpm test:int` / `pnpm test:e2e` | Tests Vitest et Playwright |
| `pnpm generate:types` | Types Payload, après un changement de collection |
| `pnpm party:deploy` | Déploiement du serveur temps réel |

## Organisation

```text
src/app/(frontend)/  Accueil, inscription, jeu, écran de l'animateur
src/app/api/game/    API du jeu
src/app/(payload)/   Administration Payload
src/collections/     Parties, joueurs, affirmations, votes
party/               Serveur temps réel
docs/                Règles détaillées
```

## Sous le capot

Next.js 15, React 19, Payload CMS 3, MongoDB, PartyKit, Vercel.

## Contribuer

Une idée, un bogue ? Ouvre une [issue](https://github.com/AlexisAnzieu/brizglass/issues) ou propose une pull request.
