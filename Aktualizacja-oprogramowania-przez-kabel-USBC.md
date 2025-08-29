Jeśli aktualizujesz MorseTutora z wersją mniejszą niż 4 po aktualizacji będiesz miał prawdopodnie błąd "ERROR CODE: XXXXX". Prześlij mi ten numer i wtedy ja zbuduję Ci wersję która ruszy bez problemu.

Instrukcja aktualizacji przez kabel USBC gdyby coś poszło nie tak przez WIFI lub jeśli nie masz WIFI: https://youtu.be/KZxYWIiKBls

Te pliki będą potrzebne oprócz firmware.bin
https://github.com/hamhobbypl/morsebox/blob/main/Firmware/upg_via_cable.zip

Adresy pod które fhlashujemy pliki:
  0x1000 bootloader.bin 

  0x8000 partitions.bin 

  0x9000 nvs.bin 

  0xe000 otadata.bin 

  0x10000 firmware.bin

link do esspresif https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html