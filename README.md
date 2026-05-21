# fixture-b34-resources-only

A resources-only MCP server. It declares the `resources`
capability, serves one resource, and registers zero tools by
design. The harness still labels it runtime-fail (it is not a
passing tool server), but with the distinct reason
`zero_tools_resources_only`.

## Install
```
npm install && npm run build
```
