# CME Partner Check

A free Claude plugin from SCAD Group Inc. Give it a partner's name and website. It reads their public pages, compares how they describe and offer CME/CE credit with published accreditor rules, and shows the exact words, the rule and a suggested fix.

[Website](https://cmepartnercheck.com) | [Sample report](https://cmepartnercheck.com/sample) | [The rules it uses](https://cmepartnercheck.com/rules)

## Install

**Claude app (web, desktop, Cowork)**

1. Open the [Plugins page](https://claude.ai/customize/plugins).
2. Select **Add**, then **Add marketplace**, and enter `scad-ai/cme-partner-check`.
3. Add **CME Partner Check** from the list.

On a Team or Enterprise plan, an owner may have to allow this first.

**Claude Code**

One line in your terminal:

```
claude plugin install cme-partner-check --marketplace scad-ai/cme-partner-check
```

Or in an open session: `/plugin install cme-partner-check --marketplace scad-ai/cme-partner-check`. If the command isn't recognized, run `claude update` first.

Then say "Get started with CME Partner Check", or "Check Acme Health, acme.example" with a real name and website.

## What it reads, sends and saves

- It reads public pages on the websites you list, after you confirm that you have permission to review them. It reads nothing behind a login.
- It runs one Python script, included here, on your computer or in Claude's workspace. It installs nothing else.
- Each check asks cmepartnercheck.com for the latest published rules. It sends only the date of the rules it already has, never a partner, website or finding.
- If you connect your own Firecrawl account, Firecrawl receives the page addresses.
- An account is optional. It saves your rules, partner list and past findings. Checks never need it.

[Privacy](https://cmepartnercheck.com/privacy) | [Terms](https://cmepartnercheck.com/terms) | [Support](https://cmepartnercheck.com/support)

## What a finding means

Findings are for a person to review. They are not legal advice, an accreditation decision or proof of compliance. No accreditor has reviewed or endorsed this plugin.

## License

Free to use. All other rights are reserved by SCAD Group Inc. This is not open source: see [LICENSE](LICENSE).
