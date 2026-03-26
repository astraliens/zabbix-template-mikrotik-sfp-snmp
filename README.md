# Zabbix Template: MikroTik SFP Optical (SNMP)

This is a Zabbix 7.0+ template for monitoring SFP and GPON optical modules in MikroTik routers using SNMP.

## Key Features

*   **Low-Level Discovery (LLD):** Automatically discovers all active SFP/GPON modules with optical diagnostic capabilities.
*   **Comprehensive Metrics:** Collects DOM (Digital Optical Monitoring) parameters.
*   **Threshold Management:** Pre-configured triggers with customizable macros for easy alerting management.
*   **Visualizations:** Built-in graph prototypes for optical power, temperature, and electrical stats.
*   **Change Tracking:** Alerts on SFP module replacement (Serial Number and Wavelength changes).

## Monitored Items

The template collects the following data via SNMP:

- **Identity:** Manufacturer, Serial Number, Module Name.
- **Physical States:** Temperature (°C), Supply Voltage (V).
- **Optical Stats:** Tx/Rx Optical Power (dBm), Wavelength (nm).
- **Electrical Stats:** Tx Bias Current (mA).
- **Status Flags:** Rx Loss, Tx Fault.

## Requirements

- **Zabbix Version:** 7.0 or newer.
- **Device:** MikroTik RouterOS device with SFP/SFP+/GPON ports supporting DOM.
- **Protocol:** SNMP enabled on the MikroTik device (v2c or v3 recommended).
- **OID Base:** `1.3.6.1.4.1.14988.1.1.19.1.1` (`mtxrOpticalTableEntry`).

## Installation

1.  Download the `Template Net MikroTik SFP Optical (SNMP).yaml` file.
2.  In your Zabbix web interface, go to **Data collection > Templates**.
3.  Click **Import** and select the `.yaml` file.
4.  Link the template to your MikroTik router.
5.  Ensure the hosts have the correct SNMP interface configured.

## Configuration (Macros)

You can tune the alerting thresholds by modifying the following macros at the template or host level:

| Macro | Default Value | Description |
| :--- | :--- | :--- |
| `{$SFP.RX.POWER.MIN.WARN}` | `-18` | Minimum Rx power warning threshold (dBm) |
| `{$SFP.RX.POWER.MAX.WARN}` | `-3` | Maximum Rx power warning threshold (dBm) |
| `{$SFP.TX.POWER.MIN.WARN}` | `-10` | Minimum Tx power warning threshold (dBm) |
| `{$SFP.TX.POWER.MAX.WARN}` | `3` | Maximum Tx power warning threshold (dBm) |
| `{$SFP.TEMP.MAX.WARN}` | `60` | Maximum temperature warning threshold (°C) |
| `{$SFP.TEMP.MAX.CRIT}` | `70` | Maximum temperature critical threshold (°C) |
| `{$SFP.TX.BIAS.MAX.WARN}` | `22` | Maximum Tx bias current warning threshold (mA) |
| `{$SFP.VOLT.MIN.WARN}` | `3.1` | Minimum supply voltage warning threshold (V) |
| `{$SFP.VOLT.MAX.WARN}` | `3.4` | Maximum supply voltage warning threshold (V) |

## Notes

- Not all SFP modules expose full DOM data
- Values depend on:
- Transceiver vendor
- Some GPON modules may have limited support