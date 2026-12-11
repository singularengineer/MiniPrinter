# 🖨️ Hand mini printer (Bluetooth Thermal printer - GB01)

This script is vibe coded with GitHub Copilot

A Python utility for sending text or monochrome images to a GB01 Bluetooth LE thermal printer.

The script uses [Bleak](https://github.com/hbldh/bleak) for Bluetooth communication and Pillow to prepare 384-pixel-wide 1-bit images for the printer.

## 📋 Requirements

- Windows with Bluetooth LE support
- Python 3
- A GB01 printer
- Required Python packages:
  - `bleak`
  - `Pillow`

The project includes a `.venv` environment. From the project directory, activate it with:

```powershell
.venv\Scripts\Activate.ps1
```

If the environment is not present or needs to be recreated, install the dependencies with:

```powershell
python -m pip install bleak Pillow
```

## 🚀 Usage

Power on the printer and make sure it is not paired in Windows Bluetooth settings.

By default, `MiniPrinter.py` prints `output.png`:

```powershell
python MiniPrinter.py
```

To print text instead, replace the image-loading line in the `__main__` block:

```python
image = create_text_image("Hello from Python!\nGB01 BLE Printer")
```

## ⚙️ How It Works

- Scans for a Bluetooth device named `GB01`
- Connects over GATT using characteristic `0000ae01-0000-1000-8000-00805f9b34fb`
- Resizes input images to a 384-pixel print width
- Converts images to 1-bit monochrome
- Encodes each horizontal pixel row using the GB01 packet format
- Sends data in small chunks for Windows BLE MTU compatibility
