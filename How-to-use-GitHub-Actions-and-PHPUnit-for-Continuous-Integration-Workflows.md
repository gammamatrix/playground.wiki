# Continuous Integration: Code Coverage with PHPUnit under GitHub Actions


In this example, we will be using a PHP package for the Laravel Framework: Playground Matrix

GitHub Actions can be a little tricky to set up, so before you begin, it might be best to simplify your workflow:
- Start with a single workflow file.
- Decide on the PHP version and PHPUnit version to test with first.
- Decide if you will only run unit tests of if you will also run feature and acceptance tests.

**NOTE:** *Feature and acceptance tests can be destructive to an environment, so either mock out APIs and/or set up [SQLite](https://www.sqlite.org/index.html) in your `phpunit.xml.dist`.*



# Create your workflow configuration

**DEV NOTE:** If you have no idea where to begin, go take a look at the GitHub Action Workflows for software libraries you use, they are publicly available. Regardless of the software language or application repository, there are many great examples out there with many Software agnostic GitHub packages, such as [peaceiris/actions-gh-pages@v3](https://github.com/peaceiris/actions-gh-pages), which I use to commit test information to a separate branch in the repository called `testing/develop` for the code coverage reports and badges on the [README.md (for playground-matrix)](https://github.com/gammamatrix/playground-matrix).
- See the contents of the `playground-matrix` of the `testing/develop` branch at: https://github.com/gammamatrix/playground-matrix/tree/testing/develop
-- never try to create a Pull Request on this branch. It gets updated by *peaceiris/actions-gh-pages* on builds.


You can give a different name for the configuration file.

```
.github/workflows/ci.yml
```


## Set the "name", "on", and "permissions" configuration

```yml
name: 'Tests: Playground'

on:
  push:
    branches: [ "develop" ]
  pull_request:
    branches: [ "develop" ]

permissions:
  contents: write
  pull-requests: write
  issues: write
  repository-projects: write
```

## Set up the build in the jobs

```yml
jobs:
  build:

    runs-on: ubuntu-latest

    steps:
```

Add your steps


# Going Deeper

## Open Source and Private Repositories

*A few notes about workflows:*

The possibilities of what you can do with GitHub Actions is limitless. But what most workflows have in common is that you would like them to complete successfully, as fast as possible. At a minimum, any type of build will take a few minutes to complete, and that is just to launch and clean up the action instance.

### For small teams or private organizations

You can get away with a single workflow file.

### For open source or enterprise level organizations

You will need to take advantage of the many features available, such as:
- GitHub Workflow Matrix feature to test multiple versions in a single workflow file.
- Cron build scheduling.
- Creating other workflows for handling deployments, documentation, releases and translations.


It may be helpful to enforce waiting to create a Pull Request until the branch is *dev ready* or *ready for review* to prevent tons of unnecessary builds. Commits to branches will not trigger builds if there is no Pull Request in GitHub.
- Depending on what SLA you have with GitHub, there are limits to the number of builds that can be done at a time.


## Integrating Slack into your workflow

See my tutorial: [How to Integrate Slack into GitHub Actions Workflows](How-to-Integrate-Slack-into-GitHub-Actions-Workflows)


# References and Notes

## Packages used in this workflow

- https://github.com/actions/checkout
- https://github.com/php-actions/phpunit
- https://github.com/php-actions/composer
- https://github.com/timkrase/phpunit-coverage-badge
- https://github.com/slackapi/slack-github-action
- https://github.com/peaceiris/actions-gh-pages
- https://github.com/gammamatrix/playground-matrix

## Links to Slack Documentation

- https://api.slack.com/apps
- https://app.slack.com/apps-manage/

## Links to live resources for playground-matrix

- https://github.com/gammamatrix/playground-matrix/blob/develop/phpunit.xml.dist

- https://github.com/gammamatrix/playground-matrix/blob/develop/.github/workflows/ci.yml


# Scratch Notes












