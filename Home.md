# Docker Template

[![Build](https://travis-ci.org/envygeeks/docker-template.svg?branch=master)][travis]
[![Test](https://codeclimate.com/github/envygeeks/docker-template/badges/coverage.svg)][coverage]
[![Code](https://codeclimate.com/github/envygeeks/docker-template/badges/gpa.svg)][codeclimate]
[![Dependency](https://gemnasium.com/envygeeks/docker-template.svg)][gemnasium]

[gemnasium]: https://gemnasium.com/envygeeks/docker-template
[codeclimate]: https://codeclimate.com/github/envygeeks/docker-template
[coverage]: https://codeclimate.com/github/envygeeks/docker-template/coverage
[travis]: https://travis-ci.org/envygeeks/docker-template

Docker Template is an organization and templating system for Docker images. A way to make your life easier and more organized by having repositories within repositories that share data among multiple sets of images.  It is currently used to build all the images for Jekyll and EnvyGeeks.  To see the full docs instead of synapsis and snippets please visit https://github.com/envygeeks/docker-template/tree/master/docs

## Installation

```bash
sudo gem install docker-template  
```

From Gemfile

```ruby
gem "docker-template", {
  :github => "envygeeks/docker-template"
}
```

## Usage

```
Commands:
  docker-template build [REPOS [OPTS]]  # Build all (or some) of your repositories.
  docker-template cache [REPOS [OPTS]]  # Cache all (or some) of your repositories.
  docker-template clean [REPOS [OPTS]]  # Clean all (or some) of your repositories caches.
  docker-template help [COMMAND]        # Describe available commands or one specific command
  docker-template list [OPTS]           # List all possible builds.
  docker-template push [REPOS [OPTS]]   # Push all (or some) of your repositories.
```