Here is an example, you need the `async/await` and `yield` syntax after Python 3.6:

```python
import asyncio
import ASF_IPC as asf

async def ASF_Log(api):
    async for msg in api.get_log():
        if msg:
            print(msg)

loop = asyncio.get_event_loop()
api = asf.IPC(ipc='http://127.0.0.1:1242/', password='YOUR IPC PASSWORD')
try:
    loop.run_until_complete(api.start_log())
    loop.run_until_complete(ASF_Log(api))
except KeyboardInterrupt:
    pass
finally:
    loop.run_until_complete(api.stop_log())

```