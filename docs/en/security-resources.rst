Security Resources
==================

ESP-IDF Security Dashboard
--------------------------

The `ESP-IDF Security Dashboard <https://espressif.github.io/esp-idf-security-dashboard/>`_ is a public vulnerability database that provides comprehensive tracking of security issues across ESP-IDF versions. This essential tool helps developers and manufacturers maintain secure firmware throughout their product lifecycle.

**Key Features:**

- **CVE Mapping**: Maps all known CVEs to their impacted ESP-IDF versions
- **Version Tracking**: Quickly identifies affected releases and patched versions  
- **Risk Assessment**: Enables periodic firmware audits for ongoing compliance
- **Compliance Support**: Essential for regulatory requirements under CRA, RED-DA and similar frameworks

**Usage Recommendations:**

- **Pre-Launch**: Verify firmware against known vulnerabilities before shipping
- **Post-Launch**: Periodically scan firmware versions against the latest dashboard data
- **Update Planning**: Use dashboard information to prioritize security updates and OTA deployments
- **Compliance Documentation**: Reference dashboard findings in regulatory audit documentation

The security dashboard is integrated with ESP-IDF's long-term support policy, ensuring that critical security fixes are tracked and delivered through LTS branches for at least 30 months.

ESP-IDF Security Vulnerabilities Summary
----------------------------------------

.. list-table:: ESP-IDF Security Vulnerabilities
   :header-rows: 1
   :widths: 20 20 25 25

   * - CVE Number
     - Espressif Advisory
     - Impact
     - Advisory Pointer
   * - CVE-2026-113783
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-ch63-jxm5-vmvf <https://github.com/espressif/esp-idf/security/advisories/GHSA-ch63-jxm5-vmvf>`_
   * - CVE-2026-113782
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-c26h-gm53-qg83 <https://github.com/espressif/esp-idf/security/advisories/GHSA-c26h-gm53-qg83>`_
   * - CVE-2026-113781
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-rjvf-fxv5-x87j <https://github.com/espressif/esp-idf/security/advisories/GHSA-rjvf-fxv5-x87j>`_
   * - CVE-2026-113780
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-49x8-xqjg-2pjg <https://github.com/espressif/esp-idf/security/advisories/GHSA-49x8-xqjg-2pjg>`_
   * - CVE-2026-81508
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-xcpr-5mqp-9qvv <https://github.com/espressif/esp-idf/security/advisories/GHSA-xcpr-5mqp-9qvv>`_
   * - CVE-2026-81507
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-v335-fxwc-rc44 <https://github.com/espressif/esp-idf/security/advisories/GHSA-v335-fxwc-rc44>`_
   * - CVE-2026-55687
     - NA (Published on GitHub)
     - Applicable for ESP-IDF (ESP32-P4 SoC only)
     - `GHSA-v6r2-f6p2-88cj <https://github.com/espressif/esp-idf/security/advisories/GHSA-v6r2-f6p2-88cj>`_
   * - CVE-2026-46532
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-3pp8-42fh-3j3c <https://github.com/espressif/esp-idf/security/advisories/GHSA-3pp8-42fh-3j3c>`_
   * - CVE-2026-45542
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-9r76-858f-v6jh <https://github.com/espressif/esp-idf/security/advisories/GHSA-9r76-858f-v6jh>`_
   * - CVE-2026-45541
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-3j8v-xgrq-5vg8 <https://github.com/espressif/esp-idf/security/advisories/GHSA-3j8v-xgrq-5vg8>`_
   * - CVE-2026-45329
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-w82j-7q63-7pqm <https://github.com/espressif/esp-idf/security/advisories/GHSA-w82j-7q63-7pqm>`_
   * - CVE-2026-45328
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-mmgp-73p4-92xp <https://github.com/espressif/esp-idf/security/advisories/GHSA-mmgp-73p4-92xp>`_
   * - CVE-2026-45160
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-g764-gwc3-75m5 <https://github.com/espressif/esp-idf/security/advisories/GHSA-g764-gwc3-75m5>`_
   * - CVE-2026-25532
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-m2h2-683f-9mw7 <https://github.com/espressif/esp-idf/security/advisories/GHSA-m2h2-683f-9mw7>`_
   * - CVE-2026-25508
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-9j5x-rf36-54x9 <https://github.com/espressif/esp-idf/security/advisories/GHSA-9j5x-rf36-54x9>`_
   * - CVE-2026-25507
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-h7r3-gmg9-xjmg <https://github.com/espressif/esp-idf/security/advisories/GHSA-h7r3-gmg9-xjmg>`_
   * - CVE-2025-68474
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-43gh-7r4f-qp57 <https://github.com/espressif/esp-idf/security/advisories/GHSA-43gh-7r4f-qp57>`_
   * - CVE-2025-68473
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-hmjj-rjvv-w8pq <https://github.com/espressif/esp-idf/security/advisories/GHSA-hmjj-rjvv-w8pq>`_
   * - CVE-2025-66409
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-qhf9-vr2h-jh96 <https://github.com/espressif/esp-idf/security/advisories/GHSA-qhf9-vr2h-jh96>`_
   * - CVE-2025-65092
     - NA (Published on GitHub)
     - Applicable for ESP-IDF (ESP32-P4 SoC only)
     - `GHSA-vcw6-jc3p-4gj8 <https://github.com/espressif/esp-idf/security/advisories/GHSA-vcw6-jc3p-4gj8>`_
   * - CVE-2025-64342
     - NA (Published on GitHub)
     - Applicable for ESP-IDF (ESP32 SoC only)
     - `GHSA-8mg7-9qpg-p92v <https://github.com/espressif/esp-idf/security/advisories/GHSA-8mg7-9qpg-p92v>`_
   * - CVE-2025-55297
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-9w88-r2vm-qfc4 <https://github.com/espressif/esp-idf/security/advisories/GHSA-9w88-r2vm-qfc4>`_
   * - CVE-2025-52471
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-hqhh-cp47-fv5g <https://github.com/espressif/esp-idf/security/advisories/GHSA-hqhh-cp47-fv5g>`_
   * - CVE-2024-53845
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-wm57-466g-mhrr <https://github.com/espressif/esp-idf/security/advisories/GHSA-wm57-466g-mhrr>`_
   * - CVE-2024-30949
     - NA
     - ESP-IDF does not use system call implementations from Newlib
     - NA
   * - CVE-2024-28183
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-22x6-3756-pfp8 <https://github.com/espressif/esp-idf/security/advisories/GHSA-22x6-3756-pfp8>`_
   * - CVE-2023-35818
     - AR2023-005
     - ESP32 Chip Revision v3.0/v3.1
     - `AR2023-005 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2023-005%20Security%20Advisory%20Concerning%20Bypassing%20Secure%20Boot%20and%20Flash%20Encryption%20Using%20EMFI%20EN.pdf>`_
   * - CVE-2023-24023
     - AR2023-010
     - Applicable for ESP-IDF
     - `AR2023-010 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2023-010%20Security%20Advisory%20Concerning%20the%20Bluetooth%20BLUFFS%20Vulnerability%20EN.pdf>`_
   * - CVE-2023-52160
     - AR2024-003
     - Applicable for ESP-IDF
     - `AR2024-003 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2024-003%20Security%20Advisory%20for%20PEAP%20Phase-2%20authentication%20EN.pdf>`_
   * - CVE-2022-24893
     - NA (Published on GitHub)
     - Applicable for ESP-IDF
     - `GHSA-7f7f-jj2q-28wm <https://github.com/espressif/esp-idf/security/advisories/GHSA-7f7f-jj2q-28wm>`_
   * - CVE-2021-32020
     - NA
     - ESP-IDF uses its own heap allocator; not applicable
     - NA
   * - CVE-2021-43997
     - NA
     - Not applicable for Espressif chips
     - NA
   * - CVE-2021-3420
     - AR2021-005
     - Not applicable for ESP-IDF
     - NA
   * - CVE-2021-31571
     - AR2021-005
     - Applicable for ESP-IDF
     - `AR2021-005 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2021-005%20Security%20Advisory%20on%20BadAlloc%20Vulnerabilities.pdf>`_
   * - CVE-2021-31572
     - AR2021-005
     - Applicable for ESP-IDF
     - `AR2021-005 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2021-005%20Security%20Advisory%20on%20BadAlloc%20Vulnerabilities.pdf>`_
   * - CVE-2021-28139
     - AR2021-004
     - Applicable for ESP-IDF
     - `AR2021-004 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2021-004%20Bluetooth%20Security%20Advisory.pdf>`_
   * - CVE-2020-22283
     - NA
     - Applicable for ESP-IDF
     - Fix in ESP-IDF >= v4.4.1
   * - CVE-2020-22284
     - NA
     - Applicable for ESP-IDF
     - Fix in ESP-IDF >= v4.4.1
   * - CVE-2020-26142
     - AR2023-008
     - Applicable for ESP-IDF
     - `AR2023-008 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2023-008%20Security%20Advisory%20for%20WLAN%20FragAttacks%20v1.1%20EN_0.pdf>`_
   * - CVE-2020-12638
     - AR2020-002
     - Applicable for ESP-IDF
     - `AR2020-002 <https://www.espressif.com/sites/default/files/advisory_downloads/AR2020-002%20Security%20Advisory%20Concerning%20Wi-Fi%20Authentication%20Bypass%20V1.1%20EN.pdf>`_

Additional Resources
--------------------

**Security Blog & Updates**

Visit the `Espressif Security Blog <https://developer.espressif.com/tags/security/>`_ for implementation guides, compliance updates, technical deep dives, and the latest security insights for Espressif platforms.

