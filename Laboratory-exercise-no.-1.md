# Parallel large size matrix multiplication with C++11 Threads

## Experiments for Ubuntu:

Device specification:
Ubuntu 19.10
Processor: Intel Core i5-7360U 2.30 GHz
threads num: 4

compiler: g++ 9.2.1

Results (average results of 3 tests):

| Matrix size | Threads num |
|:---:|:----:|
| 4000 | 4 |

BEZ PODZIAŁU NA WĄTKI - sekwencyjnie

AxB
27.9495 sec

AxB' (macierz B transponowana, proces transpozycji wliczony w czas badania)
27.9027667 sec

AxB' (macierz B transponowana, proces transpozycji NIE wliczony w czas badania)
27.5211333 sec

Z PODZIAŁEM NA WĄTKI - równolegle

AxB
6.82374 sec

AxB' (macierz B transponowana, proces transpozycji wliczony w czas badania)
9.19393 sec

AxB' (macierz B transponowana, proces transpozycji NIE wliczony w czas badania)
6.7478 sec

Wniosek:
Zrównoleglenie działań znacząco przyspiesza wykonywanie operacji.
Można zaobserwować około czterokrotne przyspieszenie (tyle ile jest wątków)
Transponowanie przyspiesza operacje na macierzach ale nieznacznie.
Jeśli włączy się proces transponowania do liczenia czasu w badaniu
nastąpi pogorszenie wyników czasowych.

dodatkowo dla maszyny:

MacBook Pro (Retina, 13-inch, Early 2015)
Processor: 2,7 Hz Dual-Core Intel Core i5
Memory: 8GB 1867 MHz DDR3
Ilosc rdzeni: 2
Ilosc wątków: 4

kompilator: clang++ 11.0.0 -std=gnu++14 libc++ with C++11 support

WYNIKI (uśrednione na podstawie 3 prób):
rozmiar macierzy: 	4000
ilość wątków:		4

BEZ PODZIAŁU NA WĄTKI - sekwencyjnie

AxB
389.541666 sec

AxB' (macierz B transponowana, proces transpozycji wliczony w czas badania)
371.020333 sec

AxB' (macierz B transponowana, proces transpozycji NIE wliczony w czas badania)
372.299666 sec

Z PODZIAŁEM NA WĄTKI - równolegle

AxB
103.671 sec

AxB' (macierz B transponowana, proces transpozycji wliczony w czas badania)
96.7163333 sec

AxB' (macierz B transponowana, proces transpozycji NIE wliczony w czas badania)
98.659 sec

Wniosek:
Wystąpiła prawie czterokrotna redukcja czasu przetwarzania operacji przy wykorzystaniu wielu wątków.
Transpozycja macierzy B również wpływa pozytywnie (ale nieznacznie) na czas wykonywania operacji mnożenia.
