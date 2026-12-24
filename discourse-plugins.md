# Discourse plugins

Discourse maintains its own agent instructions and skills. Use those for how to write the code. This page covers what they leave out: whether to build a plugin at all, where it lives, and how it reaches a forum.

## Read first

Work from a checkout of [`discourse/discourse`](https://github.com/discourse/discourse), even when the plugin has its own repository, so the agent can search core and run the tests. On Marcus's machines it is `~/code/discourse/discourse`, with plugins and theme components beside it in `~/code/discourse/`.

1. `AI-AGENTS.md` in that checkout (`AGENTS.md` and `CLAUDE.md` link to it). It has the plugin rules and says which skill to load for each kind of work.
2. `.skills/` for the detail: migrations, services, settings, admin pages, frontend code and tests.
3. `docs/developer-guides/docs/04-plugins/` for the plugin tutorials.

Point to these files. Do not copy them into a plugin's own instructions, where they go out of date.

The checkout may be behind, or on someone's working branch. Run `git fetch origin`, then read current files with `git show origin/main:AI-AGENTS.md`. Do not switch or update a branch that is in use.

If a house-style rule conflicts with Discourse's instructions, follow Discourse's inside plugin code.

## Choose the smallest thing that works

1. **An existing setting, official plugin or maintained component.** Nothing to maintain.
2. **A theme component**, for changes to appearance or browser behaviour. An admin can install, update and remove it without rebuilding the forum.
3. **A plugin**, when the server has to do something: store data, enforce permissions, run jobs, add API endpoints or keep a secret.

Two things that look possible in a theme component but need a plugin:

- **A page with its own URL.** A client-side route can work when clicked, then fail on refresh or from a shared link.
- **Private data.** Everything in a theme component can be downloaded by visitors.

A plugin runs inside the forum's server process, and a broken one can stop the whole forum. Write down why a theme component was not enough.

## Create the plugin

Use Discourse's generator, which starts from the official [plugin skeleton](https://github.com/discourse/discourse-plugin-skeleton). It commits as it goes, and stops halfway in the Docker development container because no Git identity is set there. Pass yours in, from the Discourse checkout:

```bash
export GIT_AUTHOR_NAME="$(git config user.name)" GIT_AUTHOR_EMAIL="$(git config user.email)"
export GIT_COMMITTER_NAME="$GIT_AUTHOR_NAME" GIT_COMMITTER_EMAIL="$GIT_AUTHOR_EMAIL"
docker exec -u discourse -w /src \
  -e GIT_AUTHOR_NAME -e GIT_AUTHOR_EMAIL -e GIT_COMMITTER_NAME -e GIT_COMMITTER_EMAIL \
  discourse_dev bin/rake "plugin:create[discourse-example]"
```

Move the plugin beside the checkout and link it back, so it stays a separate repository:

```bash
mv plugins/discourse-example ../discourse-example
ln -s "$(realpath ../discourse-example)" plugins/discourse-example
d/shutdown_dev && d/boot_dev
```

The restart is needed for each new link. It interrupts anything else using that container, so check first.

Then:

- Fill in the `TODO` lines in `plugin.rb`.
- Update the lint rules, then let `bin/lint --fix` correct the generated files. On 24 December 2026 the skeleton pinned an older `rubocop-discourse` than core uses, so `bin/lint` stopped with "unrecognized cop". From the Discourse checkout: `docker exec -u discourse -w /src/plugins/discourse-example discourse_dev bundle update rubocop-discourse`.
- Set the licence and copyright holder. The skeleton ships Discourse's own MIT licence. See [licensing.md](licensing.md).
- Keep the skeleton's two workflows. One runs Discourse's plugin checks. The other creates the `d-compat/` branches that keep the plugin working on older Discourse releases.
- Add an `AGENTS.md` that says where the Discourse checkout is, links to this page, and records what is particular to this plugin.
- Keep the plugin switched off by default through its `enabled_site_setting`.

## Test

Run the checks from the Discourse checkout. The `d/` helpers need an interactive terminal, so agents should call `docker exec` directly:

```bash
docker exec -u discourse -w /src discourse_dev bin/rspec plugins/discourse-example/spec
docker exec -u discourse -w /src discourse_dev bin/qunit plugins/discourse-example/test/javascripts
docker exec -u discourse -w /src discourse_dev bin/lint plugins/discourse-example/plugin.rb
```

`bin/qunit` also needs the development server running, or `--standalone`. Browser tests, including system specs, need Discourse's own Chromium. Install it once in each new container:

```bash
docker exec -u discourse -w /src discourse_dev bundle exec mini_capybara_driver install chromium
gems="$(docker exec -u discourse -w /src discourse_dev bundle exec gem env gemdir)"
docker exec -u root -w /src -e HOME=/home/discourse -e GEM_HOME="$gems" -e GEM_PATH="$gems" \
  discourse_dev bundle exec mini_capybara_driver install-deps chromium
```

`d/shutdown_dev` removes the container, so repeat this after a restart. If `mini_capybara_driver` is missing, the checkout is older than December 2026.

Also check:

- Anonymous visitors, members and staff each see only what they should, including through the API.
- The forum works normally with the plugin switched off.
- Migrations run on a database that already has data.
- Interfaces meet [ui.md](ui.md).

## Install on a forum

A plugin is installed by cloning it in the `after_code` hook of `/var/discourse/containers/app.yml` and rebuilding:

```yaml
hooks:
  after_code:
    - exec:
        cd: $home/plugins
        cmd:
          - git clone https://github.com/discourse/docker_manager.git
          - git clone https://github.com/example/discourse-example.git
```

1. Install it on a demo forum first and test it there.
2. Get approval before changing a live forum. The rebuild takes it offline.
3. Check for a recent backup, and keep a copy of `app.yml`.
4. Rebuild, confirm the forum is serving pages, then switch the plugin on and test it.

If the rebuild fails, remove the plugin's `git clone` line and rebuild again. Removing a plugin leaves its database tables behind, so record what it creates.

Every later forum update fetches the plugin's newest code. Treat its default branch as production: merge only tested work.
