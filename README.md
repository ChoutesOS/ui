<p align="center">
  <img src="https://raw.githubusercontent.com/ChoutesOS/.profile/main/assets/banner.png" alt="ChoutesOS" width="100%">
</p>

<p align="center">
  <a href="https://choutes.com">Website</a> &nbsp;&middot;&nbsp;
  <a href="https://choutes.com/download.html">Download</a> &nbsp;&middot;&nbsp;
  <a href="https://help.choutes.com">Help Center</a> &nbsp;&middot;&nbsp;
  <a href="https://blog.choutes.com">News</a> &nbsp;&middot;&nbsp;
  <a href="https://discord.gg/nYdsKv7Fra">Discord</a> &nbsp;&middot;&nbsp;
  <a href="https://www.youtube.com/@ChoutesOS">YouTube</a> &nbsp;&middot;&nbsp;
  <a href="https://www.facebook.com/ChoutesOS">Facebook</a> &nbsp;&middot;&nbsp;
  <a href="https://www.tiktok.com/@choutesproject">TikTok</a> &nbsp;&middot;&nbsp;
  <a href="https://choutes.com/donate.html">Donate</a>
</p>

# Choutes UI

`org.choutes.ui` holds the QML building blocks every ChoutesOS window is drawn with: the colour tokens (Choutes Night and Choutes Day), cards, buttons, switches, info bars, and the window with blur behind it. A small C++ plugin, `org.choutes.ui.effects`, draws the blur, which QML cannot do by itself.

## Build and test

```
cmake -S . -B build -G Ninja -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

Needs Qt 6.6 and KDE Frameworks 6 (Config, WindowSystem).

`gallery.qml` shows every piece in each of its states:

```
qml6 -I build/qml gallery.qml            # Choutes Night
qml6 -I build/qml gallery.qml -- day     # Choutes Day
```

## Package

```
cd packaging && makepkg -s
```

This makes `choutes-ui`, which the ChoutesOS apps depend on.

## Help and bug reports

Ask on the [ChoutesOS Discord server](https://discord.gg/nYdsKv7Fra) or open an issue in this repository. To report a security problem, follow the [security policy](https://github.com/ChoutesOS/.profile/blob/main/SECURITY.md). You can also write to me at [admin@choutes.com](mailto:admin@choutes.com).

## License

GPL-3.0-or-later ([LICENSE](LICENSE)). Credits are in [CREDITS.md](CREDITS.md).

---

<sub>ChoutesOS is developed by Wafiq (Choutes Project) in Malaysia. The ChoutesOS name, logo and artwork are not covered by the license of this repository.</sub>
