# Benefactor

Membership app on Bazaar: creators run pages with monthly tiers and members-only posts, fans join, follow, like and comment.

## Data

Everything lives in each creator's own Bazaar DB. `src/lib/data.ts` sets the permissions when a creator opens the studio:

- `pages`, `posts`: public. Locked posts show title and teaser.
- `post_bodies`: public bodies, or bodies whose `tiers` contain one of the reader's purchased products (`$containsAny: "$purchases"`).
- `comments`, `likes`, `followers`: anyone signed in adds or removes their own.
- `_files` under `public/`: covers, for everyone.
- `_files` under `posts/`: post images, for whoever may read the post (`metadata.public`, or `metadata.tiers` with `$containsAny: "$purchases"`). Images of older posts stay under `public/`, readable by anyone with the file ID, until replaced.

Tiers are Bazaar products with `group` = page ID. A post locked to a tier unlocks for that tier and every pricier one; new tiers are added to matching posts.

Followed pages are kept in the fan's own `following` collection for the feed.

## Run locally

Needs Node.js 24 or newer. The mock Bazaar comes with the Bazaar CLI, a dev dependency ([`@bzr/bazaar-cli`](https://www.npmjs.com/package/@bzr/bazaar-cli)):

```sh
npm install
npx bzr mock -i benefactor -n Benefactor -u http://localhost:5173   # mock Bazaar on localhost:3377
```

```sh
VITE_APP_ID=benefactor npm run dev
```

On the mock anyone can sell, and joining a tier needs no card.
