* `sudo apt update`
* `sudo apt upgrade -y`
* `sudo apt autoremove`

Navigate to dev folder as kpos user: `cd /home/Projects/kpos`
Get latest code and gems updates: `git pull`
Deploy to localhost: `cap production deploy`

Error after deploying (`/var/log/apache2/error.log`):
```
stringio 3.1.7 already activated, but Gemfile requires 3.2.0
```

Passenger was loading a different Ruby/gem context than your CLI, mixing system and app gems.

APACHE2 should be configured to use the kpos user's ruby folder.

Fix: 
```
sudo nano /etc/apache2/sites-enabled/kpos.conf

Replace
PassengerDefaultRuby /home/deploy/.rbenv/shims/ruby
with
PassengerRuby /home/kpos/.rbenv/versions/3.4.2/bin/ruby
or
PassengerRuby /home/deploy/.rbenv/versions/3.4.2/bin/ruby
```
Downgraded stringio in the gemfile. Unable to start application Because the kpos folder still used 3.2.0.
New error appeared: `Permissions denied on /home/kpos/.rbenv/versions/3.4.2/bin/ruby`

Old fix: Added execute permission so www-data can traverse /home/kpos
New fix: Added read permissions on other users on /home/kpos: `chmod o+x /home/kpos`

The application loads without getting an apache error. 

## Updating passenger from 6.0.27 to 6.1.16
apt update was failing with `NO_PUBKEY D870AB033FB45BD1`
```
sudo apt install -y ca-certificates gnupg curl
curl -fsSL https://oss-binaries.phusionpassenger.com/auto-software-signing-gpg-key.txt   | sudo gpg --dearmor -o /usr/share/keyrings/passenger.gpg
sudo nano /etc/apt/sources.list.d/passenger.list
```
Replace existing with `deb [signed-by=/usr/share/keyrings/passenger.gpg] https://oss-binaries.phusionpassenger.com/apt/passenger noble main`
```
sudo apt update
sudo gpg --keyserver keyserver.ubuntu.com --recv-keys D870AB033FB45BD1
sudo apt install --only-upgrade passenger libapache2-mod-passenger

```

<hr>

🧩 4. Bundler git dependency failure (final blocker)
Error
bootstrap4-datetime-picker-rails is not yet checked out
Run `bundle install` first.
What changed

You cleaned and rebuilt bundler state, exposing a missing git checkout.

Affected directories
vendor/bundle
.bundle
/var/webapps/kpos/shared/bundle
tmp/cache
Root cause

A git-based gem dependency was partially installed or missing its checkout

🧩 5. Capistrano shared bundle state
Problem
/var/webapps/kpos/shared/bundle (stale, from Mar 2025)
Impact
Reused across deployments
Contained outdated gems / Ruby assumptions
Contributed to inconsistent gem resolution
Action
Removed or intended removal of:
shared/bundle
🧩 6. Final runtime environment
Ruby environment (confirmed)
Ruby: 3.4.2 (rbenv)
Passenger configured to use:
/home/kpos/.rbenv/versions/3.4.2/bin/ruby
Current failure state

Still failing due to:

Bundler git dependency state corruption
📦 Summary of impacted files / systems
🔧 Apache configuration
/etc/apache2/sites-enabled/* (SSL vhost)
PassengerRuby
Removed/updated PassengerDefaultRuby
📦 Application bundle state
Gemfile.lock
vendor/bundle/
.bundle/
/var/webapps/kpos/shared/bundle/ (removed)
tmp/cache/
🏠 System / permissions
/home/kpos (permission update for traversal)
/home/kpos/.rbenv/ (used by Passenger runtime)
🧠 High-level timeline
Passenger used wrong Ruby context → stringio mismatch
Ruby config fixed → exposed permission issue
Permissions fixed → exposed stale bundle + git dependency issues
Bundler state corrupted → app still fails to boot
🎯 Final state

You are now left with a single issue class:

❌ Bundler git dependency checkout is broken or incomplete

Everything else (Ruby, Passenger config, permissions) is now resolved.

<hr>

✅ 1. Standardize Ruby ownership (MOST IMPORTANT)
❌ Avoid
rbenv inside /home/kpos
mixing deploy, kpos, www-data
✅ Recommended

Use one deploy user only, e.g.:

deploy

And install Ruby via rbenv for that user:

/home/deploy/.rbenv/versions/3.4.2/
⚙️ 2. Fix Passenger configuration (clean + minimal)
Apache vhost:
PassengerEnabled on
PassengerAppEnv production
PassengerRuby /home/deploy/.rbenv/versions/3.4.2/bin/ruby
PassengerAppRoot /var/webapps/kpos/current
❌ Remove entirely:
PassengerDefaultRuby
RailsEnv

(These often cause ambiguity in modern Passenger setups)

📦 3. Kill Capistrano shared bundle (important)
In deploy.rb:
❌ REMOVE this pattern if present:
set :bundle_dir, shared_path.join('bundle')

or anything that persists bundles across deploys.

✅ Replace with:
set :bundle_path, -> { release_path.join('vendor/bundle') }
set :bundle_without, %w[development test].join(' ')
set :bundle_flags, '--deployment --quiet'
🚫 4. Never use shared bundle directory again
Ensure these are NOT used:
/shared/bundle
/shared/vendor_bundle
any persistent bundler cache between releases

Each release must be clean and isolated

📦 5. Fix git-based gems (your real failure point)
Problem you hit:
git gem is not checked out
Fix strategy options:
✅ BEST OPTION (recommended): avoid git gems

Replace:

gem "bootstrap4-datetime-picker-rails",
    github: "mfrederickson/bootstrap4-datetime-picker-rails"
with:
released gem version (if available)
or vendored local copy
⚠️ If you must use git gems:

Force deterministic installs:

bundle config set frozen true
bundle config set deployment true

And ensure Capistrano runs:

bundle install --redownload
🔐 6. Fix permissions correctly (safe model)
❌ Do NOT open /home/kpos

Instead:

Option A (best)

Move Ruby out of home entirely.

Option B (acceptable)

Only allow traversal:

chmod 711 /home/deploy
chmod -R 755 /home/deploy/.rbenv

Never use chmod 755 /home/user unless required.

🚀 7. Capistrano deploy configuration (clean model)
In deploy.rb:
set :deploy_to, "/var/webapps/kpos"

set :linked_dirs, %w[
  log
  tmp/pids
  tmp/cache
  tmp/sockets
  public/uploads
]
❌ Do NOT link:
vendor/bundle
.bundle
🧹 8. Deployment flow (correct order)

Capistrano should always do:

1. Checkout code
2. Install gems (fresh per release)
3. Precompile assets
4. Switch symlink to new release
5. Restart Passenger
🔄 9. Passenger restart strategy

Use:

touch tmp/restart.txt

NOT full Apache restart unless debugging.

🧪 10. Validation checks (add to deploy)

Add a post-deploy sanity check:

bundle check || bundle install
ruby -v
which ruby

And optionally:

bundle exec rails runner 'puts "boot ok"'
🧯 11. What this prevents (your exact issues)

This setup eliminates:

Ruby issues
wrong rbenv shim usage
system Ruby fallback
Passenger Ruby mismatch
Permission issues
no /home/kpos exposure
no Apache traversal problems
Bundler issues
no stale shared bundle
no partial git checkouts
no cross-deploy gem pollution
🧠 Final architecture (clean mental model)
Apache (www-data)
    ↓
Passenger
    ↓
/home/deploy/.rbenv Ruby (fixed path)
    ↓
/var/webapps/kpos/current (release-only bundle)
    ↓
vendor/bundle (fresh per deploy)