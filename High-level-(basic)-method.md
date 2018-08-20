ASF_IPC has some method to implement some most commonly used ASF API endpoints.

First of all, initialize an api object:

```python
import ASF_IPC as asf

api = asf.IPC(ipc='http://127.0.0.1:1242/', password='YOUR IPC PASSWORD')
```

## Fetch general data about ASF

The method is `get_asf()`, returns a `dict` as the data of ASF.

Example:

```python
status = api.get_asf()
```

## Create/update GlobalConfig of ASF

The method is `post_asf(global_config, **kwargs)`, `global_config` should be a `dict` stands for the global config you want to post.

Example:

```python
api.post_asf(global_config={'AutoRestart':False})
```

## Fetch status of bots

The method is `get_bot(botnames)`, `botnames` can be a `str` stands for a name of one bot, or a `list` of `str`, stands for names of several bots. The return value will be a `dict` as status of bot or bots.

Example:

```python
data = api.get_bot('name of bot')
data = api.get_bot(['name', 'of', 'bots'])
```

## Erase bots

The method is `delete_bot(botnames)`, `botnames` can be a `str` stands for a name of one bot, or a `list` of `str`, stands for names of several bots. The return value is `None`.

Example:

```python
api.delete_bot('name of bot')
api.delete_bot(['name', 'of', 'bots'])
```

## Create/update config of a bot

The method is `post_bot(botname, bot_config, **kwargs)`, the type of `botname` is `str`, stands for the name of bot, `bot_config` should be a `dict` stands for the config properties you want to post. The return value is `None`.

Example:

```python
api.post_bot('name of bot', bot_config={'BotName': 'foobar'}, KeepSensitiveDetails=True)
```

## Execute command

The method is `command(cmd)`, `cmd` is a `str` stands for the command you want to post. The return value is the output of that command as `str`.

Example:

```python
message = api.command('version')
```

## Other methods

There are some others high-level method:

* `get_structure(structure_name: str)`
* `get_type(type_name: str)`
* `get_games_to_redeem_in_background(botnames: str or list)`
* `delete_games_to_redeem_in_background(botnames: str or list)`
* `post_games_to_redeem_in_background(botname: str, games: dict)`

You may want to check [ASF Wiki](https://github.com/JustArchi/ArchiSteamFarm/wiki/IPC) for more details.