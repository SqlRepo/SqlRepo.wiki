SqlRepo is currently available as two NuGet packages

+ SqlRepo
+ SqlRepo.SqlServer

Unless you are extending the core SqlRepo components or adding an implementation for a new platform you are unlikely to need to install the SqlRepo package.  Generally you will install a specific implementation of SqlRepo through the NuGet package manager tools or with a command like this:
```
    Install-Package SqlRepo.SqlServer
```

Implementations like SqlRepo.SqlServer will automatically install the SqlRepo package through dependencies.  However if you do need to install just the core components then this command will do it for you:
```
    Install-Package SqlRepo
```

If you are using dotnet-cli then one of the following should work for you;
```
    dotnet-install-package SqlRepo.SqlServer
```

or

```
    dotnet-install-package SqlRepo
```
