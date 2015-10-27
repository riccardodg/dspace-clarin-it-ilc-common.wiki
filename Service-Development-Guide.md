LINDAT/Clarin Service Conditions
--------------------------------
We maintain highly available services and put emphasis on their stability, maintainability and support. Conditions below reflect that. It is also a matter of principle for LINDAT, as a publicly funded project, to provide Open Source software and support Open Access movement.

This is what we require from a project to consider running it as a supported LINDAT/CLARIN Service:

- Open Source Code
  - Clear [OSI-Approved License](http://opensource.org). If you need help choosing a license, you can use our [License Selector](http://ufal.github.io/lindat-license-selector/)
  - Public version control repository and bug/issue tracker. Github, Bitbucket, Launchpad, whatever you like.
- Documentation
- Sane code (our judgement)
- Responsive maintainer
- REST API (or willingness to implement one with our help)
- Graphical user interface


Service Setup (TODO)
-------------
- the service tegs its own VM in the quest cluster (contact `jozef@ufal`)
  - the developer gets root access to the VM
  - OS, environment?
- use LINDAT common header+footer: https://github.com/ufal/lindat-common/
- etc.