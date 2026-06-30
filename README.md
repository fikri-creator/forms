# Forms — The Odin Project

This workspace collects my solutions to The Odin Project's **Forms** lessons.

## Projects

### [`re-former/`](re-former/)

A Rails 7 app implementing the **Re-Former** lesson: build a `User`
resource with full CRUD forms (new / create / edit / update), strong
parameters, validations, and CSRF protection — see
[re-former/README.md](re-former/README.md) for details.

```bash
cd re-former
bundle install
bundle exec rails db:migrate
DISABLE_SPRING=1 bundle exec rails server
# → http://localhost:3000
```

## Toolchain

- Ruby 2.7.8 (asdf — see `.tool-versions`)
- Bundler → `./vendor/bundle` per-project
