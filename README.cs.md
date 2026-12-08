# Agent Ackany

Úkol předaný v [Ackaně](https://ackana.com) (*Předat agentovi*) spustí AI agenta ve vašem vlastním CI: Claude Code nebo Codex, v GitHub Actions nebo GitLab CI. Agent si přes MCP server Ackany přečte úkol, komentáře a dokumentaci, založí větev s klíčem úkolu, otevře pull request nebo merge request a na úkol napíše, co udělal. Když něčemu nerozumí, zeptá se na úkolu a skončí, místo aby hádal.

Agent běží ve vašem CI na vašem klíči. Ackana ten klíč nikdy nevidí, jen spustí job a vidí pull request.

[English](README.md)

## Co potřebujete

- Token z Ackany: *Nastavení › Přístup pro AI*, přístup *Čtení a zápis*.
- Klíč API: Anthropic (Claude Console) pro Claude Code, OpenAI pro Codex. Útrata jde na majitele klíče, tedy firmu.

**V CI žádné předplatné.** Job spouští Ackana sama a Anthropic aplikacím nedovoluje posílat požadavky přes předplatné Claude svých uživatelů; OpenAI přihlášení k ChatGPT v CI připouští jen na soukromých runnerech. Joby proto berou jen klíče API. Své předplatné využijete tam, kde s AI pracujete sami: ve svém Claude Code, claude.ai, ChatGPT nebo Codexu připojeném k Ackaně přes MCP (*Nastavení › Přístup pro AI*).
- Repozitář připojený k projektu v Ackaně: *Nastavení projektu › Repozitáře*.

## GitHub Actions

1. *Settings › Secrets and variables › Actions*: přidejte `ANTHROPIC_API_KEY` pro Claude Code, `CODEX_API_KEY` pro Codex a `ACKANA_MCP_TOKEN`.
2. Do větve, ze které budete úkoly předávat, přidejte `.github/workflows/ackana-agent.yml`. Ackana ho s adresou vaší instalace ukazuje v *Nastavení projektu › Repozitáře*, nebo:

   ```yaml
   name: Ackana agent
   on:
     repository_dispatch:
       types: [ackana-task]
   permissions:
     contents: write
     pull-requests: write
     id-token: write
   jobs:
     agent:
       uses: ackana/ackana-agent/.github/workflows/claude.yml@v1
       secrets:
         ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
         ACKANA_MCP_TOKEN: ${{ secrets.ACKANA_MCP_TOKEN }}
   ```

   Pro Codex: `codex.yml` s `CODEX_API_KEY`, `ACKANA_MCP_TOKEN` a volitelně `ACKANA_GITHUB_TOKEN`, bez `id-token`.
3. *Settings › Actions › General › Workflow permissions*: zaškrtněte *Allow GitHub Actions to create and approve pull requests*.

Vstupy (`with:`): `mcp_url`, adresa MCP serveru Ackany (výchozí `https://app.ackana.com/mcp`), a u Claude Code `allowed_bots`, aplikace, která úkoly předává (výchozí `ackana[bot]`).

## GitLab CI

1. *Settings › CI/CD › Variables*, s volbou Masked: `ANTHROPIC_API_KEY` nebo `CODEX_API_KEY` a `ACKANA_MCP_TOKEN`. Volitelně `ACKANA_GIT_TOKEN`, projektový přístupový token s `write_repository`: push tokenem jobu pipeline nespustí.
2. Do `.gitlab-ci.yml` přidejte job:

   ```yaml
   include:
     - remote: 'https://raw.githubusercontent.com/ackana/ackana-agent/v1/gitlab/claude.yml'
       inputs:
         stage: test
   ```

   Pro Codex: `gitlab/codex.yml`. Vstupy: `stage` (výchozí `test`) a `mcp_url`. Ostatní joby poběží v pipeline agenta taky; když nemají, vylučte je pravidlem `$ACKANA_TASK == null`.
3. *Settings › CI/CD › Job token permissions*: zapněte *Allow Git push requests to the repository* (GitLab 18.4 a novější). Merge request agent otevře volbou pushe.

## Verze

`v1` dostává opravy, které nemění vstupy ani tajné hodnoty. Kdo chce job zmrazit, napíše místo `v1` hash commitu.

## Pozor na

- Text úkolu, komentáře i dokumentace jsou pro agenta zadání a můžou obsahovat pokyny, které provede (prompt injection): kdo smí psát do úkolů projektu, ovlivní, co agent udělá.
- Dejte agentovi jen tajné hodnoty, které potřebuje. Příklady výš je jmenují po jedné, ne `secrets: inherit`.
- Agent úkol nezavře. Jeho pull request nebo merge request kontroluje člověk.

## Licence

[MIT](LICENSE)
