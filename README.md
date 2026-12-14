# MYCELLAR NETWORK

Strategia czasu rzeczywistego / rogue-lite o wojnie grzybni pod ziemią. Jeden plik HTML. Zero zależności. 60 FPS.

https://nonahex-4.github.io/mycellar-network/

<img width="1470" height="814" alt="image" src="https://github.com/user-attachments/assets/75340d49-bb71-47a3-8e26-81d5a03710c5" />

## Czym jest
Malujesz myszą sieć grzybni, kierujesz wodę i minerały do drzew, zamieniasz cukry na ekspansję i rozbijasz trzy frakcje AI. W każdym przebiegu zbierasz stackowalne mutacje i synergie oraz walczysz z bossami. Postęp meta przechodzi między przebiegami.

## Kluczowe systemy
- **Sterowanie RTS pędzlem:** przeciągasz, a węzły i strzępki rosną w czasie rzeczywistym. PPM wysyła impuls uderzeniowy.
- **Symulowana ekonomia:** woda i minerały płyną do drzew, a drzewa pompują cukry do rdzenia. Arterie o dużym przepływie same grubieją i jaśnieją.
- **Wojna na styku:** na froncie o przejęciu węzła decyduje jego siła, czyli dopływ cukrów, grubość arterii i połączenie z rdzeniem.
- **3 frakcje AI** z unikalnymi cechami. Rozrastają się, kradną zasoby i walczą ze sobą.
- **14 stackowalnych mutacji i 6 ukrytych synergii.** Draft kart co 45 s.
- **Bossowie i zdarzenia:** Lewiatan Dżdżownicowy, Królowa Termitów, kieszenie gazowe, podziemne rzeki, uciekająca mikrofauna.
- **4 tryby renderingu:** bioluminescencja, kontrast fazowy, termowizja, siatka ASCII.
- **Proceduralne audio:** silnik darksynth na Web Audio, który reaguje na combo, zagrożenie i Overdrive.

## Inżynieria
- Vanilla JS + Canvas 2D w jednym, samowystarczalnym `index.html`.
- **Spatial hashing** do zapytań o sąsiedztwo przy ponad 1500 węzłach.
- **Object pooling** cząsteczek i strumieni zasobów, więc GC się nie odpala.
- **Warstwowy rendering offscreen:** wypalona tekstura gleby z szumu, korzenie w paralaksie w połowie rozdzielczości, pre-renderowane sprite'y skał.
- **Adaptacyjna jakość:** gdy FPS spadnie poniżej ~44, warstwy dekoracyjne się wyłączają.
- Additive blending dla bloomu i aberracja chromatyczna jako post-efekt.
- Trwały postęp meta w `localStorage`.

## Sterowanie
| Wejście | Akcja |
|---|---|
| LPM + przeciąganie | Rozrost sieci |
| PPM | Impuls uderzeniowy |
| WASD / strzałki / ŚPM | Przesuwanie kamery |
| Kółko | Zoom |
| 1–4 | Tryb mikroskopu / wybór mutacji |
| 5 | Losuj mutacje ponownie |

## Uruchomienie lokalne
```
open index.html
```
Bez instalacji.

## Licencja
MIT
