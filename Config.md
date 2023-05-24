## Config file
There is a config file, which gets created if you change something in the settings.
You can also create it manually to change something.
<br>This has the advantage, that you are not required to add flags like `--browser=false` each time.

### Windows
Go to `\AppData\Local` and create a `seekr` folder and in that folder create a `config.toml` file.
<br>The path should look like this: `\AppData\Local\seekr\config.toml`

## Linux
Create a `seekr` folder and inside of it, create a `config.toml` file.
<br>The path should look like this: `~/.config/seekr/config.toml`
<br>Please note, that we are **not** following the xdg desktop standards for the config folder path.

## Content
```toml
[server]
ip = "localhost"
port = 8569
[general]
browser = true
```

You can change these values accordingly.