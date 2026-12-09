# Changelog

## v1.1.0, 9 December 2026
First tagged release, and the first version bump since 1.0.0 in April: installs that cached 1.0.0 never got the changes below. Releases are now created by CI when `plugin.json`'s version moves (see [RELEASING.md in claude-skills](https://github.com/ombulabs/claude-skills/blob/main/RELEASING.md)).
- Detect the project's test runner (rspec, `bin/rails test`, parallel_rspec, turbo_tests, `bin/test`) instead of assuming RSpec; the `bundle exec rspec` snippets are now illustrative. (#15)
- Setup copies `Gemfile.lock` to `Gemfile.next.lock` before installing the next dependencies, so only the upgraded gem and its dependencies change. (#7)
- Cleanup keeps the versions tested during the upgrade: `mv Gemfile.next.lock Gemfile.lock` instead of deleting it and re-resolving with `bundle install`. (#6)
- Step 0's check that deprecation warnings are not silenced now also sweeps `.rspec`, `spec/.rspec`, `spec/spec_helper.rb`, `spec/rails_helper.rb`, `spec/support/`, `Rakefile` and `lib/tasks/`, not only `config/`. (#20)
- `next_rails` must sit at the Gemfile root, and `load_defaults` stays out of dual-boot.
- Renamed `reference/` to `references/` per the Agent Skills specification. (#10)

The entries below were listed as v1.1 in April but never released under that version; they also ship in v1.1.0.

## v1.1 (never released, shipped in v1.1.0), 24 April 2026
- Swapped the canonical NextRails.next? example across the skill to `ActionController::TestRequest.new` → `TestRequest.create` at Rails 4.2 → 5.0: `new` takes optional `env` on 4.2 but requires 2 non-optional args on 5.0, and `create` doesn't exist on 4.2 — each side raises on the other. Updated SKILL.md, README.md, `references/code-patterns.md`, `workflows/cleanup-workflow.md`, and `examples/basic-setup.md`.
- Previously replaced the `fixture_path`/`fixture_paths` and `serialize coder:` examples (both backwards-compat deprecations that don't require a conditional) with a genuine breaking change. (#2)
- Added a new "When NOT to Branch: Deprecations" section in `references/code-patterns.md` using `fixture_path` → `fixture_paths` as the counter-example, so readers learn that deprecations are unconditional migrations — not `NextRails.next?` conditionals.
- Broadened the "no feature detection" rule to call out `defined?` and `const_defined?` alongside `respond_to?`.
- Standardized on `NextRails.next?` polarity across the skill (removed the "`.current?` is also fine" clause from `CLAUDE.md`).
- Added invariant #7 in `CLAUDE.md`: only branch for genuine breaking changes.
- Removed the `session_store` and `Sidekiq` examples that didn't survive invariant #7 — both were either cosmetic config differences (session_store) or ambiguous across intra-major gem versions (`default_worker_options` is a deprecated alias on Sidekiq 6.5+, so the example only held for Sidekiq ≤ 6.4 → 7.0).

## v1.0 — 04 March 2025
- Initial release as standalone skill (extracted from `rails-upgrade` skill)
- Setup workflow for dual-boot using `next_rails` gem
- Cleanup workflow for post-upgrade removal
- Reference materials: code patterns, CI configuration, Gemfile examples
- Critical gotcha: always use `NextRails.next?`, never `respond_to?`
- Added `/dual-boot` slash command with version argument support
