# About environment variables and cwd

**(The definitive answers to these issues.)**

You should note that genie creates a _de facto_ container within WSL in which _systemd(1)_ runs as pid 1, init, and as such expects to set up the system environment itself, and for PAM to set up user environments when a user session is created (i.e., when using _genie -s_ or _genie -c_, via _runuser(1)_. As such, unlike using WSL without genie, a complete user session with its own environment is created, rather than simply spawning a shell under Microsoft's pseudo-init.

Thus, by default, sessions inside the bottle have the environment created for them **by systemd and PAM**, followed by the user's own shell login/profile scripts. This is what should happen, as unlike with WSL without genie, you are **actually logging in** to the genie container using the relevant systemd facilities. genie **should not** simply clone the outside environment to within the bottle, as this overwrites everything set up by systemd, and as such doing so would break the very services that you presumably wanted systemd in order to use in the first place.

Thus:

## Path

genie does not copy the outside-bottle $PATH to inside the bottle, the Right Thing to do to preserve alterations made by _systemd_ services, etc., nor does it attempt to append the Windows path to the inside-bottle $PATH itself.

Where _genie -s_ (spawns a login shell) is concerned, **this will not be changed**. Don't even ask. That is to say, when a login shell is requested, genie honors login semantics, just like, for example, _ssh(1)_ or other remote-login utilities do. If you want Windows directories included in your $PATH from a login shell, include them in your .login.

Where _genie -c_ (executes a specific command) is concerned, it makes more sense (and doesn't violate semantics) in automatically splicing directories from the Windows path into $PATH for the duration of that command execution. genie does not do this presently, but unless and until I get around to making the relevant modifications myself, I am willing to accept PRs for this _for genie -c only_.

## Other Environment Variables

By default, only a very limited set of environmental variables (those needed to make interop work) are copied from outside to inside the bottle, in order to preserve the parts of the environment created by _systemd(1)_ and systemd services, both system and user. genie's mechanism for doing this can be seen in _/lib/genie/dumpwslenv.sh_ (which saves the WSL-specific environment variables to a temp file under _/run_) and _/lib/systemd/system-environment-generators/10-genie-envar.sh_ (which sets them in the bottle environment).

If you need to copy other environment variables, you can add additional variables to _dumpwslenv.sh_; this, though, should be done with care, since depending on what you have installed inside the bottle, blanket overwriting of the systemd/PAM environment will break things. Trying to use this mechanism to transfer $PATH over will almost definitely break things.

I will accept PRs to improve this mechanism, but unless you have a very good and generally applicable argument to make, not to increase the environment variables copied by default.

## Cwd

_genie -s_ does not preserve cwd; obeying login semantics, it runs the user's shell in the user's home directory.

_genie -c_ does preserve cwd; the command specified runs in the current working directory, so, for example, running `wsl genie -c pwd` in the `C:\Working` directory under Windows should return `/mnt/c/Working`.

This will not be changing.
