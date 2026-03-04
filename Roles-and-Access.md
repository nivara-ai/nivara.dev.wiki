# Roles and Access

Supported user roles:

- `admin`
- `team_tech`
- `team_business`
- `external`

## Visibility Rules

- `admin`, `team_tech`, `team_business`: full product list in dashboard
- `external`: only products granted through `product_access`

Detail page permissions:

- Architecture + repository links: `admin`, `team_tech`
- Pitch content: `admin`, `team_business`
- Demo links: all approved users

## Approval Gate

Users must have `user_profiles.approved = true` to access dashboard content.
