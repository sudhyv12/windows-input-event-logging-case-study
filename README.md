# Windows Systems Programming: Input Event Logging Case Study

An academic C++ systems programming project by Sudhanshu Yadav, focused on understanding Windows input events, multithreading, file I/O, and the security risks of collecting input data.

## Technical concepts explored

- Windows API and event-driven programming.
- Concurrency, periodic processing, and resource management.
- Structured timestamped file logging.
- Data handling, encoding, and confidentiality considerations.

## Security and privacy lessons

Input logging can expose credentials, messages, and sensitive personal information. Any application that collects user input should obtain explicit informed consent, minimize collection to its own application, make collection visible, and offer an immediate stop control. Logs should be kept local, access-controlled, and deleted when no longer needed. Encoding alone does not provide encryption or confidentiality.

## Portfolio scope

This repository intentionally contains only a project overview, not executable input-capture software, background collection or transfer functionality, private logs, screenshots, binaries, credentials, or academic report files. It documents systems-programming concepts without enabling unauthorized monitoring.
