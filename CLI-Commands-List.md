```bash
mfy [commands]
```

### Options:
* **-V, --version** - output the version number
* **-h, --help** - output usage information

### Commands:
* **here** _[options]_ - Installs emvicify in the current project
  * **init** - _(alias)_

* **install** _[options]_ _name_ _[otherPackages...]_ - Installs an emvicify plugin
  * **i** - _(alias)_
  * **Options**
    * **-d, --save-dev** - Save as dev package
    * **-h, --help** - output usage information

* **add:controller** _name_ - Adds a new controller
  * **ac** - _(alias)_

* **add:router** _name_ - Adds a new router
  * **ar** - _(alias)_

* **add:middleware** _[options]_ _name_ - Adds a new middleware
  * **am** - _(alias)_
  * **Options**
    * **-a, --authentication** _name_ - Authentication middleware. Options: service, basic, jwt.
    * **-w, --with-overrides** - Overrides all parent methods. It works with --authentication option.
    * **-h, --help** - Output usage information

* **add:service** _name_ - Adds a new service
  * **as** - _(alias)_

