# Security and control

Letting an AI work on a live website is a big step. This plugin is built so that **the AI can only do what you've allowed, everything it does is recorded, and mistakes can be undone.**

---

## Three checks on every action

Every time the AI tries to do something, it has to pass three checks:

```text
  AI asks to do something
          │
          ▼
  ① Is this a real, approved WordPress user?   ── no ──▶ refused
          │ yes
          ▼
  ② Is this tool allowed for their role?       ── no ──▶ refused
          │ yes
          ▼
  ③ Could this user do it in wp-admin?         ── no ──▶ refused
          │ yes
          ▼
       Done, and logged
```

1. **The connection belongs to a real WordPress user.** When you connect an AI app, you log in to *your own* WordPress site and click *Allow access*. The app gets a secure pass that only works for that user, on that site. Passes that have expired, been revoked or belong to another site are refused.
2. **Role-based permissions.** In the **Agent Registry** you decide which tools each WordPress role can use. Tools a role isn't allowed are hidden from the AI and can't be used.
3. **WordPress's own permission checks.** Each action is checked exactly as if the user did it by hand in wp-admin, down to the individual post, page or comment. **The AI can never do more than the person who connected it.**

## The AI never sees your password

Sign-in uses **OAuth 2.1 with PKCE**, the same kind of secure sign-in behind "Sign in with Google". You type your password on your own WordPress login page, never in the AI app. You can revoke access at any time.

## You decide what the AI can do

- **Agent Registry:** create named agents and, for each WordPress role, tick exactly which tools are allowed. Everything is shown in one grid.
- **On/off switch for every tool:** turn any tool off for the whole site from the **Abilities** page.
- **Pause an agent** without losing its settings.
- **Signed out when a password changes:** if a person's password changes, or their account is removed, their AI apps are signed out. Whoever changes the password can choose to keep them connected. An email or role change keeps them connected. A signed-out app connects again once access is approved.
- **Revoke access instantly:** the **Connections** page shows who has an AI app connected, and lets you revoke one person, a selection, or everyone. Clicking **Revoke** on an agent works too. The AI app is cut off straight away.
- **New tools start switched off** when you update the plugin, so nothing new is allowed without your say-so.

**For example:** an Editor's AI can write and publish content but can't install plugins, and a Shop Manager's AI can update orders but can't change site settings.

## Mistakes are hard to make and easy to undo

- **Destructive actions need confirmation.** Every tool tells the AI whether it only reads or makes changes, and deleting things needs an extra confirmation.
- **Page lock.** If a page was changed after the AI read it (for example, a colleague edited it), the AI's edit is refused rather than overwriting their work.
- **Revisions.** Content changes save a revision, so you can roll any post back.
- **Safe theme editing.** Theme changes never go straight to your live site:
  - They go into a private **draft**.
  - Code is **checked for errors** before it's accepted.
  - You can **preview** the draft, and the site is tested before it goes live.
  - Publishing takes an **automatic backup**. If the site fails, **everything rolls back automatically**.
  - You can undo any publish later with one click.
  - Logo, site icon, Additional CSS and theme settings wait in the same draft, so you preview them before anything goes live.
- **Block-by-block editing.** The AI can change a single heading or button and leave the rest of the page exactly as it was.
- **Image edits keep the original.** Cropping, rotating and resizing can create a new image, or change one in place with the original kept so you can restore it.

## Everything is recorded

The **Activity Log** records every action, allowed or refused: who connected, which AI app, which tool, the result and the time. You can filter by agent, status, tool, user and date.

The **Dashboard** shows active agents, number of actions, success rate and response time at a glance.

## Protection against misuse

- **Prompt-injection detection:** watches for content that tries to trick the AI into doing something you didn't ask for.
- **Unusual-behaviour detection:** flags activity that doesn't look normal.
- **Rate limits:** stop any one AI app from making too many requests (enforced by the miniOrange Gateway).
- **Dangerous routes are always blocked:** plugin and theme installs and activations can never be granted through the REST API.
- **SVG files are cleaned:** on sites that accept SVG uploads, SVGs added by the AI have scripts, outside links and CSS that could load files from other sites removed. A drawing built to freeze the browser of whoever opens it is refused.
- **Theme code needs Theme File Editor permission:** the AI can list, read, search and outline theme files only for people WordPress lets use the Theme File Editor (administrators on a single site, super admins on a multisite network). Sites that switch theme file access off in `wp-config.php` stay switched off.
- **Private content stays private:** the AI never shows private posts, pages, products and comments, other people's drafts, unpublished items on custom post types, or comments on password-protected posts and editorial notes to someone who can't read them. List totals, media and pattern tools, posts linked from ACF fields and comment pages follow the same rule.
- **Wildcard REST grants stop short of sensitive routes:** a grant such as `GET /wp/v2/*` never reaches users, settings, plugins or themes. Those need a grant that names the route.
- **Protected content stays protected:** the content of a password-protected post is shown only to people who can edit it, and revision and autosave history, which holds unpublished edits, needs permission to edit the post.
- **Code is refused for users who can't add it:** if WordPress doesn't let a user add code such as scripts, iframes or `onclick` handlers, the AI's edits to posts, Elementor pages, custom fields and settings are refused too, and the AI is told why.
- **Your AI's pass stays private:** the connection token is never sent to other plugins' REST routes.
- **Multisite networks are kept apart:** plugin tools are offered only to people who can manage plugins for the network, and users who don't belong to a site can't be looked up from it. Only super admins can read the server details and the debug log or change the network's upload settings, and clearing caches on one site leaves the shared object cache alone.
- **Upload links are personal:** when the AI gives you a link to upload a file, it works only for your account, behind your normal sign-in.
- **Flags risky grants:** the role grid in **AI Agents** only offers abilities a role can actually use, and flags existing grants a role cannot use so you can turn them off, including abilities that need more than one capability. Abilities from WordPress and other plugins show which roles can use them.

## Business plan extras

- **Human approval:** sensitive actions wait for a person to approve them before they happen.
- **Data rules:** automatically hide emails, phone numbers, secrets and other sensitive data from the AI. You define the rules.

[See plans and pricing](https://plugins.miniorange.com/mcp-server-ai-policy-enforcement-wordpress#pricing)

## Moving your setup to another site

**Import / Export** lets you move your agents, permissions and settings to another site, or keep a backup before big changes. You review every change before it is applied, and you can undo the last import. Passwords, client secrets, access tokens and your license key are never written to the file.

## Where does my data go?

**If you send feedback when you deactivate the plugin,** it no longer includes your agents, connected apps or role permissions. It says how long the plugin has been active on your site.

The tools run, and every permission is checked, **on your own WordPress site**. Your AI app connects through the **miniOrange Gateway** (`gateway.miniorange.ai`). The gateway passes the AI's requests along to your site and applies rate limits. Connecting directly to your site's own address is no longer supported. Sign-in happens on your own WordPress site, sign-in codes are sent only to the gateway, and your password is never shared with the AI app.

## Reporting a security issue

Please see [SECURITY.md](../SECURITY.md).
