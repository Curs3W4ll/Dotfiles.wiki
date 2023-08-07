# Neovim (Vimscript)

Here you will find documentation about my old Neovim configuration (Vimscript).

This configuration is not synchronized using `chezmoi`, the only way to install it is by using manual installers.

**:warning: Please note this configuration is not maintained anymore**

## Files and folders

- [`.config/nvim`](https://github.com/Curs3W4ll/Dotfiles/tree/main/nvim_vimscript)

## Dependencies

This Neovim configuration requires some tools and commands to be installed.  
Some of these tools need to be in a specific version or configured specifically, so here is a resumé:

<details>
<summary>Curl</summary>

The curl command must be present on your machine.

#### Check installation

```sh
which curl --version
```

---
</details>

<details>
<summary>Git</summary>

The git command must be present on your machine.

#### Check installation

```sh
which git --version
```

---
</details>

<details>
<summary>NodeJS</summary>

[NodeJS](https://nodejs.org/en) must be installed on your machine.

#### Check installation

```sh
node -v
```

---
</details>

<details>
<summary>Yarn</summary>

[Yarn](https://yarnpkg.com/) must be installed on your machine.

#### Used by

- [Markdown preview](https://github.com/iamcco/markdown-preview.nvim) to preview markdown files.

#### Check installation

```sh
yarn --version
```

---
</details>

<details>
<summary>Python pip</summary>

The pip command must be present on your machine.

#### Check installation

```sh
pip --version
```

---
</details>

<details>
<summary>Tar</summary>

The tar command must be present on your machine.

#### Check installation

```sh
tar --version
```

---
</details>

<details>
<summary>Cmake</summary>

The cmake command must be present on your machine.

#### Check installation

```sh
cmake --version
```

---
</details>

<details>
<summary>Ripgrep</summary>

The [rg](https://github.com/BurntSushi/ripgrep) command must be present on your machine.

#### Check installation

```sh
rg --version
```

---
</details>

<details>
<summary>fd</summary>

The [fd](https://github.com/sharkdp/fd) command must be present on your machine.

#### Check installation

```sh
fd --version
```

Note that the command need to be name `fd` and not `fdfind`, you may need to do a symlink.

---
</details>
