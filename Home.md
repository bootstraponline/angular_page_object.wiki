Notes about protractor / angular testing.

--

[Protractor's Element Explorer](https://github.com/angular/protractor/blob/master/docs/debugging.md)

- `webdriver-manager update` Install webdriver jar
- `protractor --elementExplorer` Start protractor repl
- `.exit` Exit REPL session

Known Issues:

- [protractor element explorer requires node v0.10.30](https://github.com/angular/protractor/issues/1890)
- [node >0.10.30 is broken and 0.12 doesn't work at all](https://github.com/angular/protractor/issues/1970#issuecomment-89371944)


Use [nvm](https://github.com/creationix/nvm) to manage node versions

- `brew install nvm` now update `~/.bash_profile` as instructed
- `nvm install v0.10.30` Install proper version of node