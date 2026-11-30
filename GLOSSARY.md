# Proxy Audio Device

A macOS audio driver that provides a virtual output device and forwards its audio to another device, so system volume controls work with audio interfaces that ignore them.

## Language

**Proxy Audio Device**:
The virtual audio device provided by this project, which accepts audio from applications and sends it to an **Output Device**.
_Avoid_: proxy device, proxied device, virtual device

**Output Device**:
The audio device that the **Proxy Audio Device** sends audio to.
_Avoid_: proxied device, target device

**Configurator**:
The client process currently authorized to read and change the **Proxy Audio Device**'s settings.
_Avoid_: controller, settings client

**Active Condition**:
The condition that determines when the **Proxy Audio Device** is active: when the **Output Device** is active, while the user is active, or always.
_Avoid_: activation mode, activity mode
