# Sports Complex Manager — C++ / Qt

Desktop application to manage a sports complex, built in a team during the C++ integrated project at ESPRIT (2nd year, 2021). Each team member was in charge of one module; the app brings them together and talks to an **Arduino** board over the serial port.

## Modules
- **Staff, sports, fields, participants, spectators and accommodation** — CRUD with search and sorting on a database through ODBC (Qt SQL)
- **Invoices** — PDF generation and sending by e-mail
- **Statistics** — charts with Qt Charts and QCustomPlot
- **Excel export** and **QR code** generation
- **Chat** — small client/server messaging over TCP
- **Arduino** — serial communication with an Arduino Uno (QtSerialPort)
- **Prediction** — a linear-regression model written from scratch in C++ (gradient descent on a CSV dataset)

## Stack
C++11 · Qt 5 (Widgets, SQL, Charts, SerialPort, Network, PrintSupport) · ODBC database · Arduino

## Build
1. Install Qt 5.9+ with MinGW
2. Open `integration.pro` in Qt Creator
3. Configure the ODBC data source in `connection.cpp`
4. Build and run
