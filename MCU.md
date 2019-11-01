Lager denne siden for å kompilere noen hjelpsomme dokument til mikrokontrollerprogrammering. Vi får fylle på den etter hvert.

Mikrokontroller quickstart:
1. Installer Simplicity Studio 4, velg EFM32GG11B420F2048G og starterkittet EFM32GG-STK3700
2. pull mikrokontroller repoet og File -> Import `microcontroller` inn i Simplicity Studio
3. write some code & hit build
4. koble til starterkittet
5. bruk flash programmer for å flashe den resulterende .hex-fila til starterkittet

Husk å sette DEBUG MODE til OUT for å flashe på brettet, og MCU for å flashe til kit.

- Her er [reference manual](https://www.silabs.com/documents/public/reference-manuals/efm32gg11-rm.pdf), den forteller deg hvor alle registerene er og hva de gjør, samt hvordan man jobber med de forskjellige funksjonene på MCUen.
- [Programming Internal Flash Over the Serial Wire Debug Interface](https://www.silabs.com/documents/public/application-notes/an0062.pdf), vil antageligvis komme til nytte når PCB-en er ferdigloddet
- [Standalone Programmer via the SWD Interface](https://www.silabs.com/documents/public/application-notes/AN1011-efm32-standalone-programmer.pdf), ikke altfor nyttig til det vi gjør, men kan inneholde litt info