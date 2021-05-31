### 1. Create package.json file
### 2. Install packages
### 3. Uninstall packages
```sh
npm uninstall <package>
```

### 4. List installed packages
> This command will print to stdout all the versions of packages that are installed

```sh
npm ls
npm ls -g            // List packages in the global install
npm ls -g -depth 0   // Set max display depth of the dependency tree.
```

### 5. Check for outdated packages
```sh
npm outdated -g      // Check packages in the global install
```

### 6. Update installed packages
> This command will update 

```sh
npm update -g <package name>
```