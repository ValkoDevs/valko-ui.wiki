## Branch naming convention
The branch names should follow the following format:

`prefix/issue`

### Prefix:
Used to specify the type of changes we are pushing to this branch, allowed values are:
* **build**: Changes that affect the build system or external dependencies
* **ci**: Changes to our CI configuration files and scripts
* **docs**: Documentation only changes
* **feat**: A new feature
* **fix**: A bug fix
* **perf**: A code change that improves performance
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **test**: Adding missing tests or correcting existing tests

### Issue:
Used to link the related issue that the commit is based on. I.e: VUI-1
* Letters should be uppercase

## Commit Message convention
Commit messages should be in lowercase and follow the following format:

`prefix(scope): message [version]`

### Prefix:
Used to specify the type of commit that we are creating, allowed values are:
* **build**: Changes that affect the build system or external dependencies
* **ci**: Changes to our CI configuration files and scripts
* **docs**: Documentation only changes
* **feat**: A new feature
* **fix**: A bug fix
* **perf**: A code change that improves performance
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **test**: Adding missing tests or correcting existing tests

### Scope:
Optional, used to link the related issue that the commit is based on. I.e: vui-1

### Message:
A descriptive message of the work that is being committed
use the imperative, present tense: "change" not "changed" nor "changes"
don't capitalize the first letter
no dot (.) at the end

### Version
Optional, new version number if the commit includes a version change