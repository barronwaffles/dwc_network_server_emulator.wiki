**Wybór języka:**  [[English|Home]],[[中文|Home (中文)]], [[Русский |Home (Русский)]], [[Deutsch| Home (German)]]
  
Publiczny serwer testowy jest dostępny na **104.131.93.87**. Ten serwer jest bardzo często modernizowany, więc może się zdarzyć, że będzie niedostępny.  

Upewnij się że usunąłeś poprzednią konfigurację Wfc lub zapis gry przed połączeniem z serwerem, w przeciwnym razie wyskoczy błąd.
Dla Nintendo Ds Action Replay DS(i), flashcard lub emulator jest wymagany. Dla Wii/Wii U, musisz mieć homebrew channel.

### Rozwiązywanie problemów
Jeśli masz jakiś problem zajrzyj na tę [[Troubleshooting]] stronę i spróbuj znaleźć rozwiązanie.

### Konfiguracja Nintendo DS/DSi/3DS/2DS
1. Upewnij się że używasz dobrego kodu Action Replay Ds(i) (patrz poniżej) lub spatchowałeś swój ROM za pomocą WfcPatcher (patrz poniżej).  
2. Wejdź w Nintendo Wi-Fi Connection configuration. Nie używaj ustawień w menu konsoli , lecz zrób to za pomocą gry.  
3. Wybierz "Options".  
4. Wybierz "Erase Nintendo WFC Configuration". (Zobacz Obrazek 1.) To pozwoli na stworzenie nowego Friend-Code dla wszystkich gier na nowym serwerze. Tę czynność wykonujesz raz na konsolę ,nie wykonujesz tego dla wszystkich gier.
5. Ustaw nową konfigurację sieciową.  
6. Ustaw "Auto-obtain DNS" na "No" i wpisz **104.131.93.87** w Primary DNS i Secondary DNS. Zostaw "Auto-obtain IP" na "Yes". (Zobacz Obrazek 2.)  
7. Zapisz ustawienia i wyjdź do menu.  
![](http://i.imgur.com/DurhBxs.png)![](http://i.imgur.com/x7dfPVw.png)

#### Action Replay DS(i)  
Kody Action Replay Ds(i) są najstabilniejszą metodą by ominąć weryfikację serwera. To pozwoli także na połączenie się oryginalnych gier z serwerem. Potrzebujesz do tego Action Replay DS(i) (wydania kartidżowe) , flashcard (ROMy) lub emulator (ROMy) by użyć tego sposobu. Jednakże by wygenerować kod musisz posiadać dump oryginalnego kartridża lum jego ROM. Prawie każda gra ,jeżeli nie każda jest kompatybilna z tym sposobem.  

1. Pobierz Prof. 9's WfcReplay v0.6 (wymaga .NET 4.0): https://github.com/Prof9/wfcreplay/releases  
2. Przeciągnij swój ROM na WfcReplay.exe.
3. Użyj kodu który został zapisany w w pliku tekstowym.

#### ROM patcher
Jeśli nie chcesz lub nie możesz używać kodów Action Replay, możesz spatchować rom.

1. Pobierz najnowszą wersję WfcPatcher: https://github.com/AdmiralCurtiss/WfcPatcher/releases
2. Przeciągnij swój ROM na WfcPatcher.exe.  
3. Użyj tego romu któremu w nazwie na końcu pisze (AltWfc).

### Konfiguracja Nintendo Wii/Wii U  
**WAŻNE:** Twoja konsola musi mieć możliwość uruchomienia Homebrew.Aby używać tego serwera na Wii/Wii U the Homebrew Channel musi być zainstalowany (jednakże instalacja tego unieważnia gwarancję). Musisz także wykasować poprzednie zapisy gier. Jeżeli to możliwe wykonaj kopię zapisu przed jego usunięciem.

1. Na Wii/Wii U wejdź w Internet Settings i wybierz połączenie z jakiego korzystarz.  
2. Ustaw "Auto-obtain DNS" na "No".  
3. Wpisz **104.131.93.87** w Primary DNS oraz Secondary DNS.  
4. Zapisz Ustawienia i przeprowadź test połączenia. Powinien się udać. Na Wii U, możesz wybrać także "End" by pominąć test połączenia.  
5. Zainstaluj [brainslug](http://save-nintendo-wifi.com/brainslug.zip) na karcie SD. Poprostu wypakuj go na główny folder karty SD. (Nie działa z pendrive-ami.)  
6. Uruchom Brainslug w Homebrew Channel i włóż grę w jaką chcesz grać.  

#### USB Loader
USB Loader GX ma wbudowany moduł dla obsługi serwerów takich jak wiimmfi, ale jest on domyślnie wyłączony.
Możesz także użyć Ocarina Code (Brainslug obsługuje tylko płyty) (Podziękowania dla FIX94 z GBAtemp za przygotowanie tego kodu): [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)  

Jeżeli masz jakieś pytania dołącz do nas na [#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc)  