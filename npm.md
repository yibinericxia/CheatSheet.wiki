### Login and you can get auth token in .npmrc
```
npm login [--registry your.registry]
```

### List or edit (all) the config settings (with the defaults and in json format)
```
npm config list/ls [-l] [--json]
npm config edit [--global]
```

### Set configuration, for example strict-ssl to false or registry to your nexus repository url
```
npm config set strict-ssl=false
npm config set registry=https://your.nexus.repository.url
```

### Show the peer dependencies, set the ignore peerDependencies to allow installation
```
npm info package1 peerDependencies
npm config set legacy-peer-deps true
```

### Inspect a package (versions or url to its tarball, even download pack tarball for further check)
```
npm view packageName [versions]
npm view packageName dist.tarball
npm pack packageName[@<version>]
```

### Install (without saving to dependencies) a package and any packages it depends on (force to fetch remote resources), via your registry url instead of one in .npmrc
```
npm install [--no-save] [--force/--prefer-online] [package1] [@scope/package2] 
npm install --registry=https://your.registry.url package
## update package1 version in package-lock.json/package.json
npm install --package-lock-only package1[@version]
```

### Remove a package from node_modules (not from package.json or package-lock.json)
```
npm uninstall [--no-save] [package1] [@scope/package2] 
```

### Create symbolic link globally, or to a package or a package folder
```
npm link [<package-spec1>] [<package-spec2>] 
npm link [/path/to/folder]
```

### Remove symbolic link globally, or to a package or a package folder (not from node_modules) 
```
npm unlink [--no-save] [<package1>] [<package2>] 
npm unlink [/path/to/folder]
```

### Uninstall the linked packages
```
npm rm [--global] [<package1>] [<package2>] 
```

### Show the linked packages, all dependencies or one particular package dependency tree
```
npm ls [--global] --link=true
npm ls --all
npm ls pkgName
```

### Show vulnerabilities and fixes
```
npm audit --json
```
### References:

* cross-env : https://www.npmjs.com/package/cross-env