# Company, equity and ownership

None of this is legal advice: it is the list of what needs to be decided and whom to ask.

## You do not need a company to apply

YC accepts applications without a legal entity, and founders from outside the US. If we are accepted, YC usually asks for a **Delaware C-corp** (or a structure that can invest in one) and helps set it up. Do not incorporate anything before knowing whether we get in, unless a lawyer says otherwise.

`TODO`: confirm in the [YC FAQ](https://www.ycombinator.com/faq) the current conditions for non-US founders.

## Split between founders (decide before sending)

The form asks how the company is split. What YC generally recommends: equal or nearly equal splits among those who will work full-time, with **vesting** (4 years, 1-year cliff) for everyone. A very uneven split or no vesting raises questions.

| Decision | Status |
| --- | --- |
| Who the founders are | `TODO(team)` |
| Each person's percentage | `TODO(team)` |
| Vesting | Recommended: 4 years with a 1-year cliff |
| Who is CEO | `TODO(team)` |

Talk about it once, in person, and write it down here. It is the conversation that breaks the most startups if it is left for later.

## Code ownership

The code was born at Platanus Hack 26, in a **public** repo of the `platanus-hack` organization. Open questions:

1. `TODO`: do the Platanus Hack 26 rules say anything about the intellectual property of what was built? Read them.
2. What license does the public repo have? Today it has no `LICENSE` file: by default, the rights belong to the authors (us). Decide whether we want the code to stay open or not.
3. All the founders have to assign their part of the code to the company once it exists (this is standard at incorporation).
4. Rafael Fernández (@rafafdz) appears with 4 commits: they are the organizers' template, not product code.

## Deploy

The live demo (`tridi-alpha.vercel.app`) is served by Vercel from the `Torpass/tridi` mirror (Pastor's account), which `.github/workflows/mirror.yml` syncs from `main` on every push, without `yc/` or `docs/meetings/`. Options:

- **Leave it as it is** while the application lasts: the demo keeps working and we touch nothing.
- **Move the deploy to this repo** once the product continues here: a Vercel project connected to `juanevillam/tridi` (or to a Tridi GitHub organization), with its own domain.

The mirror never carries `yc/` or `docs/meetings/`: the workflow refuses to push if either is present.

## Where the repo lives

Today in Juan's personal account (`juanevillam/tridi`, public for now, by Juan's decision, while YC and Vercel X evaluate it; after their answers it is split into a public repo and a private one). Once the founders are defined, it is worth creating a **`tridi` GitHub organization** (if the name is free) and transferring it: `gh repo transfer` keeps history, issues and redirects.

## Visa (if we get in)

The batch is in person in San Francisco. Venezuelan founders need a visa to enter the US. `TODO`: check which passport each person has, visa appointment wait times, and what YC says for international founders. This is what takes the longest: start as soon as there is an interview.
