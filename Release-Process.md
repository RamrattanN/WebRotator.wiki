# Release Process

Use the checklist to prepare a release.

1. Validate locally.
php -l WebRotatorV1.15.php
php -S 127.0.0.1:8080
  
Visit the page and test the controls.  

2. Update `CHANGELOG.md` and bump the base version string in the PHP file if code changed.  
3. Commit to main.  Tag the release.  

git tag -a v1.15 -m "WebRotator 1.15"
git push origin v1.15

4. Draft a GitHub release from the tag.  Paste the matching changelog entry.  
5. Upload the PHP file to the server and verify the footer shows the expected version and configuration tag.

See `RELEASE_CHECKLIST.md` in the repo for the full list.
