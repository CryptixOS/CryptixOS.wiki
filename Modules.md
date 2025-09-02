# CryptixOS Kernel Modules

## Overview

CryptixOS supports loadable kernel modules, allowing you to extend the kernel at runtime without recompiling or rebooting. A module is a dynamically linked piece of code that can register drivers, subsystems, or hooks into the kernel.

This page describes:
- Module structure
- Required macros and metadata
- Initialization / teardown
- Dependencies between modules
- Example: AT keyboard driver

## 📦 Module Structure

A typical module consists of:
- **Includes** – headers for kernel APIs and drivers.
- **Implementation** – your driver or subsystem code.
- **Emit & registration functions** – integration with kernel subsystems.
- **Module metadata** – macros for licensing, authorship, dependencies.
- **Entry point** – function called when the module is loaded.

## 📝 Required Macros

Every module should define the following macros:

```cpp
CTOS_MODULE_AUTHOR("your_name");
CTOS_MODULE_DESCRIPTION("Short description of the module");
CTOS_MODULE_LICENSE("GPL-3"); // or compatible license
CTOS_MODULE_VERSION("0.1");
CTOS_MODULE_SOFTDEP("pre: dependency"); // optional
```
* AUTHOR → your name or handle
* DESCRIPTION → one-line explanation
* LICENSE → must be GPL-compatible (GPL-2, GPL-3, MIT, etc.)
* VERSION → semantic version of the module
* SOFTDEP → optional soft dependency (pre: or post: another module)

## 🚀 Initialization

Modules must define an init function. This function is executed when the module is loaded into the kernel:

```cpp
extern "C" CTOS_EXPORT bool ModuleInit() {
    LogInfo("MyModule: Loaded successfully!"); // Register devices, hooks, etc.
    return true; // return false to fail loading
}
```
You register it with:
`MODULE_INIT(module_name, ModuleInit);`

## 🔌 Example: AT Keyboard Driver

Here’s the AT keyboard driver as a module:
```cpp
#include <AtKeyboard.hpp>
#include <Library/Logger.hpp>
#include <Library/Module.hpp>

CTOS_MODULE_AUTHOR("v1tr10l7");
CTOS_MODULE_DESCRIPTION("i8042 atkbd keyboard driver");
CTOS_MODULE_LICENSE("GPL-3");
CTOS_MODULE_VERSION("0.2");
CTOS_MODULE_SOFTDEP("pre: i8042");

extern "C" CTOS_EXPORT bool ModuleInit() {
    LogInfo("Hello, World from Kernel Module");
    auto ctrl = I8042::Instance();
    auto kbd = CreateRef<AtKeyboard>(ctrl, SerioDevicePort::ePort1, Ps2ScanCodeSet::eSet1);
    DeviceManager::RegisterCharDevice(kbd.Raw());
    ctrl->RegisterPort(SerioDevicePort::ePort1, kbd);
    return true;
}

MODULE_INIT(atkbd, ModuleInit);
```
## 🔗 Dependencies

Modules can depend on other modules. For example, atkbd requires i8042.

This is declared with:
```cpp
CTOS_MODULE_SOFTDEP("pre: i8042");
```
This ensures the i8042 controller module is loaded before the keyboard driver.

## 📜 Guidelines

* Keep modules small – one driver or subsystem per module.
* Log useful info – use LogInfo/LogError during init.
* Avoid globals – rely on kernel managers (DeviceManager, TTY, etc.).
* Always check return values – if init fails, return false.
* Respect license compliance – GPL-3 is the default for CryptixOS modules.
