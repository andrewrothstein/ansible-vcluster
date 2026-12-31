andrewrothstein.vcluster
=========

![Build Status](https://github.com/andrewrothstein/ansible-vcluster/actions/workflows/build.yml/badge.svg)

Installs the [vcluster](https://www.vcluster.com/) cli.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.vcluster
  src: https://github.com/andrewrothstein/ansible-vcluster.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-vcluster/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.vcluster
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.vcluster
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
