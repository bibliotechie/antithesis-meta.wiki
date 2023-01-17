Welcome to the antithesis-meta wiki!
This wiki is for documenting all things antithesis development.
It's a work in progress, and we may switch to tracking this inside the antithesis-meta repo itself at some point.

Things we will eventually have documented here include:
 - how to build and deploy antithesis
 - how to rebase h and the client
 - guiding principles for development

## Principles

We do not have the developer capacity to diverge too much from upstream (Amusewiki, the h server, and the hypothesis client). Therefore, we have to make sure any patches we take on are manageable as patches, not just as code. For example, we do not do a custom build of Amusewiki -- all customizations are done via configuration, not patches to the perl code.

## Setting up an environment

Setting up a new environment is not the easiest thing in the world, but it is doable. At a high level, the steps are to set up a normal Amusewiki install, get our fork of h running (n.b.: The fork is not yet public, but should be soon. If you're reading this and you can't find it, file an issue.), build our fork of the hypothesis client (configured to point at your h instance), and configure Amusewiki to use the client. The first three of those can technically be done in any order, but the given order is probably the most logical for testing things along the way (Amusewiki serves as the main interface so is probably the first thing you want to set up, and you probably want h running so you can be sure you know how the client is going to need to be configured).

1. [Set up Amusewiki](https://amusewiki.org/library/install) on your target. For now, you can configure it however you'd like, as long as it works.
1. Configure, build, and run our h fork.
   1. Install the dependencies: git, pyenv, node.js, yarn, and docker. Note that node.js, yarn, and docker might need versions that don't ship in the OS package repos. FIXME: document versions needed.
   1. Create a linux user for h to run as. This can technically be an existing user, such as the user Amusewiki runs as, but compartmentalizing into its own user is a little bit safer and cleaner.
   1. Clone the h repo.
   1. FIXME: detail how to configure h. For now, check out [h's developer documentation](https://h.readthedocs.io/en/latest/developing/install/), but note that it's out of date and also doesn't perfectly match our fork.
   1. Run `make services` to run the services h depends on as a docker daemon. Unless you're doing something to change these services, you generally only need to do this once per boot.
   1. Run `make docker` to build the main docker container. Note that the container is built using **only what is checked into git**, so if you make any changes, you **must** commit them first (you don't need to push them anywhere though, so feel free to make lots of small local commits that you can rebase into something more manageable later).
   1. Run `make run-docker` to run the newly created container. This container isn't a daemon, so you'll probably want to run in a screen or tmux session.
   1. Connect to the h web interface, and perform any additional configuration you'd like.
1. Configure and build our fork of the client. FIXME: detail how
1. Configure Amusewiki to use the client. FIXME: detail how

## Rebasing on upstream for new releases

FIXME: Provide specific instructions. It's your typical rebase procedure though: checkout, fetch & pull the main upstream branch, then checkout the dev branch of this project, and `git rebase [upstream tag/branch]`