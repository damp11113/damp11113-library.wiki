# WindowsTaskbar
The WindowsTaskbar class allows manipulation of taskbar progress, state, icon, and title in Windows environments. It's particularly useful when you want to display progress or status of a process within the taskbar.

## Example
### 1. Console only
```py
import time
from damp11113 import WindowsTaskbar

taskbar = WindowsTaskbar()

taskbar.setIcon("favicon.ico")
taskbar.setTitle("test")

# Example usage:
for i in range(101):
    taskbar.setProgress(i)
    if i >= 80:
        taskbar.setState("error")
    elif i >= 50:
        taskbar.setState("paused")
    time.sleep(0.01)

taskbar.reset()
```
Output:
![Recording 2023-11-20 230943](https://github.com/damp11113/damp11113-library/assets/64675096/f1e4838f-c35a-44c8-a8b9-8bd7986ad50c)

### 2. PyQt5
```py
import sys
from PyQt5.QtWidgets import QApplication, QWidget, QPushButton, QVBoxLayout
from PyQt5 import QtGui
from damp11113 import WindowsTaskbar
import time

class MyWindow(QWidget):
    def __init__(self):
        super().__init__()

        QApplication.processEvents()
        self.setGeometry(100, 100, 400, 300)
        self.setWindowTitle('TaskBar Progress bar example')

        button = QPushButton('Click me!', self)

        # Connect the button click event to a function
        button.clicked.connect(self.start)

        # Create a layout and add the button to it
        layout = QVBoxLayout()
        layout.addWidget(button)

        # Set the layout for the main window
        self.setLayout(layout)

        self.show()

        self.setWindowIcon(QtGui.QIcon("damp11113face.png"))

        self.taskbar = WindowsTaskbar(hwnd=int(self.winId()))


    def start(self):
        # Example usage:
        for i in range(101):
            QApplication.processEvents()
            self.taskbar.setProgress(i)
            if i >= 80:
                self.taskbar.setState("error")

            elif i >= 50:
                self.taskbar.setState("paused")

            time.sleep(0.01)

        self.taskbar.reset()


if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = MyWindow()

    sys.exit(app.exec_())
```
Output: 

![Recording 2023-11-20 231129](https://github.com/damp11113/damp11113-library/assets/64675096/a1ad9654-4ac6-4576-8254-3915c0e566b1)

# WindowsSimpleTray
The WindowsSimpleTray class facilitates the creation of a simple system tray icon in Windows using Python. It enables the addition of custom menus and actions triggered by various mouse events such as clicks and double-clicks on the system tray icon.

## Example
```py
from damp11113 import WindowsSimpleTray

def display_message(sysTrayIcon):
    print("Hello from the system tray!")

def exit_application(sysTrayIcon):
    print("Exiting the application.")
    sysTrayIcon.destroy(sysTrayIcon.hwnd, 0, 0, 0)

def main():
    icon = "favicon.ico"
    menu_options = (
        ("Display Message", None, display_message),
        (None, None, None), # spacer
        ("Exit", None, exit_application),
    )

    SysTrayIcon = WindowsSimpleTray(icon, menu_options)
    SysTrayIcon.loop()

if __name__ == "__main__":
    main()
```
Output:

![Recording 2023-11-20 231915](https://github.com/damp11113/damp11113-library/assets/64675096/1c2366e9-97d5-4a3f-b873-a09dead56bdf)