# Ask yep about a release

A GitHub Action that asks [yep](https://yep.cupo.la) what is different since a release: uptime, errors, users and payments, compared with the week before.

```yaml
- name: Ask yep
  uses: heycupola/yep-action@v1
  with:
    token: ${{ secrets.YEP_TOKEN }}
    product: My product
```

Put it after the step that deploys. The product needs its GitHub repository connected in yep, and the repository needs your yep token as the secret `YEP_TOKEN`.

- The step fails when the answer is Almost or Nope, or when yep could not be asked.
- "Too early" and "Not enough data" do not fail it. The answer is in the log.
- It waits up to 80 minutes. Set `for` to wait longer or shorter. The runner is busy that long, and GitHub counts the minutes of a private repository.

How releases are compared: https://yep.cupo.la/sources/github
