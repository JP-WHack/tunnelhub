# TunnelHub

> ローカルの開発サーバーを、SSH 一本で外部公開するリバーストンネル。

`Debian`&nbsp;&nbsp;`OpenSSH`&nbsp;&nbsp;`MIT`

───────────────

## Overview

Debian VPS 上に構築する、軽量な SSH リバーストンネルサーバー。ローカル PC で動く開発サーバーを、SSH のリバースポートフォワード一本で外部から到達可能にする。

## Architecture

```
Local PC (localhost:8080)
        |
        |  ssh -R
        v
Debian VPS (public port)
        |
        v
Web browser
```

## Setup

VPS 側でセットアップを行い、ローカルからリバーストンネルを張る。

```bash
ssh -R 80:localhost:8080 user@your-vps
```

割り当てられた公開ポート経由で、ローカルのサーバーに外部からアクセスできる。

## License

MIT License — 誰でも自由に利用・改変・再配布できる。詳細は [LICENSE](LICENSE) を参照。

───────────────

<sub>MIT License · JP-WHack</sub>
