<img width="1344" height="756" alt="image_f23d3528" src="https://github.com/user-attachments/assets/e19c50cb-15b9-42b6-9df5-a486c6ac5f91" />

# Fix Laptop Screen Brightness Keys on Ubuntu / Linux

## Overview
On many laptops running Ubuntu or other Debian-based Linux distributions (such as ASUS, Lenovo, Dell, HP, Acer, and MSI), the function (`Fn`) brightness control keys may fail to respond. This commonly happens due to conflicts between the Linux kernel's ACPI backlight interface and vendor/GPU drivers (especially on hybrid AMD/Intel + NVIDIA systems). 

Forcing the kernel to use native backlight control via GRUB resolves this issue across most laptop brands.

---

## Step-by-Step Guide

### 1. Open the GRUB Configuration File
Press `Ctrl + Alt + T` to open the terminal, paste the following command, and press `Enter` (type your password when prompted—characters will remain hidden):

```bash
sudo nano /etc/default/grub
```

### 2. Edit the Kernel Parameters
Use the arrow keys to navigate down to the line that says:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

*(Note: If there are already other parameters inside the quotes, keep them.)*

Add `acpi_backlight=native` inside the quotation marks so it looks like this:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_backlight=native"
```

### 3. Save and Exit `nano`
* Press `Ctrl + O` (the letter O, not zero) to save the file.
* Press `Enter` to confirm the file name.
* Press `Ctrl + X` to exit the editor.

### 4. Update GRUB and Reboot
Back in the terminal, run this command to apply the configuration changes and restart your laptop:

```bash
sudo update-grub && sudo reboot
```

---

## Alternative Flags (If `native` Doesn't Work)
Depending on your laptop's GPU and BIOS implementation, if `acpi_backlight=native` does not work, repeat Steps 1–4 by replacing `native` with one of the following values:
* `acpi_backlight=vendor` (Commonly needed for older Lenovo, Dell, or Acer models)
* `acpi_backlight=video` (Forces standard ACPI video driver)
* `nvidia.NVreg_EnableBacklightHandler=1` (Helpful for certain NVIDIA-only setups)

---

## Verification & Results

Once the laptop boots back up, test your `Fn` + Brightness keys and record your results below:

* **Laptop Model & GPU:** `[e.g., Lenovo Legion / Dell Inspiron - AMD + NVIDIA]`
* **Brightness Keys Working:** `[Yes / No]`
* **`update-grub` Output / Errors:**
  ```text
  # Paste any terminal output or error messages here
  ```
