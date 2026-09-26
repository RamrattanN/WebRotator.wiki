# Release Process

No GitHub Release is currently published. The current [`WebRotatorV1.15.php`](https://github.com/RamrattanN/WebRotator/blob/main/WebRotatorV1.15.php) is available in the repository.

For a future release:

1. Run `php -l WebRotatorV1.15.php` and test the page locally with `php -S 127.0.0.1:8080`. Verify the controls and footer.
2. Update `CHANGELOG.md` and the PHP version string if appropriate.
3. Open a pull request to the protected `main` branch and complete required review and checks before merging.
4. Tag the merged commit, then publish a GitHub Release with the matching changelog notes and downloadable file if intended.
5. Deploy the PHP file and verify the displayed version and configuration tag.

There is currently no `RELEASE_CHECKLIST.md` in the repository.