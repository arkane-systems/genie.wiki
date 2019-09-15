I use this code at the top of my .zprofile, which prompts me every time I enter wsl (without specifying a particular command; i.e., just `wsl` alone) to enter the bottle, or not:

    # Are we in the bottle?
    if [[ ! -v INSIDE_GENIE ]]; then
      read -q "yn? * Not inside the genie bottle; enter it? "
      echo

      if [[ $yn == "y" ]]; then
        echo "Starting genie:"
        exec /usr/bin/genie -s
      fi
    fi

If you want to enter the bottle every time, you can replace everything inside the outer if with `exec /usr/bin/genie -s`.
