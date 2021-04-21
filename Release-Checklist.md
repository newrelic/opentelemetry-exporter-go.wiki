## 1. Track the release ##
Is there a release issue in GitHub Issues? If not, make one.

## 2. Pre-release Checks ##
* Ensure any new functionality has been tested against our regions: production, staging, and the EU. Save notes of the results of this testing in the release GitHub issue for later review. Here are good accounts to use:
    * https://rpm.newrelic.com/accounts/33 (production)
    * https://staging.newrelic.com/accounts/10080233/applications (staging)
      * NEW_RELIC_METRIC_URL=https://staging-metric-api.newrelic.com/metric/v1
      * NEW_RELIC_TRACE_URL=https://staging-trace-api.newrelic.com/trace/v1
    * https://rpm.newrelic.com/accounts/2280439 or https://rpm.eu.newrelic.com/accounts/1948205 (eu)
      * NEW_RELIC_METRIC_URL=https://metric-api.eu.newrelic.com/trace/v1
      * NEW_RELIC_TRACE_URL=https://trace-api.eu.newrelic.com/trace/v1
* Make sure the examples/server/main.go example program runs, checking to make sure the data appears in the New Relic UI.
* Update README.md and http://docs.newrelic.com to reflect any changes in this release.

## 3. Final Release PR ##
* Changelog
    * Add a new section header to the top of [CHANGELOG.md](https://github.com/newrelic/opentelemetry-exporter-go/blob/master/CHANGELOG.md)
    * Move entries from "Unreleased" to your new section, and create new entries for undocumented PRs and issues.
    * Add the new release to the index at the bottom of the page.
* Change the number in exporter.go:
    * Example `version          = "0.18.0"`
* Change the version number of the OpenTelemetry for Go library in the README.md to the one you're using in the go.sum file.
* Make the PR, then review the release notes with your Product Manager and have them make changes/corrections.
* Final review and merge the PR into `master`

## 4. Link Check ##
* Check all of the links in the changelog and godocs.  While they should all have been tested if possible before, some links can't be tested until you have published to GitHub.  

## 5. Tag ##
* Tag that last commit with the prefix "v"
    * Example:  `git tag v1.0.0 9191db2`
* Push the release tag
    * Example: `git push --tags`

## 6. GitHub Release ##
* Add the release notes to the GitHub release. Go to [Releases > Draft a new release](https://github.com/newrelic/opentelemetry-exporter-go/releases/new), put in the release notes, and mark it with the tag for the release.

## 7. Cleanup ##
* Check to make sure any documentation changes associated with the PRs are released to the public.
* Close all public PRs that have just been released.

## 8. Announce ##
* Announce the release in #go-agent and #opentelemetry slack rooms to accrue all the emojis.
* Communicate bug fixes and new features to the customers who have requested them. Go through support tickets, GitHub Issues, etc. and let people know to try the new exporter to fix their troubles. Make sure your Product Manager does this too, they may have had requests you don't know about.

## 9. Monitor Use ##
* TODO: figure out the best way to monitor usage.
