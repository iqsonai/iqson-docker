# IQ Son Docker images

Docker images for two [IQ Son](https://iqson.ai) tools:

| Image | What it runs |
| --- | --- |
| `ghcr.io/iqsonai/iqson-mcp` | The [IQ Son MCP server](https://www.npmjs.com/package/iqson-mcp) (stdio) |
| `ghcr.io/iqsonai/iqson-coder` | [IQ Son Coder](https://www.npmjs.com/package/iqson-coder), the AI coding agent for the terminal |

Create an API key at <https://iqson.ai/developer>.

## MCP server

```sh
docker run -i --rm -e IQSON_API_KEY=iq-your-key ghcr.io/iqsonai/iqson-mcp
```

In an MCP client (Claude Desktop, Cursor, VS Code and others):

```json
{
  "mcpServers": {
    "iqson": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "IQSON_API_KEY", "ghcr.io/iqsonai/iqson-mcp"],
      "env": { "IQSON_API_KEY": "iq-your-key" }
    }
  }
}
```

## IQ Son Coder

Run it in the folder of your project:

```sh
docker run -it --rm -e IQSON_API_KEY=iq-your-key -v "$PWD:/work" ghcr.io/iqsonai/iqson-coder
```

One task without questions, then exit:

```sh
docker run --rm -e IQSON_API_KEY=iq-your-key -v "$PWD:/work" ghcr.io/iqsonai/iqson-coder -p "explain src/"
```

The image has `git`, `ripgrep` and `bash`. It runs as the `node` user (uid 1000); on Linux add `--user "$(id -u):$(id -g)"` when your files belong to another user.

## Build yourself

```sh
docker build -t iqson-mcp mcp
docker build -t iqson-coder cli
```

`--build-arg IQSON_MCP_VERSION=...` and `--build-arg IQSON_CODER_VERSION=...` pick another version of the npm package.

MIT License.
