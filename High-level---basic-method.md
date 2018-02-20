ASF_IPC has some method to implement some most commonly used ASF API endpoints.

First of all, initialize an api object:

```python
import ASF_IPC as asf

api = asf.IPC(ipc='http://127.0.0.1:1242/', password='YOUR IPC PASSWORD')
```

## Fetch ASF running status

The method is `get_ASF()`, returns a `dict` as the status of ASF.

Example:

```python
status = api.get_asf()
```

## Fetch information of running bots

The method is `get_bot(botnames)`, botnames can be a `str` stands for a name of one bot, or a `list` of `str`, stands for names of several bots. The return value will be a `dict` as status of bot or bots.