Výpis obsahu objektu `github` podle YT videa [Twitch Stream - GitHub Actions - Concurrency](https://www.youtube.com/watch?v=XxufR0fjj8Y&list=PLiO7XHcmTsleGRnjT2o0ILzXUkzFJ87eR&index=4&t=2460s&ab_channel=MickeyGousset):

```yml
name: Pylint

on: [push,workflow_dispatch]

jobs:
  build:
    runs-on: windows-latest
    strategy:
      matrix:
        python-version: ["3.8", "3.9", "3.10"]
    steps:
    - name: Dump GitHub Context
      env:
        GITHUB_CONTEXT: ${{ toJson(github) }}
      run: echo "$GITHUB_CONTEXT"
```
---

Aby se buildoval pouze nejnovější commit na branchi a starší se zrušili []():

```yml
name: Concurrency PR

on:
  pull_request:
    branches: [ main ]

concurency:
  group: test-on-pr-${{ github.head_ref }}
  # group: build-and-test
  cancel-in-progress: true
```