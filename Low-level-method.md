ASF_IPC also provide a low-level way to call API, this way is also helpful if there is no high-level method to an endpoint. Although I call them "low-level" method, they are still easier to use than building requests to ASF manully.

First of all, also initialize an api object:

```python
import ASF_IPC as asf

api = asf.IPC(ipc='http://127.0.0.1:1242/', password='YOUR IPC PASSWORD')
```

## GET method

The method is `get(endpoint, keyword=None, headers=None)`.

Example:

```python
ret = api.get('Bot', botnames, headers)
```

## DELETE method

The method is `delete(endpoint, keyword=None, headers=None)`.

Example:

```python
ret = api.detele('Bot', botnames, headers)
```

## POST method

The method is `post(endpoint, keyword=None, headers=None, body=None, is_json=False)`.

Example:

```python
payload = json.dumps(bot_config)
ret = api.post('Bot', botname, headers, payload)
```

Another example:

```python
msg = api.post('Command', cmd, headers)
```

## POST method (JSON data)

This method is `post_json(endpoint, keyword=None, headers=None, body=None)`, same as pass `is_json=True` argument to above `post` method. This method will convert `body` to json string before sending request.

Example:

```python
ret = api.post('Bot', botname, headers, bot_config)
```