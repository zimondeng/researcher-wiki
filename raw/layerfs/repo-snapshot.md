# LayerFS 仓库快照说明

- 仓库：https://github.com/Ephemeral-AI-Lab/layerfs
- 提交：091db5058c31a16a57a100061ff62664b6aac27a
- 提交时间：2026-12-27T21:18:20+08:00
- 描述：v2.0.1-31-g091db5058
- 工作区版本：2.0.1
- 保存日期：2026-12-27

以下 README 摘录只作原始资料，不作架构结论。

<p align="center">
  <a href="https://layerfs.ai/"><img src="docs/assets/readme/layerfs-mark.svg" alt="LayerFS" width="112"></a>
</p>

<h1 align="center">LayerFS</h1>

<p align="center"><strong>Ephemeral Workspaces. Durable Shared History.</strong></p>

<p align="center">
  LayerFS is the substrate under your agents. Each one mounts a complete, writable
  Workspace over shared committed history, does its work, commits what it changed,
  and goes away.
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="https://layerfs.ai/docs/"><b>Docs</b></a> ·
  <a href="https://layerfs.ai/benchmarks/"><b>Benchmarks</b></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <a href="https://github.com/Ephemeral-AI-Lab/layerfs/releases/tag/v2.0.1"><img src="https://img.shields.io/badge/version-2.0.1-2f6fde.svg" alt="version 2.0.1"></a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows%20(WSL2)-555.svg" alt="macOS, Linux, and Windows through WSL2">
  <a href="https://discord.gg/8mmAMCDc2"><img src="https://img.shields.io/badge/Discord-join-5865F2.svg?logo=discord&logoColor=white" alt="Discord"></a>
</p>

https://github.com/user-attachments/assets/ea320422-531f-4719-85ad-18a53286c23e

## Core ideas

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://layerfs.ai/docs/core-ideas/#idea-ephemeral"><img src="docs/assets/readme/idea-01-ephemeral.svg" alt="fs calls go straight into the Store as Commits; each Bash call mounts a Workspace, runs, commits and unmounts" width="100%"></a><br>
      <img src="docs/assets/readme/icon-ephemeral.svg" width="16" height="16" alt=""> <b>01 · Ephemeral Computing</b><br>
      Compute exists only while a command runs.
    </td>
    <td width="33%" valign="top">
      <a href="https://layerfs.ai/docs/core-ideas/#idea-decentralized"><img src="docs/assets/readme/idea-02-decentralized.svg" alt="Four agents, each on its own computer, read and commit to one shared Store" width="100%"></a><br>
      <img src="docs/assets/readme/icon-decentralized.svg" width="16" height="16" alt=""> <b>02 · Decentralized Agents</b><br>
      Agents on different computers share one serverless Store.
    </td>
    <td width="33%" valign="top">
      <a href="https://layerfs.ai/docs/core-ideas/#idea-coordination"><img src="docs/assets/readme/idea-03-coordination.svg" alt="Main with two Branches, three agents on each; a commit to a file that already changed is refused with a Conflict" width="100%"></a><br>
      <img src="docs/assets/readme/icon-coordination.svg" width="16" height="16" alt=""> <b>03 · Multiagent Coordination</b><br>
      One project, many Branches. One Branch, many agents.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://layerfs.ai/docs/core-ideas/#idea-recursive"><img src="docs/assets/readme/idea-04-recursive.svg" alt="Agents fork instantly into new Branches, recursively; each Branch is scored and the best one is kept" width="100%"></a><br>
      <img src="docs/assets/readme/icon-recursive.svg" width="16" height="16" alt=""> <b>04 · Recursive Filesystem</b><br>
      Fork recursively any Commit, at any depth.
    </td>
    <td width="33%" valign="top">
      <a href="https://layerfs.ai/docs/core-ideas/#idea-storage"><img src="docs/assets/readme/idea-05-storage.svg" alt="Four agents commit the same packages; the first stores every chunk and each later Commit adds only what is new" width="100%"></a><br>
      <img src="docs/assets/readme/icon-storage.svg" width="16" height="16" alt=""> <b>05 · Ultra Storage Optimization</b><br>
      157 snapshots of a real project in 100 MB, 19.9× smaller than Btrfs + zstd.
    </td>
    <td width="33%" valign="top">
      <a href="https://layerfs.ai/docs/core-ideas/#idea-bootstrap"><img src="docs/assets/readme/idea-06-bootstrap.svg" alt="Without ignored files the tests fail until packages are installed; with LayerFS the mount already has them" width="100%"></a><br>
      <img src="docs/assets/readme/icon-bootstrap.svg" width="16" height="16" alt=""> <b>06 · Instant Bootstrap</b><br>
      Dependencies come with every mount. No time lost reinstalling.
    </td>
  </tr>
</table>

Four more underneath them: Auto Checkpoints, Append-only Objects, Conflict Rules (`.lww`) and
Big File, Small Edit. All ten are explained at [layerfs.ai/docs/core-ideas](https://layerfs.ai/docs/core-ideas/).

> **Status:** LayerFS 2.0.1 is out: [`v2.0.1`](https://github.com/Ephemeral-AI-Lab/layerfs/releases/tag/v2.0.1), with
> prebuilt binaries for macOS and Linux ([release record](docs/release-notes/2.0.1/README.md): what was tested and what was not).
> 2.0 breaks 1.1.0 code, homes and Stores ([migration guide](docs/versioned/2.0.0/migration.md)).
> No power-loss durability is claimed yet: keep data you cannot rebuild somewhere else too.

<a id="install"></a>
## Install

On macOS, Linux or Windows (inside WSL2):
