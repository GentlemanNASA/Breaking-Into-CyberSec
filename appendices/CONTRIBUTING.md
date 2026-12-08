# Contributing

Thank you for helping keep this roadmap accurate. Security resources go out of date quickly, so corrections are the most valuable contribution you can make.

## Ways to help

| You found… | Do this |
|---|---|
| A dead or redirected link | Open an issue titled `Broken link: <file> Day NN`, or send a pull request with the replacement |
| An outdated fact (price, exam version, free-tier terms) | Open an issue with a link to the official source and the date you checked |
| A better free resource | Send a pull request that follows the rules below |
| A wrong quiz answer or unclear step | Open an issue quoting the line |
| A typo | Send a pull request directly |

## Rules for content

1. **Free first.** Every day must stay completable at zero cost. A paid resource may be added only alongside a free alternative.
2. **Label every resource** `[Free]`, `[Free tier]` or `[Paid]`.
3. **Authorized labs only.** Offensive content must target the learner's own systems or purpose-built practice platforms. Pull requests that teach attacking real third-party systems will be closed.
4. **Keep the daily format:** Objective · Time (with a minimum viable day) · Learn (primary + alternative) · Hands-on · Proof of work · Key terms.
5. **Verify before you submit.** Open every link you add. For prices, exam codes and free-tier terms, cite the vendor's own page and add the date checked.
6. **Flag uncertainty.** If something may change soon, say so in the text.
7. **Plain English.** Short sentences, no hype, no emojis.
8. **No exam dumps.** Links to leaked or "real exam question" material violate certification agreements and will be removed.

## Pull request checklist

- [ ] One topic per pull request
- [ ] Links opened and working on the day of submission
- [ ] Resources labelled and a free option present
- [ ] Day numbering and checkpoint numbering unchanged, or updated everywhere (phase file, `PROGRESS-TRACKER.md`, `README.md`)
- [ ] No secrets, personal data or real target details

## Checking links locally

```bash
# list every external link in the repo
grep -rhoE "https?://[^) >\"']+" --include="*.md" . | sort -u > links.txt

# report the ones that do not return HTTP 200
while read -r url; do
  code=$(curl -s -o /dev/null -L -m 20 -w "%{http_code}" "$url")
  [ "$code" != "200" ] && echo "$code $url"
done < links.txt
```

Some sites block automated requests and return 403 or 429 even though they work in a browser (for example TryHackMe, Medium, Reddit, Indeed, iso.org). Check those by hand.

## Conduct

Be kind and assume good faith. Beginners read this repository; answer the question that was asked. This project follows the [Contributor Covenant](https://www.contributor-covenant.org).

## Licence

By contributing you agree that your contribution is released under the repository's [MIT licence](../LICENSE).
