Thank you for your interest in contributing to OsmiCSX! From commenting on and triaging issues, to reviewing and sending PRs, all contributions are welcome. In this document, we'll cover the steps to contributing code to OsmiCSX.

If you are eager to start contributing code right away, we have a list of [good first issues](https://github.com/OsmiCSX/osmicsx/labels/good%20first%20issue) that contain bugs which have a relatively limited scope. Issues labeled [help wanted](https://github.com/OsmiCSX/osmicsx/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted+%3Aoctocat%3A%22+sort%3Aupdated-desc) are good issues to submit a PR for.

## Prerequisites
- You have [Node](https://nodejs.org/) installed at v8.3.0+ and [Yarn](https://yarnpkg.com/en/) at v1.2.0+.
- You are familiar with [Git](https://help.github.com/articles/set-up-git/).

## Development Workflow
### Clone Project
1. Clone this project by running `git clone -b development git@github.com:OsmiCSX/osmicsx.git`
2. Install dependencies by running `yarn install`
3. Build OsmiCSX by running `yarn build`

### Using on Local React Native Project
1. Init React Native project
2. Add osmicsx from local path, example:
```
yarn add <local-path-osmicsx>
```
__*__ Note: Don't forget to remove `node_modules` on osmicsx folder local if you're adding into react native project as dependency

## Testing your Changes
Tests help us prevent regressions from being introduced to the codebase. We recommend running `yarn test` or the platform-specific scripts above to make sure you don't introduce any regressions as you work on your change.

The GitHub repository is [continuously tested](https://github.com/OsmiCSX/osmicsx/wiki/Tests#continuous-testing) using GitHub Actions, the results of which are available through the Checks functionality on [commits](https://github.com/OsmiCSX/osmicsx/commits/master) and pull requests. You can learn more about running and writing tests in the [Tests wiki](https://github.com/OsmiCSX/osmicsx/wiki/Tests).

## License
By contributing to OsmICSX, you agree that your contributions will be licensed under the [LICENSE](https://github.com/OsmiCSX/osmicsx/blob/master/LICENSE) file in the root directory of the OsmiCSX source tree.