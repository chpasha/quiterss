# Fork of QuiteRss, ported to Qt6

Most changes affect the deprecated QtWebKit, which was mostly replaced by QtWebEngine. However a lot of functionality from QtWebKit is not available in QtWebEngine.
Multiple features are probably broken now, like additional RSS link detection within feeds or adblock, but core functionality should work.

## Dependencies

(Debian 13)
```
qt6-base-dev qt6-multimedia-dev qt6-webengine-dev qt6-5compat-dev qt6-tools-dev-tools
```

## Building

```sh
mkdir build && cd build
qmake6 CONFIG+=release PREFIX=/usr/local ../QuiteRSS.pro
make -j3
make install
```

## QtWebEngine Notes

- DOM manipulation changed, there is no "Element" class anymore and most queries/modifications must now run asynchronously through JavaScript via `QtWebEnginePage->runJavaScript("code", [](QVariant result){ ...callback... })`.
- Multiple signals that are present (and were used) in QtWebKit are not present in QtWebEngine

# Original README

Copyright (C) 2011-2021 QuiteRSS Team <quiterssteam@gmail.com>

QuiteRSS is a open-source cross-platform RSS/Atom news feeds reader written on Qt/C++

Idea: Quite fast and comfortable to user

Links:
* Website: https://quiterss.org
* Git repository: https://github.com/QuiteRSS/quiterss
* Issue tracker: https://github.com/QuiteRSS/quiterss/issues
* Translations: https://www.transifex.com/projects/p/quiterss/
