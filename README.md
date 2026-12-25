# Choutes UI

`org.choutes.ui`, the QML building blocks every ChoutesOS window is drawn
with: the colour tokens (Choutes Night and Choutes Day), cards, buttons,
switches, info bars and the window with blur behind it. A small C++ plugin,
`org.choutes.ui.effects`, does the blur, which QML cannot do by itself.

## Build and test

    cmake -S . -B build -G Ninja -DBUILD_TESTING=ON
    cmake --build build
    ctest --test-dir build --output-on-failure

Needs Qt 6.6 and KDE Frameworks 6 (Config, WindowSystem).

`gallery.qml` shows every piece in its states:

    qml6 -I build/qml gallery.qml            (Choutes Night)
    qml6 -I build/qml gallery.qml -- day     (Choutes Day)

## Package

    cd packaging && makepkg -s

This makes `choutes-ui`, which the ChoutesOS apps depend on.

## License

GPL-3.0-or-later (`LICENSE`). See `CREDITS.md`.
