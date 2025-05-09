## Tests

```bash
# Expect to pass
volta install node@20
volta install npm@10
rm -fr ~/.npm/_npx ; npx --verbose -y https://github.com/pj8/backlog-mcp-server

# Expect to fail
volta install node@18
volta install npm@9
rm -fr ~/.npm/_npx ; npx --verbose -y https://github.com/pj8/backlog-mcp-serve
```