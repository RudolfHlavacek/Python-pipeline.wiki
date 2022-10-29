Výpis obsahu objektu `github` podle YT videa ![Twitch Stream - GitHub Actions - Concurrency](https://www.youtube.com/watch?v=XxufR0fjj8Y&list=PLiO7XHcmTsleGRnjT2o0ILzXUkzFJ87eR&index=4&t=2460s&ab_channel=MickeyGousset):

```yml
steps:
    - name: Dump GitHub Context
      env:
        GITHUB_CONTEXT: ${{ toJson(github) }}
      run: echo "$GITHUB_CONTEXT"
```