.. _security_features:

Security Features
=================

Espressif SoCs are designed with a comprehensive set of security features to protect devices, data, and communications throughout their lifecycle.

Espressif's portfolio includes both **Xtensa** and **RISC-V** based architectures, each offering robust security capabilities with some advanced features like ESP-TEE being exclusive to RISC-V platforms.

This guide provides an overview of the key security mechanisms available across Espressif platforms, with references to the ESP-IDF Programming Guide, SoC Technical Reference Manuals (TRMs), and datasheets for further details.

Espressif SoC Security & Crypto Feature Matrix
-----------------------------------------------

.. list-table:: Espressif SoC Security & Crypto Feature Matrix
   :header-rows: 1
   :widths: 16 6 6 6 6 6 6 6 6 6 6 6

   * - Feature
     - ESP32
     - S2
     - S3
     - C3
     - C2
     - C6
     - H2
     - P4
     - C5
     - C61
     - S31
   * - AES
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
   * - SHA
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - RSA
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
   * - Secure Boot (RSA)
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
   * - Secure Boot (ECDSA)
     -
     -
     -
     -
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - Secure Boot (Revocation)
     -
     - ✓
     - ✓
     - ✓
     -
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - Flash Encryption
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - PSRAM Encryption
     -
     - ✓
     - ✓
     - NA
     - NA
     - NA
     - NA
     - ✓
     - ✓
     - ✓
     - ✓
   * - HMAC
     -
     - ✓
     - ✓
     - ✓
     -
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
   * - Digital Signature (RSA)
     -
     - ✓
     - ✓
     - ✓
     -
     - ✓
     - ✓
     - ✓
     - ✓
     -
     - ✓
   * - ECC
     -
     -
     -
     -
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - ECDSA
     -
     -
     -
     -
     -
     -
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - APM/TEE
     -
     -
     -
     -
     -
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - Key Manager
     -
     -
     -
     -
     -
     -
     -
     - ✓
     - ✓
     -
     - ✓
   * - DPA Protection
     -
     -
     -
     -
     -
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
     - ✓
   * - AES Pseudo-Round Protection
     -
     -
     -
     -
     -
     -
     - ✓
     - ✓
     - ✓
     -
     - ✓

.. note::
   ✓ indicates the feature is supported in hardware. For documentation and SoC capability details, see the ESP-IDF Security Guide and the respective ``soc_caps.h`` files for each SoC family. ESP32-S31 is officially supported from ESP-IDF v6.1.1.

.. warning::

   - ECDSA based Secure Boot V2 on ESP32-H2, ESP32-P4, ESP32-C5, ESP32-C61, and ESP32-S31 is affected by `Security Advisory AR2026-006 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2026-006_Security_Advisory_Concerning_ECDSA_Secure_Boot_Issue_in_ESP32-H2_ESP32-C5_ESP32-C61_ESP32-P4_ESP32-S31_EN.pdf>`_: the ROM can accept an invalid signature. This issue will be fixed in the next hardware revision of these SoCs. Until then, ESP-IDF does not offer this scheme by default, see the warning in the `ESP-IDF Secure Boot Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/security/secure-boot-v2.html>`__. Use the RSA based scheme where the SoC supports it.
   - The Key Manager peripheral is present on ESP32-P4, ESP32-C5, and ESP32-S31, but ESP-IDF has disabled support for it on all SoCs in the master branch and in the current release branches (as of v5.5.6 and v6.1.1), so it is not offered as a production feature at this time.


Platform Security
-----------------

Secure Boot
~~~~~~~~~~~
Secure Boot ensures that only authenticated firmware is executed on the device, forming a chain of trust from the bootloader to the application. Signature verification occurs at boot and during OTA updates.

- **Key documentation:**

  - `ESP-IDF Secure Boot Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/secure-boot-v2.html>`_

Flash/PSRAM Encryption
~~~~~~~~~~~~~~~~~~~~~~
Flash Encryption protects the confidentiality of code and data stored in off-chip flash and PSRAM memory by encrypting contents transparently.

- **Key documentation:**
  
  - `ESP-IDF Flash Encryption Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/flash-encryption.html>`_
  - See the "External Memory Encryption and Decryption" chapter in the SoC TRM and datasheet for supported algorithms and configuration.

Device Identity & Digital Signature
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Espressif SoCs provide hardware-accelerated digital signature peripherals (RSA, ECDSA) for secure device identity and cryptographic operations. Private keys can be stored in eFuse and are inaccessible to software.

- **Key documentation:**
  
  - `ESP-IDF Digital Signature (DS) Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/api-reference/peripherals/ds.html>`_
  - `ESP-IDF ECDSA Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/peripherals/ecdsa.html>`_
  - Refer to the "Digital Signature" and "eFuse" sections in the SoC TRM.

Memory Protection
~~~~~~~~~~~~~~~~~
Memory protection mechanisms (e.g., PMS, PMP) enforce access permissions on memory regions, helping prevent code injection and privilege escalation.

- **Key documentation:**
  
  - `ESP-IDF Security Overview: Memory Protection <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/security.html#memory-protection>`_
  - See the "Permission Control" chapter in the SoC TRM.

Protection Against Side-Channel Attacks
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Features such as DPA (Differential Power Analysis) protection and AES pseudo-rounds are implemented to mitigate side-channel attacks on cryptographic operations.

- **Key documentation:**
  
  - `ESP-IDF Security Overview: Side-Channel Protection <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/security/security.html#protection-against-side-channel-attacks>`_

Debug Interface Control
~~~~~~~~~~~~~~~~~~~~~~~
JTAG and UART download interfaces can be permanently or temporarily disabled via eFuse or HMAC, reducing the attack surface on production devices.

- **Key documentation:**
  
  - `ESP-IDF Security Overview: Debug Interfaces <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/security.html#debug-interfaces>`_
  - See the "Debug" and "eFuse" chapters in the SoC TRM.

Network Security
----------------

Espressif’s SDK ensures encrypted and authenticated communication over Wi-Fi, Bluetooth, and Thread. With support for Transport Layer Security (TLS), devices can communicate with cloud services and other network peers in secure and authenticated manner.

- **Key documentation:**
  
  - `Network Security Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/security.html#network-security>`_

Product Security
----------------

Secure OTA Updates
~~~~~~~~~~~~~~~~~~
Over-the-air updates are supported with secure transport (HTTPS), image signing, and optional anti-rollback protection to ensure only trusted firmware is installed.

- **Key documentation:**
  
  - `ESP-IDF Secure OTA Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/security.html#secure-ota-over-the-air-updates>`_
  - `ESP-IDF Anti-Rollback Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/security.html#anti-rollback-protection>`_

Secure Storage
~~~~~~~~~~~~~~
Sensitive data (e.g., Wi-Fi credentials) can be stored in encrypted NVS partitions, leveraging the platform's flash encryption.

- **Key documentation:**
  
  - `ESP-IDF NVS Encryption Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/security.html#secure-storage>`_

Secure Device Control
~~~~~~~~~~~~~~~~~~~~~
ESP-IDF provides secure local and remote device control over Wi-Fi/Ethernet (HTTP) or BLE, using the ESP Local Control component.

- **Key documentation:**
  
  - `ESP-IDF ESP Local Control Guide <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/api-reference/protocols/esp_local_ctrl.html>`_

Security Policy & Updates
-------------------------

Espressif maintains a proactive security policy, publishing advisories and providing regular software updates to address vulnerabilities.

- **Key documentation:**
  
  - `ESP-IDF Security Policy <https://github.com/espressif/esp-idf/blob/master/SECURITY.md>`_
  - `Espressif Security Advisories <https://github.com/espressif/esp-idf/security/advisories>`_

Further Reading
---------------

- `ESP-IDF Security Overview <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/security/security.html>`_
- Refer to the ESP SoC Technical Reference Manuals and datasheets for hardware-specific details.
