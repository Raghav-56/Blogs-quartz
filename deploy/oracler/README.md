# Deploying blog.raghav56.tech to oracler

`.github/workflows/deploy-blog.yaml` builds the site on every pull request and every push to `v5`. It publishes only when the repository variable `BLOG_DEPLOY` is `true`. The publishing path copies the portfolio's: a GitHub runner joins the tailnet, logs in as `deploy`, and pipes the built site to a root-owned script that writes to `/var/www/blog.raghav56.tech`.

| File                  | Installed as                                  |
| --------------------- | --------------------------------------------- |
| `deploy-blog`         | `/usr/local/sbin/deploy-blog`                 |
| `sudoers-deploy-blog` | `/etc/sudoers.d/deploy-blog`                  |
| `blog.raghav56.tech`  | `/etc/caddy/sites-enabled/blog.raghav56.tech` |

These are installed by hand. Changing them here changes nothing on the server.

## Switch it on

Do these in order. Nothing is published until step 4.

### 1. Tailscale: trust this repository

Open [Trust credentials](https://console.tailscale.com/admin/settings/trust-credentials), choose **Credential**, then **OpenID Connect**:

- Issuer: GitHub (`https://token.actions.githubusercontent.com`)
- Subject: `repo:Raghav-56@142162663/Blogs-quartz@1346389278:environment:production`
- Scope: **Auth Keys > Write**, tag `tag:ci`

Copy the subject exactly. This repository uses GitHub's newer format with numeric IDs, so the shorter form used for `raghav56.tech` does not work here. Keep the Client ID and Audience for step 3. Neither is a secret.

### 2. oracler: install the files

```sh
cd /home/ubuntu/raghav/websites/blog-quatz && git switch v5 && git pull --ff-only
sudo install -d -o ubuntu -g ubuntu -m 775 /var/www/blog.raghav56.tech
sudo install -o root -g root -m 755 deploy/oracler/deploy-blog /usr/local/sbin/deploy-blog
sudo install -o root -g root -m 440 deploy/oracler/sudoers-deploy-blog /etc/sudoers.d/deploy-blog
sudo visudo -c
sudo cp -an /etc/caddy/sites-enabled/blog.raghav56.tech /etc/caddy/backups/blog.raghav56.tech.bak
sudo cp deploy/oracler/blog.raghav56.tech /etc/caddy/sites-enabled/blog.raghav56.tech
~/.hermes/scripts/caddy-reload.sh
```

The last command validates the whole Caddy config and reloads only if it passes. The blog still returns 404 until step 4.

### 3. GitHub: production environment, limited to v5

```sh
R=Raghav-56/Blogs-quartz
gh api -X PUT repos/$R/environments/production --input - <<< '{"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}'
gh api -X POST repos/$R/environments/production/deployment-branch-policies -f name=v5
gh variable set TS_OAUTH_CLIENT_ID -R $R --env production --body '<Client ID>'
gh variable set TS_AUDIENCE -R $R --env production --body '<Audience>'
```

### 4. Turn it on and publish

```sh
R=Raghav-56/Blogs-quartz
gh variable set BLOG_DEPLOY -R $R --body true
gh workflow run deploy-blog.yaml -R $R --ref v5
```

The run ends by checking that the live site serves the commit it built. After that, every merge to `v5` publishes.

## Turn it off or roll back

- Stop publishing: `gh variable set BLOG_DEPLOY -R Raghav-56/Blogs-quartz --body false`. The current site stays up.
- Undo a bad post: revert the commit on `v5`. The next run publishes the earlier version.
- Undo the Caddy change: copy `/etc/caddy/backups/blog.raghav56.tech.bak` back over the live file and run the reload script. That restores a site that returns 404.

## Access this grants

`tag:ci` may log in to oracler only as `deploy`. That account can also publish the portfolio and its API, and code deployed there can read the API's secrets. A workflow on `v5` in this repository could do so too. Only `v5` can use the `production` environment, and the job that installs npm packages has no tailnet access.

Once it is live, add an identity and a Grant for this repository in the fleet inventory, and list `deploy-blog` in its `deploy` account notes.
