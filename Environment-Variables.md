```env
# Set to false if you want to enable the PWA while developing locally
# NOTE: this should not be disabled in other environments
NEXT_PUBLIC_DISABLE_PWA=true
# URL of your Supabase instance (start up supabase locally if you're making changes to the database)
NEXT_PUBLIC_SUPABASE_URL=
# Anon key of your Supabase instance (can be retrieved from either your terminal where you've started your Supabase
# instance or through the settings on Supabase)
NEXT_PUBLIC_SUPABASE_ANON_KEY=
# Tells Cypress where the website is hosted
CYPRESS_BASE_URL=http://127.0.0.1:3000
# How long Cypress should wait for action before failing a test
CYPRESS_TIMEOUT_SECONDS=12
# The number of test retires when running `cypress run`
CYPRESS_RETRY_MODE_RUN=2
```