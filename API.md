## Hotkeys

- **hotkey.set(options)➜id**

## Send
Convenience functions for key/text entry.

- **send.keys(...keycodes)**  
  Presses-releases a combination of specified keys.  
  This is equivalent to calling **keyboard.press** and then **keyboard.release*
- **send.char(...charcodes)**
  Presses-releases one or more character keys (`KEYEVENTF_UNICODE`).  
  This is necessary if you want to enter characters that cannot be typed on the current layout.  
- **send.text(string, delay_ms=5)**  
  Types a string of characters with given delay between the key presses.
  

## Keyboard

- **keyboard.check(keycode)➜pressed?**  
  Returns whether the given key is currently held down.  
  You can find key codes on [MSDN](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).  
  For your convenience, all of the constants from the said page are exposed, along with makeshift constants for letters and digit-row keys (`VK_S`, `VK_9`)
- **keyboard.press(...keycodes)**  
  Presses the given keys (key codes as per above).
- **keyboard.release(...keycodes)**  
  Releases the given keys (key codes as per above).
- **keyboard.getlayout()➜HKL**  
  Returns the keyboard layout for the current foreground window, as per `GetKeyboardLayout`.
  

## Mouse

- **mouse.getpos()➜x,y**  
  Returns the current mouse position (screen coordinates).
- **mouse.setpos(x,y)➜ok?**  
  Changes the mouse position.
- **mouse.check(button)➜pressed?**  
  Returns whether the given mouse button is currently held down.  
  Supported buttons are 1 (left), 2 (right), 3 (middle), 4 (X1), 5 (X2).
- **mouse.press(button)**  
  Presses the given mouse button (indexes same as above)
- **mouse.release(button)**  
  Releases the given mouse button (indexes same as above)
- **mouse.scroll(amount, horizontal=false)**  
  Sends a mouse wheel event. Default is vertical scroll.  
  Amount is in lines (`WHEEL_DELTA`) and can be fractional.

## Microphone mute

These functions allow you to mute/unmute your Communications microphone!

- **micmute.get()➜muted?**  
  Returns whether the microphone is currently muted, or `nil` if the status could not be determined.
- **micmute.set(mute)➜muted?**  
  Mutes/unmutes the microphone. Returns new status or `nil` if operation failed.
- **micmute.toggles()➜muted?**  
  Toggles microphone mute status. Returns new status or `nil` if operation failed.

## Timer

- **timer.gettime()➜time_ms**  
  Returns unix time since epoch in milliseconds.
- **sleep(time_ms)**  
  Native `Sleep`.

## Tray icon

- **trayicon.loadicon(path)➜HICON**  
  Loads an ICO file from a specified path.  
  Path can be relative to the script.  
  The icon will be automatically disposed once there are no more references left to it.
- **trayicon.seticon(HICON)➜ok?**  
  Changes the tray icon to the specified one.
- **trayicon.settext(text)➜ok?**  
  Changes mouseover text for the tray icon.