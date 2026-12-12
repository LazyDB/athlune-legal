# Athlune legal centre

This folder is the complete standalone GitHub Pages site. It contains the privacy policy, terms of use and account deletion instructions. It uses the official Athlune wordmark, local CSS and no scripts, forms, third-party assets or cookies set by the site.

## Preview

Run the following command from this folder.

```sh
python3 -m http.server 8020 --bind 127.0.0.1
```

Open `http://127.0.0.1:8020/`. The four draft pages can also be opened directly from disk.

## Before publishing

Dipesh supplied `dipeshbaral2016@gmail.com` as the contact for privacy, support and account deletion. Confirm the mailbox is monitored, run a synthetic deletion request through the full workflow, and confirm whether the public operator name should include a full legal name or business details. Confirm the following disclosures before approving the site.

- Supabase hosting region, likely countries for processing or disclosure, and the operator’s production email delivery provider. Check the production project, provider agreements, support access arrangements and subprocessors.
- Retention of cloud backups, provider and security logs, deletion and support correspondence, and any legal retention exceptions. State when copies expire or how an affected user can obtain the details.
- Intended audience, account age eligibility, distribution markets and how to handle a child’s information. The app describes its guidance as intended for adults.
- The policy and terms effective date, both version identifiers, and the final text. The draft proposes `1.0.0` for each document. Review whether the Australian Privacy Act applies to the operator, including health information and small business rules, and record whether any automated decisions significantly affect users’ rights or interests.

Replace every `review-note` paragraph with confirmed information where applicable. Replace the draft banners and proposed version copy with the effective date and actual release version. Change `athlune-legal-status` from `draft` to `approved` in all four files and remove each `noindex, nofollow` meta tag. Update the version meta tag on each versioned document if the approved version changes. Retain a dated copy or Git release tag for each version the app references. GitHub Pages hosts only static pages. Keep user requests and account credentials out of GitHub issues and commits.

## Publish a separate GitHub Pages repository

1. After Dipesh approves the documents and public visibility, create a **new public** repository named `athlune-legal` under the approved GitHub owner. Leave the application repository’s visibility as it is. Use an empty repository so the first push has a clean history.
2. From the application repository root, stage only the following files in a fresh temporary Git directory. Inspect the list before pushing.

   ```sh
   legal_stage=$(mktemp -d)
   mkdir -p "$legal_stage/assets"
   cp athlune-legal/index.html athlune-legal/privacy.html athlune-legal/terms.html \
      athlune-legal/delete-account.html athlune-legal/styles.css athlune-legal/README.md \
      athlune-legal/.nojekyll "$legal_stage/"
   cp athlune-legal/assets/athlune.svg athlune-legal/assets/favicon.png "$legal_stage/assets/"
   cd "$legal_stage"
   git init -b main
   git add -- .nojekyll index.html privacy.html terms.html delete-account.html styles.css README.md assets/athlune.svg assets/favicon.png
   git diff --cached --name-only
   git commit -m "Publish Athlune legal documents"
   git remote add origin "https://github.com/$github_owner/athlune-legal.git"
   git push -u origin main
   ```

   Set `github_owner` to the approved GitHub username or organisation before running these commands. If you use GitHub CLI, create the repository with the following commands after preparing the first commit. This replaces browser repository creation and the two Git commands that add and push the remote.

   ```sh
   gh auth status
   gh repo create "$github_owner/athlune-legal" --public --source=. --remote=origin --push
   ```

3. In the new repository, go to **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/ (root)**, and save. Wait for the Pages deployment to succeed. Enable **Enforce HTTPS**.
4. Copy the URL shown by Pages into `pages_base` without a trailing slash. Test from a signed-out browser and from a different network. Check the logo, navigation and email action, and confirm that the expected site and document versions load in Android’s browser. The GitHub Pages project URL normally ends in `/athlune-legal`.

   ```sh
   verify_dir=$(mktemp -d)
   for page in index privacy terms delete-account; do
     curl --fail --silent --show-error --location --proto '=https' --proto-redir '=https' \
       "$pages_base/$page.html" --output "$verify_dir/$page.html" || break
     rg -q '<meta name="athlune-legal-status" content="approved">' "$verify_dir/$page.html" || break
     printf '%s verified\n' "$page"
   done
   rg 'athlune-legal-version' "$verify_dir/privacy.html" "$verify_dir/terms.html"
   ```

   All four pages must verify, with status 200 and the expected Athlune content. Use the absolute privacy URL in Play Console, the absolute deletion URL in the Data safety form, and update the Data safety and Health apps declarations. [GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [GitHub Pages HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https) · [Google Play user data](https://support.google.com/googleplay/android-developer/answer/10144311) · [Google Play account deletion](https://support.google.com/googleplay/android-developer/answer/13327111) · [Google Play health apps declaration](https://support.google.com/googleplay/android-developer/answer/14738291)

## Configure Athlune

In the **application repository**, use these names in the existing environment for both local Metro and the appropriate named EAS environment. Supply the verified published values, with the exact version from each document. A version is three dot-separated numeric components, each one to four digits long.

| Variable | Value |
| --- | --- |
| `EXPO_PUBLIC_ATHLUNE_PRIVACY_URL` | Absolute public HTTPS URL for `privacy.html` |
| `EXPO_PUBLIC_ATHLUNE_TERMS_URL` | Absolute public HTTPS URL for `terms.html` |
| `EXPO_PUBLIC_ATHLUNE_ACCOUNT_DELETION_URL` | Absolute public HTTPS URL for `delete-account.html` |
| `EXPO_PUBLIC_ATHLUNE_PRIVACY_VERSION` | Approved privacy version, such as `1.0.0` |
| `EXPO_PUBLIC_ATHLUNE_TERMS_VERSION` | Approved terms version, such as `1.0.0` |

Keep the existing `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` for that environment. The bundle and native manifest must point to the same project. With the matching environment values in the gitignored application `.env`, restart Metro with `npm run dev -- --clear`. For EAS, use the project’s **Environment variables** dashboard to create or update the five keys with **Plain text** visibility. Select **development** for the development profile, **preview** for staging, and **production** for the preview APK and production store profiles. Each environment’s documents must describe its actual backend. To align a local development session with EAS, use `mktemp` to create a private destination and pull with `eas env:pull --environment development --path "$athlune_env_file"` (set `athlune_env_file` to that destination) and reconcile the relevant keys with the existing local file. The mobile bundle reads public values at export or Metro startup. [EAS environment variable management](https://docs.expo.dev/eas/environment-variables/manage/)

Review and apply the legal acceptance migration on the explicitly authorised hosted Supabase project before releasing the new sign-up bundle. Verify the existing RLS, private bucket, Edge deletion function, verification settings, callback URLs and SMTP delivery on that project. The app saves the linked versions in Supabase Auth sign-up metadata. The migration records them with a database timestamp and keeps that receipt stable if the account updates its Auth profile. It tracks registration by the app and does not retrofit receipts for existing users. Review public calls to Supabase Auth and configure Auth abuse controls for the project as a separate release check.

A matching development APK can load the new bundle from Metro after restart. This checkout has no Expo Updates URL. An installed standalone APK uses the bundled configuration and will need a replacement APK built with the approved values. A Google Play release needs a new AAB.

## Test draft registration locally

Use a disposable local Supabase stack with Mailpit and synthetic accounts. The mobile app expects a trusted HTTPS backend. On Android, use a local HTTPS proxy and an emulator or dedicated test client that already trusts its certificate. The app’s runtime configuration accepts `https://127.0.0.1:<port>` and a disposable publishable key for that stack. Forward the port with `adb reverse tcp:<port> tcp:<port>` and forward `tcp:8020` the same way while the draft site preview is running.

In the local Metro shell, set `EXPO_PUBLIC_ATHLUNE_LOCAL_LEGAL_DRAFTS=1`, point the three URL variables above to the corresponding pages under `http://127.0.0.1:8020/`, and run `npm run dev -- --clear`. Set the local Supabase URL and publishable key in that same shell so Metro and the manifest agree. The dev package’s Metro development bundle, the loopback backend, and the flag are all required. Draft acceptances get the separate `draft-3.0.2` version automatically. Keep that flag local to the Metro shell. The release bundle rejects loopback legal links even if the flag is set.

## References

- [OAIC Australian Privacy Principles](https://www.oaic.gov.au/privacy/australian-privacy-principles/read-the-australian-privacy-principles)
- [OAIC Privacy Policy Guide](https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/more-guidance/guide-to-developing-an-app-privacy-policy)
- [ACCC Consumer Rights and Guarantees](https://www.accc.gov.au/consumers/buying-products-and-services/consumer-rights-and-guarantees)
- [Google Play Android health permissions](https://support.google.com/googleplay/android-developer/answer/12991134)
