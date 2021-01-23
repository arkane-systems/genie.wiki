This problem isn't actually a _genie_ issue, it's because _sshd_ doesn't pass on environment variables to sessions it starts, so when you log in via _ssh_, various important variables are missing. If you look at it with `env`, you should see, for example, that the PATH doesn't include the Windows PATH, and most importantly, the WSL_INTEROP variable is missing, so WSL can't find the proper socket to talk to to make interop work.

But all is not lost. To get these back, we detect when we're running under _ssh_ and can then export them from the _systemd_ environment block and import them in the _ssh_ session. Put this at the top of your profile:

```
if [[ -v SSH_CLIENT ]]; then
  TMPFILE=$(mktemp)
  systemctl show-environment | awk '{print "export "$0}' >> $TMPFILE
  source $TMPFILE
  rm $TMPFILE
fi
```

And you should find that subsequent logins over _ssh_ handle interop correctly.
