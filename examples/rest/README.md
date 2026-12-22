# Using a project key instead of OAuth

For scripts, CI and agents that can't do an OAuth sign-in, use the key endpoint with a project key from https://streamkit.pubfuse.com/console (Keys).

```bash
export SK_KEY="<keyId>:<secret>"

# list tools
curl -s https://streamkit.pubfuse.com/api/sk/mcp \
  -H "Authorization: Bearer $SK_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# create a room and get links
curl -s https://streamkit.pubfuse.com/api/sk/mcp \
  -H "Authorization: Bearer $SK_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"sk_create_room","arguments":{"room":"friday-show"}}}'
```

Without a key, the docs and pricing tools still work:

```bash
curl -s https://streamkit.pubfuse.com/api/sk/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"sk_estimate_cost","arguments":{"sessionMinutes":50000}}}'
```

Treat a key like a password. Keys act with the admin role on their project. The REST API itself is documented at https://streamkit.pubfuse.com/docs/api.
