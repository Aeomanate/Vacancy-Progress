# Technical references

Primary-source references used to establish the initial technical direction. Check the documentation version that matches the exact Qt/CMake/compiler toolchain selected for implementation.

## Qt 6 and QML

- [Qt 6.12 documentation](https://doc.qt.io/qt-6/) — current Qt documentation landing page observed during research.
- [Introduction to Qt](https://doc.qt.io/qt-6/qt-intro.html) — Qt's UI technology and cross-platform overview.
- [Getting started with Qt Quick applications](https://doc.qt.io/qt-6.10/qmlapplications.html) — QML and Qt Quick concepts.
- [QML and C++ integration overview](https://doc.qt.io/qt-6.10/qtqml-cppintegration-overview.html) — separating UI and application logic.
- [Qt Quick](https://doc.qt.io/qt-6/qtquick-index.html) — module overview and CMake integration.
- [Using C++ models with Qt Quick views](https://doc.qt.io/qt-6/qtquick-modelviewsdata-cppmodels.html) — exposing C++ models to QML.
- [QAbstractListModel](https://doc.qt.io/qt-6/qabstractlistmodel.html) — list model contract.
- [QSqlDatabase](https://doc.qt.io/qt-6/qsqldatabase.html) — connection lifecycle, transactions, and thread affinity.
- [Qt thread support](https://doc.qt.io/qt-6/threads-modules.html) — SQL connection thread restrictions.
- [Supported platforms, Qt 6.10](https://doc.qt.io/qt-6.10/supported-platforms.html) — specific tested platform/toolchain matrix for that release.
- [Deploying Qt applications](https://doc.qt.io/qt-6.10/deployment.html) — runtime libraries and plugin deployment.
- [Qt for Android](https://doc.qt.io/qt-6/android.html) — Android integration and build approach.

## SQLite

- [SQLite transactions](https://sqlite.org/lang_transaction.html) — transaction behavior and rollback.
- [SQLite foreign-key support](https://www.sqlite.org/foreignkeys.html) — foreign keys are disabled by default unless enabled per connection; indexing child keys.
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html) — concurrency model, same-host limitation, checkpointing, and trade-offs.

## C++ and build engineering

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — resource management, RAII, ownership, interfaces, and concurrency guidance.
- [CMake tutorial: Testing and CTest](https://cmake.org/cmake/help/latest/guide/tutorial/Testing%20and%20CTest.html) — registering and running tests.

## Career research

- [N-iX — Senior C++/Qt Engineer](https://careers.n-ix.com/jobs/4383795101-c-c-senior/)
- [Digipal — Senior Qt Developer](https://ua.linkedin.com/jobs/view/senior-qt-developer-at-digipal-4402460920)
- [Trinetix — C++ Developer with Qt/QML](https://jobs.dou.ua/companies/trinetix/vacancies/380240/)

Career listings were checked on 2026-12-22. See `docs/research/CAREER_REQUIREMENTS.md` for the observed competency summary and caveats.
