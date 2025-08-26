Jeśli chcesz dodać opcje keyaera i beacaona do urządzenia które nie posiada gniazda TRX musisz wykonać poniższą modyfikację hardware. Po tej modyfikacji w głównym menu pokażą Ci się wszystkie moduły.


PINOUT Modułu ESP32

![ESP32_PINOUT](https://github.com/user-attachments/assets/760111b4-dd3c-437e-92d0-d4f7c21fa9c8)

**Operacja 1:**
D26 do masy przez 10k


![D26_GND](https://github.com/user-attachments/assets/7e72849b-cb03-4454-af12-20c2b4456429)

**Operacja 2:**
R6 do D27 modułu ESP32
i to wszystko za R6 musisz na pająku lub jakiejś małej płyteczce ogarnąć
Tzn. R6, U3, D1, C4, J3

D1 zabezpiecza U3 od WCZ możesz pominąć jak masz instalację ok
najwyżej zjara Ci się U3 😉, jak się jednak coś wyindukuje

![KEYER_IFACE](https://github.com/user-attachments/assets/26aef058-93a3-418c-9eff-b50cbefb58b6)
