# Notes

## Disable asking github user name
```
git remote -v

origin  https://github.com/github_username/repository.git (fetch)
origin  https://github.com/github_username/repository.git (push)

git remote set-url origin https://github_username@github.com/github_username/repository.git

git remote -v

origin  https://github_username@github.com/github_username/repository.git (fetch)
origin  https://github_username@github.com/github_username/repository.git (push)
```

## Disable asking github password (insecure method)

```
git remote set-url origin https://github_username:github_password@github.com/github_username/repository.git

git remote -v

origin  https://github_username:github_password@github.com/github_username/repository.git (fetch)
origin  https://github_username:github_password@github.com/github_username/repository.git (push)
```

## Disable GUI password form

`git config --global core.askPass ""`
