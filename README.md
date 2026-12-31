# zigmini-desktop-engine

`senpi-desktop-engine` is the small program that looks at the screen and moves the mouse and the keyboard for the computer use of
[OMO (oh-my-openagent)](https://github.com/code-yeongyu/oh-my-openagent). The engine of [zigmini](https://github.com/owen-ever/zigmini) is built from OMO with changes. It
downloads this program from the releases here the first time someone uses computer use, and checks its SHA-256.

- **Nothing here is changed.** Every program and the checksum file are the files of upstream's own release, byte for byte. The signature of the Mac programs is upstream's.
- **The tag is the OMO release** the files come from. zigmini didn't write this program and isn't the OMO project, so don't report problems of a copy from here to the authors of OMO.
- There's nothing to install by hand.

## v5.1.188

From <https://github.com/code-yeongyu/oh-my-openagent/releases/tag/v5.1.188>, built from commit `c51872786ef640cf78891a02993d959c366bd72d`.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `senpi-desktop-engine-darwin-arm64` | 8803728 | `6de46ec760b03670ff616310c4aa4b4efb0fe1ddc06f3e9e759cdce59c21c307` |
| `senpi-desktop-engine-darwin-x64` | 8996928 | `f1ca63733850f0ebcd91df9a44c336db5dc5a9d43217d776b063f08e608fcc4a` |
| `senpi-desktop-engine-linux-arm64` | 20619408 | `699d4195e3bed589147d488f49571c484867f01dd3bf7ac677c99b1601e5c7de` |
| `senpi-desktop-engine-linux-x64` | 22752576 | `5c5648588eb8e8adc5b5326d5b398f4301bc4c990b0e586a63a304878b4954ea` |
| `senpi-desktop-engine-win32-arm64.exe` | 5398528 | `09bb6bb492cfd448ade9c92b622d5cb852605b42bd6a27d0b99f831fca9467a1` |
| `senpi-desktop-engine-win32-x64.exe` | 6466048 | `d62e6ad863bfd79b3c93fbd709ae544d650a1c7ba86e526d7577ee821171b3e8` |

## Licenses

- OMO is under the Sustainable Use License 1.0: [`LICENSE.md`](LICENSE.md). These files are passed on free of charge and for non-commercial purposes only, and that license asks the same of you.
  The source of this program names the MIT License in its `Cargo.toml`.
- The program contains code of oh-my-pi, the Rust standard library and Rust packages of other authors: [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

## 한국어

`senpi-desktop-engine`은 OMO의 컴퓨터 유즈가 화면을 보고 마우스와 키보드를 다룰 때 쓰는 작은 프로그램입니다. zigmini의 엔진은 컴퓨터 유즈를 처음 쓸 때 이 프로그램을 여기의 릴리스에서 받고 SHA-256을 확인합니다.

- **바꾼 것이 없습니다.** 실행 파일과 체크섬 파일은 공식 OMO 릴리스의 파일 그대로입니다. 태그는 그 OMO 릴리스의 버전입니다.
- 직접 설치할 것은 없습니다.
- 무료이고 비상업인 목적으로만 나눕니다. 라이선스와 고지는 위의 두 파일에 있습니다.
