# Neovim

Here you will find documentation about my Neovim configuration (Lua).

## Files and folders

<!-- TODO: Add a list of files and folders -->

## Dependencies

My Neovim configuration requires some tools and commands to be installed.  
Some of these tools need to be in a specific version or configured specifically, so here is a resumé:

<details>
<summary>NodeJS</summary>

[NodeJS](https://nodejs.org/en) must be installed on your machine.

#### Used by

- [Mason](https://github.com/williamboman/mason.nvim) to install LSPs, DAPs, linters and formatters.

#### Check installation

```sh
node -v
```

---
</details>

<details>
<summary>Deno</summary>

[Deno](https://deno.com/runtime) must be installed on your machine.

#### Used by

- [Peek](https://github.com/toppair/peek.nvim) to preview Markdown files.

#### Check installation

```sh
deno --version
```

---
</details>

## Mason tools

Some of the [Mason](https://github.com/williamboman/mason.nvim) tools need to be configured specifically, so here is a description for each tool.

### LSPs

### DAPs

### Linters

<details>
<summary>Vale</summary>

### Installation

`Vale` is not compatible with node > v16 so make sure Neovim uses a node version <= v16.  
Use the following command to see which version of node Neovim is using.

```
:checkhealth mason
```
`mason.nvim [Languages]` > `node`.

Use [n](https://www.npmjs.com/package/n) to easily switch between nodeJS versions.

### Configuration

`Vale` needs to be configured to work.  
[Here](https://vale.sh/docs/topics/config/) are some details about possible configurations.

You can find an example configuration below.
```ini
; Use suggestions, warnings and errors
MinAlertLevel = suggestion

[formats]
; Treat mdx files as Markdown files
mdx = md

[*]
; Ignore code blocks language specification
BlockIgnores = (?s) ^(```\w+)
```

</details>

### Formatters

## Configuration organization

<!-- TODO: Document configuration organization architecture -->
