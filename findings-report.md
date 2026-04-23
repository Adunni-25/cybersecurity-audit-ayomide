# Findings Report

## Auditor
Tijani Ayomide

## Target Audited
Home Wi-Fi / Small Office Network

## Date of Audit
23rd April, 2026.

---

## Summary
I carried out a basic cybersecurity audit on my home Wi-Fi network to identify 
common security weaknesses. The audit covered encryption settings, router admin 
credentials, connected devices, firmware status, WPS configuration, and SSID 
naming. The goal was to understand the current security posture of the network 
and identify areas needing improvement.

---

## Findings

### 1. Wi-Fi Password Strength
The Wi-Fi password is approximately 8 characters long and contains a mix of 
uppercase letters, lowercase letters, and numbers. However, it does not include 
special characters and falls below the recommended minimum length of 12 
characters. This makes it potentially vulnerable to brute force attacks.

### 2. Encryption Type
The network is using WPA2-PSK encryption, which is the current industry standard 
for home networks and is considered secure. WPA3 would be stronger but is not 
supported by the router.

### 3. Router Admin Credentials
The router admin panel is still using the default username "admin" and the 
default password has not been changed. This is a critical vulnerability as 
default credentials are publicly known and can be exploited by anyone who gains 
access to the network.

### 4. WPS (Wi-Fi Protected Setup)
No WPS toggle was found on the router dashboard. The feature appears to be 
disabled or unavailable at the firmware level on this Airtel router, which is 
a positive security outcome.

### 5. Connected Devices
Three devices were found connected to the network — a personal laptop, a 
smartphone, and a CCTV camera. All devices were recognised and accounted for. 
No unauthorised devices were detected. However, the CCTV camera is an IoT 
device and may not receive regular security updates, making it a potential 
weak point on the network.

### 6. Router Firmware
The current firmware version is C125_AIRTEL-20230301, which indicates it was 
last updated in March 2023 — over two years ago. No manual update option is 
available as Airtel controls firmware updates remotely. Outdated firmware may 
contain unpatched security vulnerabilities.

### 7. SSID (Network Name)
The Wi-Fi network name does not contain any personal information such as a 
name or address, which is good practice. However, it does reveal the router 
brand, which could give an attacker minor hints about the device being used.

---

## Overall Risk Level
**Medium-High Risk**

## Justification
The network has solid encryption (WPA2-PSK) and no unknown devices connected, 
which are positive signs. However, the use of default router admin credentials 
is a critical vulnerability that alone significantly raises the risk level. 
Combined with an outdated firmware version and a Wi-Fi password that is shorter 
than recommended, the network requires immediate attention in at least two areas 
before it can be considered adequately secured.
