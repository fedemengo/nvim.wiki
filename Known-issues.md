
## Fresh install

After cloning the repo I have to do $N$ `PackerInstall` to have everything set, a bit annoying but it works in the end

## copilot.lua

For some reason the full install of `copilot.lua`

```fennel
    :zbirenbaum/copilot.lua {:cmd "Copilot" :event "InsertEnter" :config (setup "copilot" {:suggestion { :enabled false }
                                                                                           :panel { :enabled false }})}
```

doesn't work, it installs the plugin in `../packer/opt` rather than `../packer/start`. To fix I have to install the plugin without config

```fennel
    :zbirenbaum/copilot.lua {}
```

and only later, add the required config