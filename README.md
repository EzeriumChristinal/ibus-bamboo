# IBus Bamboo (audit fork)

[![GitHub release](https://img.shields.io/github/release/BambooEngine/ibus-bamboo.svg)](https://github.com/BambooEngine/ibus-bamboo/releases/latest)
[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://opensource.org/licenses/GPL-3.0)

Fork of [BambooEngine/ibus-bamboo](https://github.com/BambooEngine/ibus-bamboo) carrying correctness & memory-safety fixes, one topic per branch, each with regression test.

> Tiếng Việt ở phần dưới: [Phần tiếng Việt](#phần-tiếng-việt)

## What is IBus Bamboo?

IBus Bamboo is an open-source Vietnamese input method engine for IBus, built on Bamboo engine. Type `a`, screen shows `a`. Type `a` again, first `a` becomes `â` under [Telex](https://en.wikipedia.org/wiki/Telex_(input_method)) rules.

Upstream project has stalled. This fork keeps engine alive & ships fixes upstream misses. Alternative worth trying: [fcitx5-unikey](https://github.com/fcitx/fcitx5-unikey) (near-complete feature set, better Wayland support). Discussion about reviving upstream: [issue #590](https://github.com/BambooEngine/ibus-bamboo/issues/590).

## Features

- Character sets & encodings: Unicode, TCVN (ABC), VIQR, VNI, VPS, VISCII, BK HCM1, BK HCM2, Unicode UTF-8, Unicode NCR (for web editors)
- Typing methods: Telex, Telex W, Telex 2, Telex + VNI + VIQR, VNI, VIQR, Microsoft layout
- Typing modes per app, switched with <kbd>Shift</kbd>+<kbd>~</kbd>: pre-edit (default), surrounding text, IBus ForwardKeyEvent, etc.
- Spelling check via dictionary & rules, free tone marking, `òa`/`úy` style (instead of `oà`/`uý`), macro (gõ tắt)
- 2666 emojis from [emojiOne](https://github.com/joypixels/emojione), picked via `:keyword` lookup table
- Hex input: type `u` + up to 4 hex digits (e.g. `u1ea1` + <kbd>Space</kbd>), engine commits decoded character (`ạ`)

## Installation

### Ubuntu, Mint & derivatives

```sh
sudo add-apt-repository ppa:bamboo-engine/ibus-bamboo
sudo apt-get update
sudo apt-get install ibus-bamboo
ibus restart
# Make Bamboo default input method (removes other existing input layouts)
env DCONF_PROFILE=ibus dconf write /desktop/ibus/general/preload-engines "['xkb:us::eng', 'Bamboo']" && gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'us'), ('ibus', 'Bamboo')]"
```

### Arch Linux & derivatives

Package available on [AUR](https://aur.archlinux.org/packages/ibus-bamboo). Vote for maintainers so package can enter official Arch repo one day.

### NixOS

From Nixpkgs:

```nix
{
 i18n.inputMethod = {
  enabled = "ibus";
  ibus.engines = with pkgs.ibus-engines; [
    bamboo
  ];
 };
}
```

From flake in this repo (flake-only setups):

```nix
{
  inputs = {
    nixpkgs = {
      url = "github:nixos/nixpkgs/nixos-24.05";
    };

    ibus-bamboo = {
      url = "github:BambooEngine/ibus-bamboo";
    };
  };

  outputs = {
    self,
    nixpkgs,
    ibus-bamboo
  }@inputs:
  let
    inherit (self) outputs;

    system = "x86_64-linux";
  in
  {
    nixosConfigurations = {
      nixos = nixpkgs.lib.nixosSystem {
        specialArgs = { inherit inputs outputs system; };
      };
    };
  }
}
```

Then declare flake package & add to `ibus.engines`:

```nix
{ inputs, system, ... }:

let
  bamboo = inputs.ibus-bamboo.packages."${system}".default;
in
{
  i18n.inputMethod = {
    enabled = "ibus";
    ibus.engines = [
      bamboo
    ];
  };
}
```

Update flake & switch system config to finish.

### Void Linux

```sh
sudo xbps-install -S ibus-bamboo
```

### OpenBuildService

[![OpenBuildService](https://github.com/BambooEngine/ibus-bamboo/raw/gh-resources/obs.png)](https://software.opensuse.org//download.html?project=home%3Alamlng&package=ibus-bamboo)

### Build from source

Requirements (Debian / Ubuntu / LMDE):

```sh
sudo apt install golang libibus-1.0-dev libgtk-3-dev libx11-dev libxtst-dev
```

```sh
make build   # binary: ibus-engine-bamboo
make test    # go test . -mod=vendor
```

## Usage

Typing **method** (Telex, VNI, ...) differs from typing **mode**. Modes: 1 underlined (pre-edit) + 5 non-underlined. Mode choice persists per app: Firefox might use mode 5, LibreOffice mode 2.

Switch mode: click into text box, press <kbd>Shift</kbd>+<kbd>~</kbd>, pick number key from mode table.

- One app can work well under one mode & badly under another. Try each mode before filing bug.
- Exclusion-list mode turns off Vietnamese typing for chosen app.
- Type literal `~` character: press <kbd>Shift</kbd>+<kbd>~</kbd> twice.
- Wayland support inside IBus remains imperfect. Xorg gives smoother typing experience.

## Bug reports

Check [common issues wiki](https://github.com/BambooEngine/ibus-bamboo/wiki/C%C3%A1c-v%E1%BA%A5n-%C4%91%E1%BB%81-th%C6%B0%E1%BB%9Dng-g%E1%BA%B7p) first (Vietnamese). Still stuck? File report in [Bamboo issue tracker](https://github.com/BambooEngine/ibus-bamboo/issues) with steps to reproduce, distro, desktop environment, typing method + mode used.

Fork-specific bugs: open issue on [this fork](https://github.com/EzeriumChristinal/ibus-bamboo/issues).

## Audit fork: patch stack

Ten branches stacked in merge order. Each branch contains every branch below it. Tip: `audit/round-3`.

| # | Branch | Fix | Upstream PR |
|---|--------|-----|-------------|
| 1 | `audit/focus-lifecycle` | Commit or drop composition buffer on focus change, reset & disable | [#611](https://github.com/BambooEngine/ibus-bamboo/pull/611) |
| 2 | `audit/engine-queue` | Per-engine key queue & serialized engine state | [#612](https://github.com/BambooEngine/ibus-bamboo/pull/612) |
| 3 | `audit/load-robustness` | Load emoji trie & spelling dictionary without races; finish engine setup in constructor | [#613](https://github.com/BambooEngine/ibus-bamboo/pull/613) |
| 4 | `audit/dbus-integration` | Keep shared session-bus connection open across focus events | [#614](https://github.com/BambooEngine/ibus-bamboo/pull/614) |
| 5 | `audit/x11-memsafety` | Fix NULL derefs, leaks & unbounded copies in X11 bindings | [#615](https://github.com/BambooEngine/ibus-bamboo/pull/615) |
| 6 | `audit/reentrant-lock` | Lookup-table navigation re-locked engine mutex & hung engine on arrow keys | [#621](https://github.com/BambooEngine/ibus-bamboo/pull/621) |
| 7 | `audit/queue-accounting` | Keep pending-key counter in sync when batch commit drains queue | [#622](https://github.com/BambooEngine/ibus-bamboo/pull/622) |
| 8 | `audit/emoji-cursor` | Report emoji preedit cursor in characters, not UTF-8 bytes | [#623](https://github.com/BambooEngine/ibus-bamboo/pull/623) |
| 9 | `audit/prop-order` | Emit input-method property list in stable order | [#624](https://github.com/BambooEngine/ibus-bamboo/pull/624) |
| 10 | `audit/round-3` | Hex input commits decoded rune; config nil-map crash & XDG path; macro empty-value & case bug; emoji loader partial-load; UI save/panic/leak fixes; Makefile quote | [#625](https://github.com/BambooEngine/ibus-bamboo/pull/625) |

Every commit passes gates on its own:

```sh
gofmt -l .
go vet -mod=vendor ./...
go test -mod=vendor ./...
go test -race -mod=vendor ./...
go build -mod=vendor ./...   # also builds cgo X11 & GTK3 packages
```

`-mod=vendor` matters: `go.mod` declares `go 1.13`, so Go >= 1.14 ignores `vendor/` unless flag present. `fake_engine.go` records preedit cursor positions, enabling emoji & lock fixes to be tested instead of assumed.

## License

GPL-3.0. Upstream copyright: Luong Thanh Lam. See `LICENSE` & `data/COPYING.emojione`, `data/LICENSE.vietnamese.cm.dict` for bundled-data licenses.

---

## Phần tiếng Việt

IBus Bamboo là bộ gõ tiếng Việt mã nguồn mở cho IBus, xây trên Bamboo engine. Gõ `a`, màn hình hiện `a`. Gõ `a` thêm lần nữa, chữ `a` đầu trở thành `â` theo kiểu gõ [Telex](https://en.wikipedia.org/wiki/Telex_(input_method)).

Dự án upstream đã dừng phát triển từ lâu. Fork này giữ engine sống & đưa fix lên upstream. Phương án thay thế đáng thử: [fcitx5-unikey](https://github.com/fcitx/fcitx5-unikey) (tính năng gần đầy đủ, hỗ trợ Wayland tốt hơn). Bàn về hồi sinh upstream: [issue #590](https://github.com/BambooEngine/ibus-bamboo/issues/590).

### Tính năng

- Bộ mã & encoding: Unicode, TCVN (ABC), VIQR, VNI, VPS, VISCII, BK HCM1, BK HCM2, Unicode UTF-8, Unicode NCR (cho web editor)
- Kiểu gõ: Telex, Telex W, Telex 2, Telex + VNI + VIQR, VNI, VIQR, Microsoft layout
- Chế độ gõ theo từng app, chuyển bằng <kbd>Shift</kbd>+<kbd>~</kbd>: pre-edit (mặc định), surrounding text, IBus ForwardKeyEvent, ...
- Kiểm tra chính tả bằng từ điển & luật ghép vần, bỏ dấu tự do, kiểu `òa`/`úy` (thay vì `oà`/`uý`), gõ tắt (macro)
- 2666 emoji từ [emojiOne](https://github.com/joypixels/emojione), chọn qua bảng tra `:keyword`
- Gõ hex: gõ `u` + tối đa 4 chữ số hex (ví dụ `u1ea1` + <kbd>Space</kbd>), engine commit ký tự đã giải mã (`ạ`)

### Cài đặt

Ubuntu, Mint & bản phái sinh:

```sh
sudo add-apt-repository ppa:bamboo-engine/ibus-bamboo
sudo apt-get update
sudo apt-get install ibus-bamboo
ibus restart
# Đặt Bamboo làm bộ gõ mặc định (xóa layout khác đang có)
env DCONF_PROFILE=ibus dconf write /desktop/ibus/general/preload-engines "['xkb:us::eng', 'Bamboo']" && gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'us'), ('ibus', 'Bamboo')]"
```

Arch Linux & bản phái sinh: gói có trên [AUR](https://aur.archlinux.org/packages/ibus-bamboo). Hãy vote cho maintainer để gói sớm vào repo Arch chính thức.

NixOS: dùng gói `bamboo` từ Nixpkgs (`ibus.engines = with pkgs.ibus-engines; [ bamboo ];`), hoặc import flake `github:BambooEngine/ibus-bamboo` rồi gán `packages."${system}".default` vào `ibus.engines`. Cập nhật flake & chuyển hệ thống để hoàn tất.

Void Linux:

```sh
sudo xbps-install -S ibus-bamboo
```

OpenBuildService: [![OpenBuildService](https://github.com/BambooEngine/ibus-bamboo/raw/gh-resources/obs.png)](https://software.opensuse.org//download.html?project=home%3Alamlng&package=ibus-bamboo)

Build từ mã nguồn (Debian / Ubuntu / LMDE):

```sh
sudo apt install golang libibus-1.0-dev libgtk-3-dev libx11-dev libxtst-dev
make build   # binary: ibus-engine-bamboo
make test
```

### Cách dùng

Kiểu gõ (method: Telex, VNI, ...) khác chế độ gõ (mode). Mode gồm 1 chế độ gạch chân (pre-edit) + 5 chế độ không gạch chân. Lựa chọn mode lưu riêng theo từng app: Firefox có thể dùng mode 5, LibreOffice dùng mode 2.

Đổi mode: click vào ô nhập text, nhấn <kbd>Shift</kbd>+<kbd>~</kbd>, chọn phím số trong bảng mode.

- Một app chạy tốt ở mode này nhưng lỗi ở mode khác. Thử đủ mode trước khi báo bug.
- Mode danh sách loại trừ tắt gõ tiếng Việt cho app đã chọn.
- Gõ ký tự `~` nguyên bản: nhấn <kbd>Shift</kbd>+<kbd>~</kbd> hai lần.
- Hỗ trợ Wayland trong IBus còn chưa hoàn hảo. Xorg cho trải nghiệm gõ mượt hơn.

### Báo lỗi

Đọc [wiki vấn đề thường gặp](https://github.com/BambooEngine/ibus-bamboo/wiki/C%C3%A1c-v%E1%BA%A5n-%C4%91%E1%BB%81-th%C6%B0%E1%BB%9Dng-g%E1%BA%B7p) trước (tiếng Việt). Vẫn vướng? Gửi báo cáo vào [issue tracker của Bamboo](https://github.com/BambooEngine/ibus-bamboo/issues) kèm bước tái hiện, distro, desktop environment, kiểu gõ + mode đang dùng.

Lỗi riêng của fork: mở issue tại [fork này](https://github.com/EzeriumChristinal/ibus-bamboo/issues).

### Fork audit: patch stack

Mười branch xếp chồng theo thứ tự merge. Mỗi branch chứa mọi branch phía dưới. Đỉnh stack: `audit/round-3`.

| # | Branch | Fix | PR upstream |
|---|--------|-----|-------------|
| 1 | `audit/focus-lifecycle` | Commit hoặc bỏ composition buffer khi đổi focus, reset & disable | [#611](https://github.com/BambooEngine/ibus-bamboo/pull/611) |
| 2 | `audit/engine-queue` | Hàng đợi phím riêng cho từng engine & serialize trạng thái engine | [#612](https://github.com/BambooEngine/ibus-bamboo/pull/612) |
| 3 | `audit/load-robustness` | Load emoji trie & từ điển chính tả không race; hoàn tất setup engine trong constructor | [#613](https://github.com/BambooEngine/ibus-bamboo/pull/613) |
| 4 | `audit/dbus-integration` | Giữ kết nối session-bus chung mở qua các lần đổi focus | [#614](https://github.com/BambooEngine/ibus-bamboo/pull/614) |
| 5 | `audit/x11-memsafety` | Sửa NULL deref, rò rỉ & copy không giới hạn trong X11 binding | [#615](https://github.com/BambooEngine/ibus-bamboo/pull/615) |
| 6 | `audit/reentrant-lock` | Điều hướng bảng tra khóa lại mutex engine gây treo khi nhấn phím mũi tên | [#621](https://github.com/BambooEngine/ibus-bamboo/pull/621) |
| 7 | `audit/queue-accounting` | Đồng bộ bộ đếm phím chờ khi batch commit rút sạch hàng đợi | [#622](https://github.com/BambooEngine/ibus-bamboo/pull/622) |
| 8 | `audit/emoji-cursor` | Báo vị trí con trỏ preedit emoji bằng ký tự, không bằng byte UTF-8 | [#623](https://github.com/BambooEngine/ibus-bamboo/pull/623) |
| 9 | `audit/prop-order` | Xuất danh sách property kiểu gõ theo thứ tự ổn định | [#624](https://github.com/BambooEngine/ibus-bamboo/pull/624) |
| 10 | `audit/round-3` | Hex commit ký tự đã giải mã; crash nil-map config & đường dẫn XDG; macro giá trị rỗng & hoa/thường; emoji load từng phần; sửa save/panic/leak UI; dấu nháy Makefile | [#625](https://github.com/BambooEngine/ibus-bamboo/pull/625) |

Mỗi commit tự qua đủ gate:

```sh
gofmt -l .
go vet -mod=vendor ./...
go test -mod=vendor ./...
go test -race -mod=vendor ./...
go build -mod=vendor ./...
```

Cờ `-mod=vendor` bắt buộc: `go.mod` khai `go 1.13` nên Go >= 1.14 bỏ qua `vendor/` nếu thiếu cờ. `fake_engine.go` ghi lại vị trí con trỏ preedit, nhờ đó fix emoji & lock được kiểm chứng bằng test thay vì đoán.

### Giấy phép

GPL-3.0. Copyright upstream: Luong Thanh Lam. Xem `LICENSE`, `data/COPYING.emojione`, `data/LICENSE.vietnamese.cm.dict` cho giấy phép dữ liệu đi kèm.