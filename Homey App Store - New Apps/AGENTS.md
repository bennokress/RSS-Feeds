# Homey App Store - New Apps Feed

## Locale-Agnostic URLs

App URLs are converted from locale-specific format to locale-agnostic:
- From: `https://homey.app/en-us/app/{id}/`
- To: `https://homey.app/a/{id}`

**Rationale:** Users clicking feed links are automatically redirected to their own locale's app store page.

## Community Forum as Channel Link

The feed's channel link points to `https://community.homey.app/c/apps/7` instead of the app store.

**Rationale:** Inoreader doesn't fetch channel icons directly and fails to pick up the Homey App Store favicon. However, it does pick up the Community Forum favicon. Since users rarely click the channel link anyway, this is a pragmatic workaround to get the icon to display correctly.
