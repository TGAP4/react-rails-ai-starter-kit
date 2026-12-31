# React Rails AI Starter Kit

Rails 8.1 + React + TypeScript starter. Vite via `vite_rails`, Bun for JavaScript, SQLite by default.

## Requirements

- Ruby 4.0.10
- Rails 8.1.4.1
- Bun 1.5.0

## Run locally

```bash
bin/setup
bin/dev
```

`bin/setup` installs gems, Bun packages, and prepares the database. `bin/dev` starts Rails and Vite.

Open [http://localhost:3000](http://localhost:3000).

## Deploy to Render

1. Push this repo to your Git provider.
2. In Render, create a Blueprint from `render.yaml`, or create a Ruby web service with:
   - Build command: `./bin/render-build.sh`
   - Start command: `./bin/rails db:prepare && ./bin/thrust ./bin/rails server`
3. Set `RAILS_MASTER_KEY` from `config/master.key`.

`db:prepare` runs in the start command so Free plans can migrate. Paid or multi-instance Postgres setups should use `preDeployCommand` instead.

SQLite on Render does not keep data without a paid plan. Free web services cannot attach a persistent disk, and the filesystem is otherwise ephemeral. To persist SQLite, upgrade to a paid plan, uncomment the disk in `render.yaml`, and point production SQLite at `/var/data/production.sqlite3` in `config/database.yml`.

## Switch databases

SQLite is active in `config/database.yml`. The `pg` gem is already installed.

To use Postgres:

1. Comment out the SQLite `production` block in `config/database.yml`.
2. Uncomment the Postgres `production` block, which reads `DATABASE_URL`.
3. On Render, uncomment the Postgres database and `DATABASE_URL` in `render.yaml`.
4. Locally, set `DATABASE_URL` and run `bin/rails db:prepare`.

Development and test can stay on SQLite.
