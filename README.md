# Blood Gears download site

## Put it online (once)
1. Make a GitHub account and turn on two-factor authentication.
2. Create a new PUBLIC repository, for example `bloodgears`.
3. "Add file" > "Upload files": upload everything in this folder. Commit.
4. Repository Settings > Pages > Source "Deploy from a branch" > branch `main`, folder `/ (root)` > Save.
5. After a few minutes the site is at https://YOURNAME.github.io/bloodgears/

## Release an update
1. Repository > Releases > "Draft a new release".
2. Tag: the version, for example `v1.4`. Write what changed.
3. Attach the new `.apk` file and press "Publish release".
The page then shows the new version by itself.

## Keep it yours
- Don't add collaborators: they could publish releases.
- NEVER upload BloodGears-source.zip or signing-key.pem here.
- Keep a private backup of the signing key. Updates must be signed with it.
