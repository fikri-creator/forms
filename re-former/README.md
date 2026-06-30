# Re-Former — Odin Forms Project

A Rails 7 app implementing The Odin Project's **Forms** lesson: build a
`User` resource with full CRUD forms using Rails form helpers.

## Stack

- Ruby 2.7.8 (asdf)
- Rails 7.0.10
- SQLite 3 (`~> 1.4.4`)
- Bundler → `./vendor/bundle`

## What's inside

- `User` model with `username`, `email`, `password` — all required
- `UsersController` with `index`, `show`, `new`, `create`, `edit`, `update`
- Strong params via `params.require(:user).permit(:username, :email, :password)`
- Views built with `form_with` (model-backed, the modern replacement for
  `form_for` and `form_tag`)
- Validation errors re-rendered with the form (`status: :unprocessable_entity`)
- Flash messages for success / failure

## File map

```
app/
├── controllers/users_controller.rb
├── models/user.rb
└── views/users/
    ├── index.html.erb
    ├── show.html.erb
    ├── new.html.erb
    └── edit.html.erb
config/routes.rb           # resources :users; root "users#index"
db/migrate/*_create_users.rb
```

## Run it

```bash
DISABLE_SPRING=1 bundle exec rails db:migrate
DISABLE_SPRING=1 bundle exec rails server
# open http://localhost:3000
```

(`DISABLE_SPRING=1` sidesteps a Spring socket issue in this sandbox on first run.)

## Smoke test (HTTP)

```bash
# GET forms
curl -i http://localhost:3000/users/new
curl -i http://localhost:3000/users/1/edit

# POST via CSRF-aware curl
TOKEN=$(curl -s -c /tmp/c -b /tmp/c http://localhost:3000/users/new \
  | grep -oP 'name="authenticity_token"\s+value="\K[^"]+')
curl -i -c /tmp/c -b /tmp/c -X POST http://localhost:3000/users \
  --data-urlencode "authenticity_token=$TOKEN" \
  --data-urlencode "user[username]=bob" \
  --data-urlencode "user[email]=bob@example.com" \
  --data-urlencode "user[password]=hunter2"
# → 302 Found; bob now in DB
```

## Learning notes (Odin Forms lesson order)

1. **Plain-HTML form first** — write `<form action="/users" method="post">`
   by hand to learn what the helpers abstract away.
2. **`form_tag`** — same semantics, helper generates the markup.
3. **`form_for @user`** — model-backed; infers URL + HTTP verb from
   resource; auto-fills fields from `@user`.
4. **`form_with(model:)`** — what we use here; the unified API replacing
   both `form_tag` and `form_for` in Rails 5.1+.
