## :octocat: Directory structure :octocat:

```
../repo
├── Makefile
├── bin # source code
│   ├── global-libraries
│   │   ├── bin # source code
│   │   │   ├── createstructure.hpp
│   │   │   ├── createstructure_debian # debian control code.hpp
│   │   │   ├── createstructure_emoji.hpp
│   │   │   ├── createstructure_help.hpp
│   │   │   ├── createstructure_inputs.hpp
│   │   │   ├── createstructure_login.hpp
│   │   │   ├── createstructure_memory.hpp
│   │   │   ├── createstructure_positive.hpp
│   │   │   ├── createstructure_setting.hpp
│   │   │   ├── createstructure_split.hpp
│   │   │   ├── cryptation.hpp
│   │   │   ├── inputs.hpp
│   │   │   ├── json.hpp
│   │   │   ├── rest.hpp
│   │   │   └── sleep.hpp
│   │   ├── docs # documentation
│   │   │   ├── CHANGELOG.md
│   │   │   ├── LICENSE
│   │   │   ├── README.md
│   │   │   └── dependeces.svg
│   │   └── workflows
│   │       ├── push.yml
│   │       └── release.yml
│   ├── local-libreries
│   │   ├── help.hpp
│   │   ├── login.hpp
│   │   ├── memory.hpp
│   │   └── version.hpp
│   ├── manager.cpp
│   └── manager.yml
├── debian # debian control code
│   ├── changelog
│   ├── compat
│   ├── control
│   ├── copyright
│   ├── manager.dirs
│   ├── postinst
│   ├── postrm
│   ├── preinst
│   ├── rules
│   └── source
│       └── format
├── docs # documentation
│   ├── LICENSE
│   └── README.md
├── manager.1
└── requirements.in

9 directories, 42 files
```
