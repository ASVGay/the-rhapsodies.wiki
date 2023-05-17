https://github.com/ASVGay/the-rhapsodies/pull/56  
_This PR will set up Cypress with [cypress-firebase](https://github.com/prescottprue/cypress-firebase/) for E2E or
component testing._

- Use cy:open to run the tests in the GUI and cy:run to run the tests in your CLI.
- Before starting Cypress make sure to have done the following:

1. Go to Authentication page of the Firebase Console and select an existing user to use as the testing account or create
   a new user. This will be the account which you use to login while running tests.
2. Get the UID of the account you have selected and add it to your .env file with the name TEST_UID
3. Insert the email and password of this account to your cypress.env.json file with the names user_email, and
   user_password.
4. Insert the email and password of an account with the additional user property of isFirstLogin to true to the
   cypress.env.json file with the names user_first_time_email and user_first_time_password.
5. Generate and download a service account as described
   in [the firebase-admin setup documentation](https://firebase.google.com/docs/admin/setup#initialize-sdk). Save this
   to a local file called serviceAccount.json. Make sure YOU DO NOT COMMIT THIS FILE (it is already in the .gitignore).
   Then set an environment variable name GOOGLE_APPLICATION_CREDENTIALS with the value being the complete path to the
   serviceAccount.json

You can now use the following commands in your tests:
https://github.com/prescottprue/cypress-firebase/#docs

**Packages that will be installed:** cypress, cypress-firebase, dotenv.

### Links

* [Set up Supabase CLI](https://supabase.com/docs/guides/cli/managing-environments)   
  Note: You must have docker installed and running.
* [Auth helpers for Next.js](https://supabase.com/docs/guides/auth/auth-helpers/nextjs)

### Generating TypeScript types

* Run `supabase gen types typescript --local > src/types/database.types.ts`
* Change the file encoding from `UTF-16LE` to `UTF-8` (because of https://github.com/supabase/supabase/issues/9215)

### Supabase client

For [row level security](https://supabase.com/docs/learn/auth-deep-dive/auth-row-level-security) to work properly when
fetching data client-side, you need to make sure to use the supabaseClient from the useSupabaseClient hook and only run
your query once the user is defined client-side in the useUser()
hook. [[source]](https://supabase.com/docs/guides/auth/auth-helpers/nextjs#browser-client)