# Marketing Skills Bundle

A collection of 35 marketing skills for Claude Code: SEO, CRO, copywriting, paid ads, content strategy, email, and much more.

## Install a single skill

```bash
# Replace <skill-name> with the one you want (e.g. paid-ads, page-cro, seo-audit)
SKILL=paid-ads
mkdir -p ~/.claude/skills && \
curl -sSL "https://github.com/evgeniiakruglova/marketing-skills/archive/refs/heads/main.tar.gz" \
  | tar -xz --strip-components=2 -C ~/.claude/skills "marketing-skills-main/skills/$SKILL"
```

## Install all skills at once

```bash
git clone https://github.com/evgeniiakruglova/marketing-skills /tmp/marketing-skills && \
cp -r /tmp/marketing-skills/skills/* ~/.claude/skills/ && \
rm -rf /tmp/marketing-skills
```

## Skill list

| Category | Skill |
|-----------|-------|
| **Copywriting** | `copywriting`, `copy-editing`, `cold-email` |
| **CRO** | `page-cro`, `form-cro`, `popup-cro`, `onboarding-cro`, `signup-flow-cro`, `paywall-upgrade-cro`, `ab-test-setup`, `churn-prevention`, `analytics-tracking` |
| **SEO** | `seo-audit`, `ai-seo`, `programmatic-seo`, `schema-markup`, `site-architecture`, `competitor-alternatives` |
| **Content** | `social-content`, `content-strategy`, `lead-magnets` |
| **Advertising** | `paid-ads`, `ad-creative`, `creative-ads` |
| **Strategy** | `marketing-ideas`, `marketing-psychology`, `pricing-strategy`, `free-tool-strategy`, `referral-program`, `revops`, `launch-strategy`, `product-marketing-context` |
| **Funnels** | `email-sequence`, `sales-enablement` |
| **Design** | `superdesign` |
| **Utilities** | `notebooklm` |

## After install

Restart Claude Code. The skills will be picked up automatically from `~/.claude/skills/`.

## Credits

English translation of the original Russian skill bundle by [yasikvlad](https://github.com/yasikvlad/marketing-skills).
