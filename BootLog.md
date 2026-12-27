================================================================================
XFINITY Xi6 (Technicolor) — FULL SERIAL BOOT LOG + TEARDOWN NOTES
Captured from a bare PCB via UART on header J903, 115200 8N1.
Serial numbers / device IDs REDACTED for privacy.
================================================================================

HARDWARE
  Board silk:   UIW6019COM MB P.P  REV:1.02A
  SoC:          Broadcom (BCM7271/7268-class ARM), SOC-ID 0x0000010D04101xxx
  RAM:          Samsung
  Storage:      SanDisk SDINBDG4-16G (16 GB eMMC)
  Model:        Xfinity Xi6, DevProfile "xi6brcm - 1.45.0.7 [UCX6020COM]"
  HW ID:        HWID=0x00000DAD PT=0x003D PV=0x0001 PR=0x000B OUI=0x28BE9B

UART / WIRING
  Header J903 (4 pads): VCC - RX - TX - GND
  TX idles at 3.29 V. Console = 115200 8N1.
  TX is OUTPUT-ONLY: spamming breaks (Ctrl-C/Esc/Ctrl-X) and commands
  (stop/halt/nostart/boot/help/banker/printenv/...) into RX during the boot
  window produced ZERO reaction. Boot path is identical every time. No
  interactive BOLT>/CFE> prompt is exposed in production.

FULL BOOT LOG
--------------------------------------------------------------------------------
  [A1][M1][A][M][B1][B]
  PSCI: Init...
  [P1]
  PSCI: v0.2
  AVS: park check
  ***[ Technicolor Stage1 v3.45.21.137 ]***
  DevProfile: xi6brcm - 1.45.0.7 [UCX6020COM]
    SignCert: [CMS CVC Xi6 Stage2 (updatable) 01, r3] BL=3.45 OTP=16
      Loader: S2X1-3.45.21.137
  >>> Stage1 exit <<<
  ____________________________
  ***[ Technicolor Stage2 v3.45.21.137 ]***
  DevProfile: xi6brcm - 1.45.0.7 [UCX6020COM]
    CmsTrack: RW VFY #1
     CmsSign: PROD NR=4 BL=3.45 CC=0 MC=0x0001000E SOCID=0x0000010D04101xxx
      SOC-ID: 0x0000010D04101xxx
   Device ID: MBSN="REDACTED" CSN="REDACTED" TCOM="REDACTED"
  HardwareID: HWID=0x00000DAD PT=0x003D PV=0x0001 PR=0x000B OUI=0x28BE9B
  BankerBlok: FACT#NNN: xi6brcm - 1.45.0.7
    SignCert: [CMS CVC Xi6 Artwork 01] BL=3.45 OTP=16
  Banker Table: BootOrder: MAIN PDRI BDRI
  Bank    State        Full Version      Message
  BDRI-0: Confirmed    203.45.1.62       TX061AEI_BDRI_203.45.1.62.bin
  PDRI-0: TrialBoot#10 213.45.1.68       TX061AEI_PDRI_213.45.1.68-signed.bin [2022-04-06]
  MAIN-0: Confirmed    1.0.0.1           TX061AEI_5.7p4s1_PROD_sey-signed.bin [2022-10-28]
  MAIN-1: Confirmed    1.0.0.1           TX061AEI_5.7p4s1_PROD_sey-signed.bin [2022-10-28]
    SaErr=1046
      Banker: Boot MAIN-0 LaunchKit
    SignCert: [CMS CVC Xi6 PCI 01, r3] BL=3.45 TRK=4 SVN=0 OTP=16   (x3)
      Loader: KRNL-1.0.0.1
  >>> Stage2 exit <<<
  ____________________________
  <console goes silent; kernel hand-off, nothing further on this UART>

SECURE-BOOT CHAIN (why own-code is blocked)
  - Mask ROM (in-silicon) -> Stage1 -> Stage2 -> kernel, each stage CMS/CVC
    signature-verified ("SignCert", "CmsSign: PROD") against a key hash in OTP
    fuses (OTP=16). Anti-rollback via SVN. No unsigned image will run.
  - Multi-bank "Banker" scheme (MAIN/PDRI/BDRI, A/B, TrialBoot/Confirmed).
  - All images PROD-signed (dated 2022-10-28). TrustZone present.


================================================================================
