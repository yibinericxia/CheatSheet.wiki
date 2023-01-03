### Intro

wsl is the command invocation on the feature of [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/). See all options via the following command
```
wsl --help
```

### List (all) Linux distributions (with verbose)
```
wsl -l [-v] [--all]
```

### Change Linux distribution version, for example, update Ubuntu version from 1 to 2
```
wsl --set-version Ubuntu 2
```

### Show status
```
wsl --status
```

### Run docker/kubectl commands if they are installed in your WSL distribution
```
wsl docker ps
wsl kubectl get pods
```



