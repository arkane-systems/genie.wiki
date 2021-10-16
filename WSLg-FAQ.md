# WSLg FAQ

There are certain issues that should be born in mind if one intends to run _genie_ and WSLg together.

## multi-user.target

The default target for _systemd_ in your distro may attempt to start up various GUI/X11-related units, if they are installed. This is a concern for you, for the most part, because many X apps (GNOME apps in particular, although that may be an artifact of what is reported to me) will drag in a lot of these units in dependencies when you install them, and many of these **will not work** because they quite reasonably expect that your Wayland/X11 server is running in the same distribution the rest of your system is.

It isn't. (See [lengthy description of WSLg architecture here](https://github.com/microsoft/wslg/discussions/144) for details.)

You will thus save yourself **ever so much trouble** if you make sure that _systemd_'s default target is set to _multi-user.target_ (i.e., a multi-user system without a GUI desktop) rather than _graphical.target_ (the GUI desktop) _before_ you do anything else. If you need specific services/units, you can then enable them manually without being blindsided by a configuration designed for the kind of Linux GUI desktop that WSLg isn't designed to be and probably never will be.

You can do this with the command, from inside the bottle:

```
systemctl set-default multi-user.target
```

## Dependencies

Many graphical applications for Linux include dependencies on the GUI-implementing packages they need, most typically _xwayland_ and _pulseaudio_. Since you are using WSL and WSLg, you don't need these installed in your user distro. In fact, you don't _want_ them installed in your user distro, since at best they're just wasting disk space, and at worst, they're installing things - such as configuration files, systemd units, and so forth - that may actually interfere with WSLg's proper functioning.

Fire up _equivs_, as this tutorial describes, and make some dummy packages which provide _pulseaudio_ and _xwayland_ respectively (and, obviously, whatever other packages you find troublesome). By installing these, the dependencies will be satisfied, and you can use the applications which demand these dependencies without having to install your own useless copy of the services when you already have a perfectly working one being supplied to you by WSLg.

Source, such as it is, for my version of the dummy packages [is here](https://github.com/cerebrate/fake-packages) -- and, of course, if you just want things to work and _apt_ is your package manager of choice, you can install _pulseaudio-dummy_ and _xwayland-dummy_ straight from [my WSL-Transdebian repo](https://arkane-systems.github.io/wsl-transdebian/).
